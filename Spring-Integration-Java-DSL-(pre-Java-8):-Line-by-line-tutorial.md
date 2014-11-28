Dear Spring Community!

Recently we published the
[Spring Integration Java DSL: Line by line tutorial](https://spring.io/blog/2014/11/25/spring-integration-java-dsl-line-by-line-tutorial),
 which has been like some Java 8 Lambda support tutorial. We received several recalls that this is good introduction
 to the Framework, but it scares a bit those users who can't move to the Java 8 and, therefore, aren't familiar
 with `Lambdas` still.

Do not miss those Spring Integration users who want get rid of XML configuration in favor of Java & Annotation
configuration, we provide this `line-by-line tutorial` to demonstrate that even without `Lambdas` we get a gain
from Spring Integration Java DSL usage.

We analyse here the same [Cafe Demo](https://github.com/spring-projects/spring-integration-samples/tree/master/dsl/cafe-dsl),
 but pre Java 8 variant for configuration. Many options are the same, so we just copy/paste here their description to
 achieve a complete picture. Since this Spring Integration Java DSL configuration is fully different from the previous
 Java 8 style, it will be useful for all users to get a knowlage how we can achieve the same result with a rich variety
 of options provided by Spring Integration Java DSL.

Well, the source code for our application is placed only in a single class, which is `Boot` application in the end;
significant lines are annotated with a number corresponding to the comments, which follow:

````java
@SpringBootApplication                                                   // 1
@IntegrationComponentScan                                                // 2
public class Application {

  public static void main(String[] args) throws Exception {
  	ConfigurableApplicationContext ctx =
			SpringApplication.run(Application.class, args);              // 3

  	Cafe cafe = ctx.getBean(Cafe.class);                                 // 4
  	for (int i = 1; i <= 100; i++) {                                     // 5
  	  Order order = new Order(i);
  	  order.addItem(DrinkType.LATTE, 2, false);
  	  order.addItem(DrinkType.MOCHA, 3, true);
  	  cafe.placeOrder(order);
  	}

  	System.out.println("Hit 'Enter' to terminate");                      // 6
  	System.in.read();
  	ctx.close();
  }

  @MessagingGateway                                                      // 7
  public interface Cafe {

  	@Gateway(requestChannel = "orders.input")                            // 8
  	void placeOrder(Order order);                                        // 9

  }

  private final AtomicInteger hotDrinkCounter = new AtomicInteger();

  private final AtomicInteger coldDrinkCounter = new AtomicInteger();    // 10

  @Autowired
  private CafeAggregator cafeAggregator;                                 // 11

  @Bean(name = PollerMetadata.DEFAULT_POLLER)
  public PollerMetadata poller() {                                       // 12
  	return Pollers.fixedDelay(1000).get();
  }

  @Bean
  @SuppressWarnings("unchecked")
  public IntegrationFlow orders() {                                      // 13
  	return IntegrationFlows.from("orders.input")                         // 14
	  .split("payload.items", (Consumer) null)                           // 15
	  .channel(MessageChannels.executor(Executors.newCachedThreadPool()))// 16
	  .route("payload.iced",                                             // 17
	    new Consumer<RouterSpec<ExpressionEvaluatingRouter>>() {         // 18
	      
	      @Override
	      public void accept(RouterSpec<ExpressionEvaluatingRouter> spec) {
	      	spec.channelMapping("true", "iced")
	      	  .channelMapping("false", "hot");                           // 19
  	      }

  	    })
  	  .get();                                                            // 20
  }

  @Bean
  public IntegrationFlow icedFlow() {                                    // 21
  	return IntegrationFlows.from(MessageChannels.queue("iced", 10))      // 22
	  .handle(new GenericHandler<OrderItem>() {                          // 23
	  
	  	@Override
	  	public Object handle(OrderItem payload, Map<String, Object> headers) {
	  	  Uninterruptibles.sleepUninterruptibly(1, TimeUnit.SECONDS);
	  	  System.out.println(Thread.currentThread().getName()
	  	    + " prepared cold drink #" + coldDrinkCounter.incrementAndGet()
	  	    + " for order #" + payload.getOrderNumber() + ": " + payload);
	  	  return payload;                                                // 24
  	  	}

  	  })
  	  .channel("output")                                                 // 25
  	  .get();
  }

  @Bean
  public IntegrationFlow hotFlow() {                                     // 26
  	return IntegrationFlows.from(MessageChannels.queue("hot", 10))
	  .handle(new GenericHandler<OrderItem>() {
	  
	  	@Override
	  	public Object handle(OrderItem payload, Map<String, Object> headers) {
	  	  Uninterruptibles.sleepUninterruptibly(5, TimeUnit.SECONDS);    // 27
	  	  System.out.println(Thread.currentThread().getName()
	  	    + " prepared hot drink #" + hotDrinkCounter.incrementAndGet()
	  	    + " for order #" + payload.getOrderNumber() + ": " + payload);
	  	  return payload;
  	  	}

  	  })
  	  .channel("output")
  	  .get();
  }

  @Bean
  public IntegrationFlow resultFlow() {                                  // 28
    return IntegrationFlows.from("output")                               // 29
      .transform(new GenericTransformer<OrderItem, Drink>() {            // 30
        
        @Override
        public Drink transform(OrderItem orderItem) {
          return new Drink(orderItem.getOrderNumber(),
            orderItem.getDrinkType(),
            orderItem.isIced(),
            orderItem.getShots());                                       // 31
        }
        
      })
      .aggregate(new Consumer<AggregatorSpec>() {                        // 32
        
        @Override
        public void accept(AggregatorSpec aggregatorSpec) {
          aggregatorSpec.processor(cafeAggregator, null);                // 33
        }
        
      }, null)
      .handle(CharacterStreamWritingMessageHandler.stdout())             // 34
    .get();
  }


  @Component
  public static class CafeAggregator {                                   // 35

  	@Aggregator                                                          // 36
  	public Delivery output(List<Drink> drinks) {
  	  return new Delivery(drinks);
  	}

  	@CorrelationStrategy                                                 // 37
  	public Integer correlation(Drink drink) {
  	  return drink.getOrderNumber();
  	}

  }

}
````

Examining the code line by line...

1. 
````java
@SpringBootApplication
````
This new meta-annotation from Spring Boot 1.2. Includes `@Configuration` and
`@EnableAutoConfiguration`. Since we are in a Spring Integration application and Spring Boot has auto-configuration
for it, the `@EnableIntegration` is automatically applied, to initialize the Spring Integration infrastructure including an
environment for the Java DSL - `DslIntegrationConfigurationInitializer`, which is picked up by the
`IntegrationConfigurationBeanFactoryPostProcessor` from `/META-INF/spring.factories`.

2. 
````java
@IntegrationComponentScan
````
The Spring Integration analogue of `@ComponentScan` to scan components based on
interfaces, (the Spring Framework's `@ComponentScan` only looks at classes). Spring Integration supports the discovery of interfaces
annotated with `@MessagingGateway` (see #7 below).

3. 
````java
ConfigurableApplicationContext ctx = SpringApplication.run(Application.class, args);
```` 
The `main` method of our class is designed to start the Spring Boot application using the
configuration from this class and starts an `ApplicationContext` via Spring Boot. In addition, it delegates command
line arguments to the Spring Boot. For example you can specify `--debug` to see logs for the boot auto-configuration report.

4. 
````java
Cafe cafe = ctx.getBean(Cafe.class);
````
Since we already have an `ApplicationContext` we can start to interact with application. And `Cafe`
is that entry point - in EIP terms a `gateway`. Gateways are simply interfaces and the application does not interact
with the Messaging API; it simply deals with the domain (see #7 below).

5.
````java
for (int i = 1; i <= 100; i++) {
````
To demonstrate the cafe "work" we intiate 100 orders with two drinks - one hot and one iced. And send the `Order` to the `Cafe` gateway.

6.
````java
System.out.println("Hit 'Enter' to terminate");
```` 
Typically Spring Integration application are asynchronous, hence to avoid early exit from the `main` Thread we block the
`main` method until some end-user interaction through the command line. Non daemon threads will keep the application
open but `System.read()` provides us with a mechanism to close the application cleanly.

7. 
````java
@MessagingGateway
````
The annotation to mark a business interface to indicate it is a `gateway` between the
end-application and integration layer. It is an analogue of `<gateway />` component from Spring Integration XML
configuration. Spring Integration creates a `Proxy` for this interface and populates it as a bean in the
application context. The purpose of this `Proxy` is to wrap parameters in a `Message<?>` object and send it to the
`MessageChannel` according to the provided options.

8. 
````java
@Gateway(requestChannel = "orders.input")
```` 
The method level annotation to distinct business logic by methods as well as by the target
integration flows. In this sample we use a `requestChannel` reference of `orders.input`, which is a `MessageChannel`
bean name of our `IntegrationFlow` input channel (see below #14).

9. 
````java
void placeOrder(Order order);
````
The interface method is a central point to interact from end-application with the integration layer. This method has a
`void` return type. It means that our integration flow is `one-way` and we just send messages to the integration flow, but don't wait for a reply.

10. 
````java
private AtomicInteger hotDrinkCounter = new AtomicInteger();
private AtomicInteger coldDrinkCounter = new AtomicInteger();
````
Two counters to gather the information how our cafe works with drinks.

11.
````java
@Autowired
private CafeAggregator cafeAggregator;         
````
The POJO for the `Aggregator` logic (see below #33 and #35). Since it is a Spring bean too we can simply inject it even to hte current `@Configuration` and use in any place below, e.g. from `.aggregate()` EIP-method.

12.
````java
@Bean(name = PollerMetadata.DEFAULT_POLLER)
public PollerMetadata poller() {
````
The `default` `poller` bean. It is a analogue of `<poller default="true">` component from Spring Integration XML configuration. Required for endpoints where the `inputChannel` is a `PollableChannel`. In this case, it is necessary for the
two Cafe `queues` - hot and iced (see below #18). Here we use the `Pollers` factory from the DSL project and use its
method-chain fluent API to build the poller metadata. Note that `Pollers` can be used directly from an `IntegrationFlow` definition,
if a specific `poller` (rather than the default poller) is needed for an endpoint.

13. 
````java
@Bean
public IntegrationFlow orders() {
````
The `IntegrationFlow` bean definition. It is the central component of the Spring Integration Java DSL, although it does not play any role at runtime, just during the bean registration phase. All other code below registers Spring Integration components (`MessageChannel`, `MessageHandler`, `EventDrivenConsumer`, `MessageProducer`, `MessageSource` etc.) in the `IntegrationFlow` object, which is parsed by the `IntegrationFlowBeanPostProcessor` to process those components and register them as beans in the application context as necessary (some elements, such as channels may already exist).

14.
````java
return IntegrationFlows.from("orders.input")  
````
The `IntegrationFlows` is main `factory` to start the `IntegrationFlow`. It provides a bunch of overloaded `.from()` methods to allow to start a flow from `SourcePollingChannelAdapter` for a `MessageSource<?>` implementation, e.g. `JdbcPollingChannelAdapter`; from `MessageProducer`, e.g. `WebSocketInboundChannelAdapter`; or `MessageChannel`, of course. All ".from()" options have several convenient variants to configure appropriate component for the start of `IntegrationFlow`. Here we use just a channel name, which is converted to the real `DirrectChannel` bean during bean definition phase from parsing of `IntegrationFlow`. In the Java 8 variant we used here `Lambda definition` - and this `MessageChannel` has been implicitly created with the bean name based on the `IntegrationFlow` bean name.

15.
````java
.split("payload.items", (Consumer) null)
````
Since our integration flow accepts message through the `orders.input` channel, we are ready to consume and process them. The first EIP-method in our scenario is `.split()`. We know that the message `payload` from `orders.input` channel is an `Order` domain object, so we can simply use here the Spring Expression (SpEL) to return `Collection<OrderItem>`. So, this performs the `split` EI pattern, when we send each collection entry as a separate message to the next channel. In the background, the `.split()` method registers a `ExpressionEvaluatingSplitter` `MessageHandler` implementation and the `EventDrivenConsumer` for that `MessageHandler`, and  wiring in the `orders.input` channel as the `inputChannel`. 

The second argument in this line for the `.split()` EIP-method is for the `endpointConfigurer` to
customize options like `autoStartup`, `requiresReply`, `adviceChain` etc. We use here `null` to show that we rely
on the default options for the endpoint. Many of EIP-methods provide overloaded versions with and without
`endpointConfigurer`. I see that we missed here the `.split(String expression)` EIP-method without `endpointConfigurer` argument. Will be fixed in the next release :-)!

16.
````java
.channel(MessageChannels.executor(Executors.newCachedThreadPool()))
````
The `.channel()` EIP-method allows the specification of concrete `MessageChannel`s between endpoints, as it is done via
`output-channel`/`input-channel` attributes pair with Spring Integration XML configuration. By default, endpoints in the
DSL integration flow definition are wired with `DirectChannel`s, which get the bean names based on the `IntegrationFlow`
bean name and `index` in the flow chain. In this case we use another `Lambda` expression, which selects a
specific `MessageChannel` implementation from its `Channels` factory and configures it with the fluent API. The current
channel here is an `ExecutorChannel`, to allow to distribute messages from the `splitter` to separate `Thread`s, to process
them in parallel in the downstream flow.

17.
````java
.route("payload.iced",  
````
The next EIP-method in our scenario is `.route()`, to send `hot/iced` order items to different Cafe kitchens. We again use here a SpEL to get the `routingKey` from the incoming message. In Java 8 variant we used the the `method-reference` Lambda expression, but for pre Java 8 style it looks better to use SpEL instead of inline interface implementations for functional interfaces.

18.
````java
new Consumer<RouterSpec<ExpressionEvaluatingRouter>>() { 
````
The second argument of `.route()` EIP-method is a functional interface `Consumer` to specify `ExpressionEvaluatingRouter` option using `RouterSpec` Builder. Since we don't have any choice with pre Java 8, we just provide here an inline implementation for this interface. From the IDE it's just enough to type `new` and press `space` key - and the prototype implementation will be here!

19.
````java
spec.channelMapping("true", "iced")
              .channelMapping("false", "hot"); 
````
With the `Consumer<RouterSpec<ExpressionEvaluatingRouter>>#accept()` implementation we can provide desired `AbstractMappingMessageRouter` options. One of them is `channelMappings`, when we specify the routing logic by the result of router expresion and the target `MessageChannel` for the apropriate result. In this case `iced` and `hot` are `MessageChannel` names for `IntegrationFlow`s below.

20.
````java
.get(); 
````
Any `IntegrationFlows.from()` returns an `IntegrationFlowBuilder` instance and this one extracts an `IntegrationFlow` object from the `IntegrationFlowBuilder` configuration. Everything between `.from()` and `.get()` is an `IntegrationFlow` definition. All accepted components are stored in the `IntegrationFlow` and processed from the `IntegrationFlowBeanPostProcessor` on the bean definition phase.

21.
````java
@Bean
public IntegrationFlow icedFlow() {   
````
The second `IntegrationFlow` bean definition - for `iced` drinks. 