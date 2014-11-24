Dear Spring Community!

Just after the [Spring Integration Java DSL 1.0 GA](https://spring.io/blog/2014/11/24/spring-integration-java-dsl-1-0-ga-released) release announcement I want to introduce the Spring Integration Java DSL to you as a line by line tutorial based on the
classic
[Cafe Demo](https://github.com/spring-projects/spring-integration-samples/tree/master/dsl/cafe-dsl) integration sample.
We describe here [Spring Boot](http://projects.spring.io/spring-boot/) support,
Spring Framework [Java and Annotation](http://docs.spring.io/spring/docs/current/spring-framework-reference/htmlsingle/#beans-java)
configuration,
the [`IntegrationFlow`](https://github.com/spring-projects/spring-integration-java-dsl/blob/master/src/main/java/org/springframework/integration/dsl/IntegrationFlow.java)
feature and pay tribute to Java 8 [Lambda](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html)
support which was an inspiration for the DSL style. Of course, it is all backed by the
[Spring Integration Core](http://projects.spring.io/spring-integration/) project.

The purpose of the `Cafe Demo` application is to demonstrate how Enterprise Integration Patterns
(EIP) can be used to reflect the `order-delivery`
scenario in a real life cafe. With this application, we handle several drink orders - hot and iced.
After running the application we can see in the standard output (`System.out.println`) how cold drinks are prepared quicker
than hot. However the delivery for the whole order is postponed until the hot drink is ready.

To reflect the domain model we have several classes: `Order`, `OrderItem`, `Drink` and `Delivery`.
They all are mentioned in the integration scenario, but we won't analyze them here, because they are simple enough.

The source code for our application is placed only in a single class; significant lines are annotated with a number
corresponding to the comments, which follow:

<div class="highlight highlight-java"><pre>@<span class="pl-stj">SpringBootApplication</span>               <span class="pl-c">// 1</span>
@<span class="pl-stj">IntegrationComponentScan</span>            <span class="pl-c">// 2</span>
<span class="pl-s">public</span> <span class="pl-s">class</span> <span class="pl-en">Application</span> {

  <span class="pl-s">public</span> <span class="pl-s">static</span> <span class="pl-st">void</span> <span class="pl-en">main</span>(<span class="pl-st">String</span>[] <span class="pl-v">args</span>) <span class="pl-s">throws</span> <span class="pl-stj">Exception</span> {
    <span class="pl-stj">ConfigurableApplicationContext</span> ctx <span class="pl-k">=</span>
                  <span class="pl-stj">SpringApplication</span><span class="pl-k">.</span>run(<span class="pl-stj">Application</span><span class="pl-k">.</span>class, args);<span class="pl-c">// 3</span>

    <span class="pl-stj">Cafe</span> cafe <span class="pl-k">=</span> ctx<span class="pl-k">.</span>getBean(<span class="pl-stj">Cafe</span><span class="pl-k">.</span>class);                         <span class="pl-c">// 4</span>
    <span class="pl-k">for</span> (<span class="pl-st">int</span> i <span class="pl-k">=</span> <span class="pl-c1">1</span>; i <span class="pl-k">&lt;=</span> <span class="pl-c1">100</span>; i<span class="pl-k">++</span>) {                             <span class="pl-c">// 5</span>
       <span class="pl-stj">Order</span> order <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-stj">Order</span>(i);
       order<span class="pl-k">.</span>addItem(<span class="pl-stj">DrinkType</span><span class="pl-c1"><span class="pl-k">.</span>LATTE</span>, <span class="pl-c1">2</span>, <span class="pl-c1">false</span>); <span class="pl-c">//hot</span>
       order<span class="pl-k">.</span>addItem(<span class="pl-stj">DrinkType</span><span class="pl-c1"><span class="pl-k">.</span>MOCHA</span>, <span class="pl-c1">3</span>, <span class="pl-c1">true</span>);  <span class="pl-c">//iced</span>
       cafe<span class="pl-k">.</span>placeOrder(order);
    }

    <span class="pl-stj">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(<span class="pl-s1"><span class="pl-pds">"</span>Hit 'Enter' to terminate<span class="pl-pds">"</span></span>);              <span class="pl-c">// 6</span>
    <span class="pl-stj">System</span><span class="pl-k">.</span>in<span class="pl-k">.</span>read();
    ctx<span class="pl-k">.</span>close();
  }

  <span class="pl-st">@MessagingGateway</span>                                              <span class="pl-c">// 7</span>
  <span class="pl-s">public</span> <span class="pl-s">interface</span> <span class="pl-en">Cafe</span> {

    <span class="pl-st">@Gateway</span>(<span class="pl-c1">requestChannel</span> <span class="pl-k">=</span> <span class="pl-s1"><span class="pl-pds">"</span>orders.input<span class="pl-pds">"</span></span>)                    <span class="pl-c">// 8</span>
    <span class="pl-st">void</span> <span class="pl-en">placeOrder</span>(<span class="pl-stj">Order</span> <span class="pl-v">order</span>);                                <span class="pl-c">// 9</span>

  }

  <span class="pl-s">private</span> <span class="pl-stj">AtomicInteger</span> hotDrinkCounter <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-stj">AtomicInteger</span>();

  <span class="pl-s">private</span> <span class="pl-stj">AtomicInteger</span> coldDrinkCounter <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-stj">AtomicInteger</span>();  <span class="pl-c">// 10</span>

  <span class="pl-st">@Bean</span>(<span class="pl-c1">name</span> <span class="pl-k">=</span> <span class="pl-stj">PollerMetadata</span><span class="pl-c1"><span class="pl-k">.</span>DEFAULT_POLLER</span>)
  <span class="pl-s">public</span> <span class="pl-stj">PollerMetadata</span> <span class="pl-en">poller</span>() {                               <span class="pl-c">// 11</span>
    <span class="pl-k">return</span> <span class="pl-stj">Pollers</span><span class="pl-k">.</span>fixedDelay(<span class="pl-c1">1000</span>)<span class="pl-k">.</span>get();
  }

  <span class="pl-st">@Bean</span>
  <span class="pl-s">public</span> <span class="pl-stj">IntegrationFlow</span> <span class="pl-en">orders</span>() {                             <span class="pl-c">// 12</span>
    <span class="pl-k">return</span> f <span class="pl-k">-</span><span class="pl-k">&gt;</span> f                                               <span class="pl-c">// 13</span>
      .split(<span class="pl-stj">Order</span><span class="pl-k">.</span>class, <span class="pl-stj">Order</span><span class="pl-k">::</span>getItems)                      <span class="pl-c">// 14</span>
      .channel(c <span class="pl-k">-</span><span class="pl-k">&gt;</span> c<span class="pl-k">.</span>executor(<span class="pl-stj">Executors</span><span class="pl-k">.</span>newCachedThreadPool()))<span class="pl-c">// 15</span>
      <span class="pl-c1">.</span><span class="pl-k">&lt;</span><span class="pl-stj">OrderItem</span>, <span class="pl-stj">Boolean</span><span class="pl-k">&gt;</span>route(<span class="pl-stj">OrderItem</span><span class="pl-k">::</span>isIced, mapping <span class="pl-k">-</span><span class="pl-k">&gt;</span> mapping <span class="pl-c">// 16</span>
        .subFlowMapping(<span class="pl-s1"><span class="pl-pds">"</span>true<span class="pl-pds">"</span></span>, sf <span class="pl-k">-</span><span class="pl-k">&gt;</span> sf                        <span class="pl-c">// 17</span>
          .channel(c <span class="pl-k">-</span><span class="pl-k">&gt;</span> c<span class="pl-k">.</span>queue(<span class="pl-c1">10</span>))                            <span class="pl-c">// 18</span>
          .publishSubscribeChannel(c <span class="pl-k">-</span><span class="pl-k">&gt;</span> c                       <span class="pl-c">// 19</span>
            .subscribe(s <span class="pl-k">-</span><span class="pl-k">&gt;</span>                                     <span class="pl-c">// 20</span>
              s<span class="pl-k">.</span>handle(m <span class="pl-k">-</span><span class="pl-k">&gt;</span> sleepUninterruptibly(<span class="pl-c1">1</span>, <span class="pl-stj">TimeUnit</span><span class="pl-c1"><span class="pl-k">.</span>SECONDS</span>)))<span class="pl-c">// 21</span>
            .subscribe(sub <span class="pl-k">-</span><span class="pl-k">&gt;</span> sub                               <span class="pl-c">// 22</span>
              <span class="pl-c1">.</span><span class="pl-k">&lt;</span><span class="pl-stj">OrderItem</span>, <span class="pl-stj">String</span><span class="pl-k">&gt;</span>transform(item <span class="pl-k">-</span><span class="pl-k">&gt;</span>
                <span class="pl-stj">Thread</span><span class="pl-k">.</span>currentThread()<span class="pl-k">.</span>getName()
                  <span class="pl-k">+</span> <span class="pl-s1"><span class="pl-pds">"</span> prepared cold drink #<span class="pl-pds">"</span></span>
                  <span class="pl-k">+</span> <span class="pl-v">this</span><span class="pl-k">.</span>coldDrinkCounter<span class="pl-k">.</span>incrementAndGet()
                  <span class="pl-k">+</span> <span class="pl-s1"><span class="pl-pds">"</span> for order #<span class="pl-pds">"</span></span> <span class="pl-k">+</span> item<span class="pl-k">.</span>getOrderNumber()
                  <span class="pl-k">+</span> <span class="pl-s1"><span class="pl-pds">"</span>: <span class="pl-pds">"</span></span> <span class="pl-k">+</span> item)                                 <span class="pl-c">// 23</span>
              .handle(m <span class="pl-k">-</span><span class="pl-k">&gt;</span> <span class="pl-stj">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(m<span class="pl-k">.</span>getPayload())))))<span class="pl-c">// 24</span>
        .subFlowMapping(<span class="pl-s1"><span class="pl-pds">"</span>false<span class="pl-pds">"</span></span>, sf <span class="pl-k">-</span><span class="pl-k">&gt;</span> sf                        <span class="pl-c">// 25</span>
          .channel(c <span class="pl-k">-</span><span class="pl-k">&gt;</span> c<span class="pl-k">.</span>queue(<span class="pl-c1">10</span>))
          .publishSubscribeChannel(c <span class="pl-k">-</span><span class="pl-k">&gt;</span> c
            .subscribe(s <span class="pl-k">-</span><span class="pl-k">&gt;</span>
              s<span class="pl-k">.</span>handle(m <span class="pl-k">-</span><span class="pl-k">&gt;</span> sleepUninterruptibly(<span class="pl-c1">5</span>, <span class="pl-stj">TimeUnit</span><span class="pl-c1"><span class="pl-k">.</span>SECONDS</span>)))<span class="pl-c">// 26</span>
            .subscribe(sub <span class="pl-k">-</span><span class="pl-k">&gt;</span> sub
              <span class="pl-c1">.</span><span class="pl-k">&lt;</span><span class="pl-stj">OrderItem</span>, <span class="pl-stj">String</span><span class="pl-k">&gt;</span>transform(item <span class="pl-k">-</span><span class="pl-k">&gt;</span>
                <span class="pl-stj">Thread</span><span class="pl-k">.</span>currentThread()<span class="pl-k">.</span>getName()
                  <span class="pl-k">+</span> <span class="pl-s1"><span class="pl-pds">"</span> prepared hot drink #<span class="pl-pds">"</span></span>
                  <span class="pl-k">+</span> <span class="pl-v">this</span><span class="pl-k">.</span>hotDrinkCounter<span class="pl-k">.</span>incrementAndGet()
                  <span class="pl-k">+</span> <span class="pl-s1"><span class="pl-pds">"</span> for order #<span class="pl-pds">"</span></span> <span class="pl-k">+</span> item<span class="pl-k">.</span>getOrderNumber()
                  <span class="pl-k">+</span> <span class="pl-s1"><span class="pl-pds">"</span>: <span class="pl-pds">"</span></span> <span class="pl-k">+</span> item)
              .handle(m <span class="pl-k">-</span><span class="pl-k">&gt;</span> <span class="pl-stj">System</span><span class="pl-k">.</span>out<span class="pl-k">.</span>println(m<span class="pl-k">.</span>getPayload()))))))
      <span class="pl-c1">.</span><span class="pl-k">&lt;</span><span class="pl-stj">OrderItem</span>, <span class="pl-stj">Drink</span><span class="pl-k">&gt;</span>transform(orderItem <span class="pl-k">-</span><span class="pl-k">&gt;</span>
        <span class="pl-k">new</span> <span class="pl-stj">Drink</span>(orderItem<span class="pl-k">.</span>getOrderNumber(),
          orderItem<span class="pl-k">.</span>getDrinkType(),
          orderItem<span class="pl-k">.</span>isIced(),
          orderItem<span class="pl-k">.</span>getShots()))                                <span class="pl-c">// 27</span>
      .aggregate(aggregator <span class="pl-k">-</span><span class="pl-k">&gt;</span> aggregator                       <span class="pl-c">// 28</span>
        .outputProcessor(group <span class="pl-k">-</span><span class="pl-k">&gt;</span>                               <span class="pl-c">// 29</span>
          <span class="pl-k">new</span> <span class="pl-stj">Delivery</span>(group<span class="pl-k">.</span>getMessages()
            .stream()
            .map(message <span class="pl-k">-</span><span class="pl-k">&gt;</span> (<span class="pl-stj">Drink</span>) message<span class="pl-k">.</span>getPayload())
            .collect(<span class="pl-stj">Collectors</span><span class="pl-k">.</span>toList())))                     <span class="pl-c">// 30</span>
        .correlationStrategy(m <span class="pl-k">-</span><span class="pl-k">&gt;</span>
          ((<span class="pl-stj">Drink</span>) m<span class="pl-k">.</span>getPayload())<span class="pl-k">.</span>getOrderNumber()), <span class="pl-c1">null</span>)     <span class="pl-c">// 31</span>
      .handle(<span class="pl-stj">CharacterStreamWritingMessageHandler</span><span class="pl-k">.</span>stdout());   <span class="pl-c">// 32</span>
  }

}</pre></div>

Examining the code line by line...

<a name="line1"/>
1. `@SpringBootApplication` - the new meta-annotation from Spring Boot 1.2. Includes `@Configuration` and
`@EnableAutoConfiguration`. Since we are in the Spring Integration application and Spring Boot has auto-configuration
for it, the `@EnableIntegration` comes into effect to initialize Spring Integration infrastructure including an
environment for Java DSL - `DslIntegrationConfigurationInitializer`, which is picked up by
`IntegrationConfigurationBeanFactoryPostProcessor` from `/META-INF/spring.factories`.

<a name="line2"/>
2. `@IntegrationComponentScan` - the Spring Integration analogue of `@ComponentScan` to scan components based on
interfaces, because the last one doesn't support that feature. Right now Spring Integration supports interface
components only for the `@MessagingGateway` (see below #7).

<a name="line3"/>
3. `SpringApplication.run` - the `main` method of our class is designed to start Spring Boot application using the
configuration from this class and starts an `ApplicationContext` via Spring Boot. In addition it delegates command
line arguments to the Spring Boot. For example you can specify `--debug` to see in log the auto-configuration state
from your CLASSPATH.

<a name="line4"/>
4. `Cafe` bean - since we already have an `ApplicationContext` we can start to interact with application. And `Cafe`
is that entry point - in EIP terms `gateway`, when we can avoid the Messaging API from end application and just get
deal with our domain (see below #7).

<a name="line5"/>
5. To demonstrate the cafe "work" we do 100 orders with two drinks - one hot and one iced. And put the `Order` to the
`Cafe` gateway.

<a name="line6"/>
6. Typically Spring Integration application is `async`, hence to avoid early exit from the `main` Thread we block the
`main` method until some end-user interaction through the command line.

<a name="line7"/>
7. `@MessagingGateway` - the annotation to mark a business interface to make it as a `gateway` between
end-application and integration layer. It is an analogue of `<gateway>` component from Spring Integration XML
configuration. The Spring Integration creates a `Proxy` for this interface and populates it as a bean in the
application context. The purpose of this `Proxy` to wrap parameters to the `Message<?>` object and send it to the
`MessageChannel` according to the provided options.

<a name="line8"/>
8. `@Gateway` - the method level annotation to district business logic by methods as well as by the target
integration flows. In this sample we use `requestChannel` reference as `orders.input`, which is a `MessageChannel`
bean name of our `IntegrationFlow` input channel (see below #13).

<a name="line9"/>
9. The interface method is a central point to interact from end-application with integration layer. This method has
`void` return type. It means that our integration flow is `one-way` and we just send messages to the integration
flow, but don't wait reply.

<a name="line10"/>
10. Two counters to gather the information how our cafe works with drinks.

<a name="line11"/>
11. The `default` `poller` bean. It is a analogue of `<poller default="true">` component from Spring Integration XML
configuration. Requires for endpoints which `inputChannel` is `PollableChannel`. In our case it is necessary for
two Cafe `queues` - hot and iced (see below #18). Here we use the `Pollers` factory from DSL project to get a gain of
method-chain fluent API. Note, the `Pollers` can be used directly from the `IntegrationFlow` definition, when we are
interested in specific `poller` for concrete endpoint.

<a name="line12"/>
12. The `IntegrationFlow` bean definition. It is a central component of Spring Integration Java DSL, although it does
 not play any role at runtime, just on the bean registration phase. All other code below registers Spring
 Integration components (`MessageChannel`, `MessageHandler`, `EventDrivenConsumer`, `MessageProducer`,
 `MessageSource` etc.) in the `IntegrationFlow` object, which is parsed from `IntegrationFlowBeanPostProcessor` to
 process those components and register them as beans in the application context, if they aren't yet.

<a name="line13"/>
13. The `IntegrationFlow` is `Consumer` functional interface, so we can minimize our code a bit and concentrate just
only on the integration scenario requirements. Its `Lambda` accepts `IntegrationFlowDefinition` as an argument. This
class offers comprehensive bunch of methods which can be composed to the `chain` and we call them `EIP-methods`,
because they provide implementations for EI patterns and populate components from Spring Integration Core. On the bean
registration phase the `IntegrationFlowBeanPostProcessor` converts this inline (Lambda) `IntegrationFlow` to the
`StandardIntegrationFlow` and processes its components. The same we can achieve using `IntegrationFlows` factory, but
 we find the Lambda definition as less noisy. An `IntegrationFlow` definition using Lambda populates `DirectChannel`
 as an `inputChannel` of the flow and it is registered in the application context as bean with the name
 `orders.input` in this our sample. That's why we use that name for the `Cafe` gateway.

<a name="line14"/>
14. Since our integration flow accepts message through the `orders.input` channel we are ready to consume and process
 them. The first EIP-method in our scenario is `.split()`. As long as we know the message `payload` from `orders.input`
 channel is `Order` domain object, we can simply use its type here to get a gain from Java 8 `method-reference`
 feature. The first parameter is a type of message `payload` we expect, and the second is method reference to the
 `getItems`, which returns `Collection<OrderItem>`. So, we ready to perform `split` EI pattern, when we send each
 collection entry as separate message to the next channel. On background the `.split()` registers
 `MethodInvokingSplitter` `MessageHandler` implementation and the `EventDrivenConsumer` for that `MessageHandler` and
  for the `orders.input` as `inputChannel`.

<a name="line15"/>
15. The `.channel()` EIP-method allows to specify the concrete `MessageChannel` between endpoints, as it is done via
`output-channel`/`input-channel` attributes pair with Spring Integration XML configuration. By default endpoints in the
DSL integration flow definition are wired with `DirectChannel`s, which get the bean names based on the `IntegrationFlow`
bean name and `index` in the flow chain. In this case we use another `Lambda` expression, which suggest to select
specific `MessageChannel` implementation from its `Channels` factory and configure them with fluent API. The current
channel here is `ExecutorChannel` to allow to distribute messages from `splitter` to separate `Thread`s, to process
them in parallel in the downstream flow.

<a name="line16"/>
16. The next EIP-method in our scenario is `.route()`, to sever `hot/iced` to different Cafe kitchens. We again
use here the method reference feature to get the `routingKey` from incoming message. The second Lambda parameter
represents a `router mapping` - something similar to `<mapping>` sub-element for the `<router>` component from
Spring Integration XML configuration. However we are here with Java and can go a bit further with its Lambda support!
The Spring Integration Java DSL introduced `subflow` definition for the `router` in addition to traditional `channel
mapping`.

<a name="line17"/>
17. So, the `.subFlowMapping()` specifies the integration flow for the current router's `mappingKey`. We have in
this samples two subflows - `hot` and `iced`. The subflow is the same `IntegrationFlow` functional interface, therefore
we can do with its Lambda exactly the same what we do on top level `IntegrationFlow` definitions. The subflows don't
have any runtime dependency with its parent, it's just logical "band" between them. What is important to know
regarding `.subFlowMapping()` that each subflow returns its result to the parent flow, like we can continue the flow
when we specify a `default-output-channel` for the `<router>` component. That's why we have `.transform()`
EIP-method afterwards.

<a name="line18"/>
18. As we already know Lambda definition for `IntegrationFlow` starts from `[FLOW_BEAN_NAME].input` `DirectChannel`,
so it may be a question "how does it work here if we specify `.channel()` again?". The DSL takes care of such a case
and wires those two channels with `BridgeHandler` and endpoint for that one. In our sample we use here restricted
`QueueChannel` to reflect the Cafe kitchen busy state from the real life. And here it is a place where we need that
`global poller` for the next endpoint which is listening on this channel.

<a name="line19"/>
19. The `.publishSubscribeChannel()` EIP-method is a variant of the `.channel()` for the
`MessageChannels.publishSubscribe()`, but with the `.subscribe()` option when we can specify subflow as subscriber to
the channel. Right, subflow one more time! So, subflows can be specified to any depth. Independently of presence
`.subscribe()` subflows, the next endpoint in the parent flow is also subscriber to this `.publishSubscribeChannel()`.
Since we are here in the `.route()` subflow already the last subscriber is implicit `BridgeHandler` which just pops the
message to the top level - to similar implicit `BridgeHandler` to pop message to the next `.transform()` endpoint in
the main flow. And one more note to this current position of our flow. Previous EIP-method is
`.channel(c -> c.queue(10))` and this one is for `MessageChannel` too. So, they are tied with implicit
`BridgeHandler` as well. In real application we could avoid this `.publishSubscribeChannel()` just with the single
`.handle()` for the Cafe kitchen, but our goal here to cover DSL features as much as possible. That's why we distribute
the kitchen work to several subflows for the same `PublishSubscribeChannel`.

<a name="line20"/>
20. The `.subscribe()` method accepts an `IntegrationFlow` as parameter, which can be specified as Lambda to
configure subscriber as `subflow`. We use here several subflow subscribers to avoid multi-line Lambdas and cover some
 DSL as we as Spring Integration capabilities.

<a name="line21"/>
21. Here we use simple `.handle()` EIP-method just to block current Thread for some timeout to demonstrate how
quickly the Cafe kitchen prepares a drink. Here we use Google Guava `Uninterruptibles.sleepUninterruptibly`, because
it looks horrible to `try...catch` exceptions within Lambda expression, although you can do that and your Lambda will
be multi-line. Or you can move that code to the separate method and use it here as `method reference`. Since we don't
use any `Executor` on the `.publishSubscribeChannel()` all subscribers will be be performed one by one in the root
Thread, in our case it is one of `TaskScheduler`'s Threads from `poller` on the previous `QueueChannel`. That's why
this `sleep` blocks all downstream process and allows to demonstrate the `busy state` for that restricted to 10
`QueueChannel`.

<a name="line22"/>
22. The next subflow subscriber which will be performed only after that `sleep` with 1 second for `iced` drink. We
use here one more subflow because `.handle()` of previous one is `one-way` with the nature of Lambda for
`MessageHandler`. That's why to go ahead with process of our whole flow we have several subscribers: some of subflows
finish after their work and don't return anything to the parent flow.

<a name="line23"/>
23. The `transformer` in the current subscriber subflow is to convert the `OrderItem` to the friendly STDOUT message for
the next `.handle`. Here we get gain with generics as well as with the Lambda expression. On the background it is a
`GenericTransformer` functional interface.

<a name="line24"/>
24. The `.handle()` here just demonstrate how to use Lambda expression to print message `payload` to the STDOUT.
It is a signal that our drink is ready. And after that the one more (implicit) subscriber to the
`PublishSubscribeChannel` just shifts message with `OrderItem` to the `.transform()` in the main flow.

<a name="line25"/>
25. The `.subFlowMapping()` for the `hot` drinks. Actually it is similar to the previous `iced` drinks subflow, but
with specific `hot` business logic.

<a name="line26"/>
26. The `sleepUninterruptibly` for `hot` drinks. Right, we need more time to boil the water!

<a name="line27"/>
27. The main `OrderItem` to `Drink` `transformer`, which is performed when the `.route()` subflow returns its result
after Cafe kitchen subscribers have finished preparing the drink.

<a name="line28"/>
28. The `.aggregate()` EIP-method provides similar options to configure `AggregatingMessageHandler` and its endpoint,
like we can do that with `<aggregator>` component from Spring Integration XML configuration. Of course, with Java DSL
we have more power to configure aggregator just in place, without any other extra beans. And Lambdas come to the rescue!
From Cafe business logic perspective we compose the `Delivery` for the initial `Order`, since we `.split()` the last
one to the `OrderItem`s from the beginning.

<a name="line29"/>
29. The `.outputProcessor()` of the `AggregatorSpec` allows to emit custom result after aggregator completes the
group. It's an analogue of `ref`/`method` from `<aggregator>` component or the `@Aggregator` annotation on POJO method.
Our goal here to compose a `Delivery` for all `Drink`s.

<a name="line30"/>
30. As you see we use here the Java 8 `Stream` feature for `Collection`. We iterate over messages from `MessageGroup`
 and convert (`map`) each of them to its `Drink` `payload`. The result of the `Stream` (`.collect()`) is passed to the
`Delivery` constructor. The `Message` with that payload is sent to the next endpoint in our Cafe scenario.

<a name="line31"/>
31. The `.correlationStrategy()` Lambda demonstrates how we can customize an aggregator behaviour. Of course, we can
rely here just only on a built-in `SequenceDetails` from Spring Integration, which is populated by default from
`.split()` in the beginning of our flow to each splitted message, but the Lambda sample for the `CorrelationStrategy`
looks good as well. The second argument in this line for the `.aggregate()` EIP-method is for `endpointConfigurer` to
customize options like `autoStartup`, `requiresReply`, `adviceChain` etc. We use here `null` to show that we rely
on the default options for endpoint. Many of EIP-methods provide overloaded versions with and without
`endpointConfigurer`, but we remain only the single version for `.aggregate()` to avoid explicit cast for
`AggregatorSpec` Lambda argument. That's because the aggregator can be used by default and we may be interested in
only endpoint options or even without them - the `.aggregate()` variant without arguments.

<a name="line32"/>
32. It is the end of our flow - the `Delivery` is delivered to the client! We just print here the message `payload`
to the STDOUT using out-of-the-box `CharacterStreamWritingMessageHandler` from Spring Integration Core. This is a
case to show how existing components from Spring Integration Core (and its modules) can be used from Java DSL.


Well, we have finished describing the Cafe Demo sample based on the Spring Integration Java DSL.
Compare it with [XML sample](https://github.com/spring-projects/spring-integration-samples/tree/master/applications/cafe/cafe-si)
to get more information regarding Spring Integration at all.

It isn't an overall tutorial to the DSL stuff. We don't review here the `endpointConfigurer` options, `Transformers`
factory, the `IntegrationComponentSpec` hierarchy, the `NamespaceFactories`, how we can specify several
`IntegrationFlow` beans and wire them to the single application etc., see
[Reference Manual](https://github.com/spring-projects/spring-integration-java-dsl/wiki/Spring-Integration-Java-DSL-Reference)
for more information.

At least this line-by-line tutorial should show you Spring Integration Java DSL basics and its seamless fusion between
Spring Framework Java & Annotation configuration, Spring Integration foundation and Java 8 Lambda support!
