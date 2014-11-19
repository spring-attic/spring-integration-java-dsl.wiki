Dear Spring Community!

We recently released
[Spring Integration 4.1.GA](https://spring.io/blog/2014/11/11/spring-integration-and-amqp-releases-available),
before that there had been an announcement for the
[Spring Integration Java DSL 1.0 RC1](https://spring.io/blog/2014/10/31/spring-integration-java-dsl-1-0-rc1-released),
so it's not a secret that the GA release for the Spring Integration Java DSL should be soon.
Yes, our plans are for the current week.

However before that I want to introduce Spring Integration Java DSL to you as line by line tutorial based on some
classical integration sample -
[Cafe Demo](https://github.com/spring-projects/spring-integration-samples/tree/master/dsl/cafe-dsl).
We describe here the [Spring Boot](http://projects.spring.io/spring-boot/) support,
Spring Framework [Java and Annotation](http://docs.spring.io/spring/docs/current/spring-framework-reference/htmlsingle/#beans-java)
configuration,
the [`IntegrationFlow`](https://github.com/spring-projects/spring-integration-java-dsl/blob/master/src/main/java/org/springframework/integration/dsl/IntegrationFlow.java)
feature and pay tribute to Java 8 [Lambda](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html)
support which was an inspiration to figure out the DSL style. Of course, the
[Spring Integration Core](http://projects.spring.io/spring-integration/) won't be behind the corner.

The purpose of `Cafe Demo` application to demonstrate how EIP can be used to reflect the `order-delivery`
scenario in a cafe from real life. With this application we do several drink orders - hot and iced.
After run the application we can see in the standard output (`System.out.println`) how cold drinks are prepared quicker
than hot. However the delivery for the whole order is postponed until hot drink will be ready.

To reflect the domain model we have several classes: `Order`, `OrderItem`, `Drink` and `Delivery`.
They all are mentioned in the integration scenario, but we won't analyze them here, because they are enough
simple to pay attention to them.

The source code for our application is placed only in the single class and here it is:

````java
@SpringBootApplication               // 1
@IntegrationComponentScan            // 2
public class Application {

  public static void main(String[] args) throws Exception {
  	ConfigurableApplicationContext ctx =
  	              SpringApplication.run(Application.class, args);// 3

  	Cafe cafe = ctx.getBean(Cafe.class);                         // 4
  	for (int i = 1; i <= 100; i++) {                             // 5
       Order order = new Order(i);
       order.addItem(DrinkType.LATTE, 2, false); //hot
       order.addItem(DrinkType.MOCHA, 3, true);  //iced
       cafe.placeOrder(order);
  	}

  	System.out.println("Hit 'Enter' to terminate");              // 6
  	System.in.read();
  	ctx.close();
  }

  @MessagingGateway                                              // 7
  public interface Cafe {

  	@Gateway(requestChannel = "orders.input")                    // 8
  	void placeOrder(Order order);                                // 9

  }

  private AtomicInteger hotDrinkCounter = new AtomicInteger();

  private AtomicInteger coldDrinkCounter = new AtomicInteger();  // 10

  @Bean(name = PollerMetadata.DEFAULT_POLLER)
  public PollerMetadata poller() {                               // 11
  	return Pollers.fixedDelay(1000).get();
  }

  @Bean
  public IntegrationFlow orders() {                             // 12
  	return f -> f                                               // 13
  	  .split(Order.class, Order::getItems)                      // 14
  	  .channel(c -> c.executor(Executors.newCachedThreadPool()))// 15
  	  .<OrderItem, Boolean>route(OrderItem::isIced, mapping -> mapping // 16
  	    .subFlowMapping("true", sf -> sf                        // 17
  	      .channel(c -> c.queue(10))                            // 18
  	      .publishSubscribeChannel(c -> c                       // 19
  	        .subscribe(s ->                                     // 20
  	          s.handle(m -> sleepUninterruptibly(1, TimeUnit.SECONDS)))// 21
  	        .subscribe(sub -> sub                               // 22
  	          .<OrderItem, String>transform(item ->             // 23
  	            Thread.currentThread().getName()
  	              + " prepared cold drink #"
  	              + this.coldDrinkCounter.incrementAndGet()
  	              + " for order #" + item.getOrderNumber()
  	              + ": " + item)                                 // 24
  	          .handle(m -> System.out.println(m.getPayload())))))// 25
  	    .subFlowMapping("false", sf -> sf                        // 26
  	      .channel(c -> c.queue(10))
  	      .publishSubscribeChannel(c -> c
  	        .subscribe(s ->
  	          s.handle(m -> sleepUninterruptibly(5, TimeUnit.SECONDS)))// 27
  	        .subscribe(sub -> sub
  	          .<OrderItem, String>transform(item ->
  	            Thread.currentThread().getName()
  	              + " prepared hot drink #"
  	              + this.hotDrinkCounter.incrementAndGet()
  	              + " for order #" + item.getOrderNumber()
  	              + ": " + item)
  	          .handle(m -> System.out.println(m.getPayload()))))))
  	  .<OrderItem, Drink>transform(orderItem ->                 // 28
  	    new Drink(orderItem.getOrderNumber(),
  	      orderItem.getDrinkType(),
  	      orderItem.isIced(),
  	      orderItem.getShots()))                                // 29
  	  .aggregate(aggregator -> aggregator                       // 30
  	    .outputProcessor(group ->                               // 31
  	      new Delivery(group.getMessages()
  	        .stream()
  	        .map(message -> (Drink) message.getPayload())
  	        .collect(Collectors.toList())))                     // 32
  	    .correlationStrategy(m ->
  	      ((Drink) m.getPayload()).getOrderNumber()), null)     // 33
  	  .handle(CharacterStreamWritingMessageHandler.stdout());   // 34
  }

}
````

Well, let's perform surgery on it line by line!

1. `@SpringBootApplication` - the new meta-annotation from Spring Boot 1.2. Includes `@Configuration` and
`@EnableAutoConfiguration`. Since we are in the Spring Integration application and Spring Boot has auto-configuration
for it, the `@EnableIntegration` comes into effect to initialize Spring Integration infrastructure including an
environment for Java DSL - `DslIntegrationConfigurationInitializer`, which is picked up by
`IntegrationConfigurationBeanFactoryPostProcessor` from `/META-INF/spring.factories`.

2. `@IntegrationComponentScan` - the Spring Integration analogue of `@ComponentScan` to scan components based on
interfaces, because the last one doesn't support that feature. Right now Spring Integration supports interface
components only for the `@MessagingGateway` (see below #7).

3. `SpringApplication.run` - the `main` method of our class is designed to start Spring Boot application using the
configuration from this class and starts an `ApplicationContext` via Spring Boot. In addition it delegates command
line arguments to the Spring Boot. For example you can specify `--debug` to see in log the auto-configuration state
from your CLASSPATH.

4. `Cafe` bean - since we already have an `ApplicationContext` we can start to interact with application. And `Cafe`
is that entry point - in EIP terms `gateway`, when we can avoid the Messaging API from end application and just get
deal with our domain (see below #7).

5. To demonstrate the cafe "work" we do 100 orders with two drinks -one hot and one iced. And put the `Order` to the
`Cafe` gateway.

6. Typically Spring Integration application is `async`, hence to avoid early exit from the `main` Thread we bock the
`main` method until some end-user interaction through the command line.

7. `@MessagingGateway` - the annotation to mark a business interface that it will be as a `gateway` between
end-application and integration layer. It is an analogue of `<gateway>` component from Spring Integration XML
configuration. The Spring Integration creates a `Proxy` for this interface and populates it as a bean in the
application context. The purpose of this `Proxy` to wrap parameters to the `Message<?>` object and send it to the
`MessageChannel` according to the provided options.

8. `@Gateway` - the method level annotation to district business logic by methods as well as by the target
integration flows. In this sample we use `requestChannel` reference as `orders.input`, which is a `MessageChannel`
bean name of our `IntegrationFlow` input channel (see below #13).

9. The interface method is a central point to interact from end-application with integration layer. This method has
`void` return type. It means that our integration flow is `one-way` and we just send messages to the integration
flow, but don't wait reply.

10. Two counters to gather the information how our cafe works with drinks.

11. The `default` `poller` bean. It is a analogue of `<poller default="true">` component from Spring Integration XML
configuration.
Requires for endpoint which `inputChannel` is `PollableChannel`. In our case it is necessary for for two Cafe
`queues` - hot and iced (see below). Here we use the `Pollers` factory from DSL project to get a gain of method-chain
fluent API. Note, the `Pollers` can be used directly from the `IntegrationFlow` definition, when we are interested in
specific `poller` for concrete endpoint.

12. The `IntegrationFlow` bean definition. It is a central component of Spring Integration Java DSL, although it does
 not play any role at runtime, just on the bean registration phase. All other code below registers Spring
 Integration components (`MessageChannel`, `MessageHandler`, `EventDrivenConsumer`, `MessageProducer`,
 `MessageSource` etc.) in the `IntegrationFlow` object, which is parsed from `IntegrationFlowBeanPostProcessor` to
 process those components and register them as beans in the application context, if they aren't yet.

13. The `IntegrationFlow` is `Consumer` functional interface, so we can minimize our code a bit and concentrate just
only on the integration scenario requirements. Its `Lambda` accepts `IntegrationFlowDefinition` as an argument. This
class offers comprehensive bunch of methods which can be composed to the `chain` and we call them `EIP-methods`,
because they provide implementations for EI patterns and populate components from Spring Integration Core. On the bean
registration phase the `IntegrationFlowBeanPostProcessor` converts this inline (Lambda) `IntegrationFlow` to the
`StandardIntegrationFlow` and processes its components. The same we can achieve using `IntegrationFlows` factory, but
 we find the Lambda definition as less noisy. An `IntegrationFlow` definition using Lambda populates `DirectChannel`
 as an `inputChannel` of the flow and it is registered in the application context as bean with the name
 `orders.input` in this our sample. That's why we use that name for the `Cafe` gateway.

14. Since our integration flow accepts message through the `orders.input` channel we are ready to consume and process
 them. The first EIP-method in our scenario is `.split()`. As long as we know the message `payload` from `orders.input`
 channel is `Order` domain object, we can simply use its type here to get a gain from Java 8 `method-reference`
 feature. The first parameter is a type of message `payload` we expect, and the second is method reference to the
 `getItems`, which returns `Collection<OrderItem>`. So, we ready to perform `split` EI pattern, when we send each
 collection entry as separate message to the next channel. On background the `.split()` registers
 `MethodInvokingSplitter` `MessageHandler` implementation and the `EventDrivenConsumer` for that `MessageHandler` and
  for the `orders.input` as `inputChannel`.

15. The `.channel()` EIP-method allows to specify the concrete `MessageChannel` between endpoints, as it is done via
`output-channel`/`input-channel` attributes with Spring Integration XML configuration. By default endpoints in the
DSL integration flow definition are wired with `DirectChannel`s, which get the bean names based on the `IntegrationFlow`
bean name and `index` in the flow chain. In this case we use another `Lambda` expression, which suggest to select
specific `MessageChannel` implementation from its `Channels` factory and configure them with fluent API. The current
channel here is `ExecutorChannel` to allow to distribute messages from `splitter` to separate `Thread`s, to process
them in parallel in the downstream flow.

16. The next EIP-method in our scenario is `.route()`, to sever `hot/iced` to different Cafe "divisions". We again
use here the method reference feature to get the `routingKey` from incoming message. The second Lambda parameter
represents a `router mapping` - something similar to `<mapping>` sub-element for the `<router>` component from
Spring Integration XML configuration. However we are here with Java and can go a bit further with its Lambda support!
The Spring Integration Java DSL introduced `subflow` definition for the `router` in addition to traditional `channel
mapping`.

17. So, the `.subFlowMapping()` specifies the integration flow for the current router's `mappingKey`. We have in
 this samples two subflows - `hot` and `iced`. The subflow is the same `IntegrationFlow` functional interface, therefore
 we can do with its Lambda exactly the same what we do on top level `IntegrationFlow` definitions. The subflows don't
 have any runtime dependency with its parent, it's just logical "band" between them.

18. As we already know Lambda definition for `IntegrationFlow` starts from `[FLOW_BEAN_NAME].input` `DirectChannel`,
so it may be a question "how does it work here if we specify `.channel()` again?". The DSL takes care of such a case
and wires those two channels with `BridgeHandler` and endpoint for that one. In our sample we use here restricted
`QueueChannel` to reflect the Cafe kitchen busy state from real life. And here it is place where we need that `global
 poller` for the next endpoint which is listening on this channel.
