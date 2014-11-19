Dear Spring Community!

We recently released [Spring Integration 4.1.GA](https://spring.io/blog/2014/11/11/spring-integration-and-amqp-releases-available), before that there had been an announcement for the [Spring Integration Java DSL 1.0 RC1](https://spring.io/blog/2014/10/31/spring-integration-java-dsl-1-0-rc1-released), so it's not a secret that the GA release for the Spring Integration Java DSL should be soon. Yes, our plans are for the current week. 

However before that I want to introduce Spring Integration Java DSL to you as line by line tutorial based on some classical integration sample - [Cafe Demo](https://github.com/spring-projects/spring-integration-samples/tree/master/dsl/cafe-dsl). We describe here the [Spring Boot](http://projects.spring.io/spring-boot/) support, Spring Framework [Java and Annotation](http://docs.spring.io/spring/docs/current/spring-framework-reference/htmlsingle/#beans-java) configuration, the [`IntegrationFlow`](https://github.com/spring-projects/spring-integration-java-dsl/blob/master/src/main/java/org/springframework/integration/dsl/IntegrationFlow.java) feature and pay tribute to Java 8 [Lambda](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html) support which was an inspiration to figure out the DSL style. Of course, the [Spring Integration Core](http://projects.spring.io/spring-integration/) won't be behind the corner.

The purpose of `Cafe Demo` application to demonstrate how EIP can be used to reflect the `order-delivery` scenario in a cafe from real life. With this application we do several drink orders - hot and iced. After run the application we can see in the standard output (`System.out.println`) how cold drinks are prepared quicker than hot. However the delivery for the whole order is postponed until hot drink will be ready.

To reflect the domain model we have several classes: `Order`, `OrderItem`, `Drink` and `Delivery`. They all are mentioned in the integration scenario, but we won't analyze them here, because they are enough simple to pay attention to them.

The source code for our application is placed only in the single class and here it is:
````java
@Configuration                       // 1
@EnableAutoConfiguration             // 2
@IntegrationComponentScan            // 3
public class Application {

	public static void main(String[] args) throws Exception {
		ConfigurableApplicationContext ctx = SpringApplication.run(Application.class, args);   // 4

		Cafe cafe = ctx.getBean(Cafe.class);                                                   // 5
		for (int i = 1; i <= 100; i++) {                                                       // 6
			Order order = new Order(i);
			order.addItem(DrinkType.LATTE, 2, false);
			order.addItem(DrinkType.MOCHA, 3, true);
			cafe.placeOrder(order);
		}

		System.out.println("Hit 'Enter' to terminate");                                        // 7
		System.in.read();
		ctx.close();
	}

	@MessagingGateway                                                                          // 8
	public interface Cafe {

		@Gateway(requestChannel = "orders.input")                                              // 9
		void placeOrder(Order order);

	}

	private AtomicInteger hotDrinkCounter = new AtomicInteger();                               // 10

	private AtomicInteger coldDrinkCounter = new AtomicInteger();                              // 11

	@Bean(name = PollerMetadata.DEFAULT_POLLER)
	public PollerMetadata poller() {                                                           // 12
		return Pollers.fixedDelay(1000).get();
	}

	@Bean
	public IntegrationFlow orders() {                                                          // 13
		return f -> f                                                                          // 14
				.split(Order.class, Order::getItems)                                           // 15
				.channel(c -> c.executor(Executors.newCachedThreadPool()))                     // 16
				.<OrderItem, Boolean>route(OrderItem::isIced, mapping -> mapping                                // 17
						.subFlowMapping("true", sf -> sf                                       // 18
								.channel(c -> c.queue(10))                                     // 19
								.publishSubscribeChannel(c -> c                                // 20
										.subscribe(s ->                                        // 21
												s.handle(m -> 
														Uninterruptibles.sleepUninterruptibly(1, TimeUnit.SECONDS)))// 22
										.subscribe(sub -> sub                                  // 23
												.<OrderItem, String>transform(p ->                             // 24
														Thread.currentThread().getName()
																+ " prepared cold drink #"
																+ this.coldDrinkCounter.incrementAndGet()
																+ " for order #" + p.getOrderNumber() + ": " + p) // 25
												.handle(m -> System.out.println(m.getPayload())))))               // 26
						.subFlowMapping("false", sf -> sf                                       // 27
								.channel(c -> c.queue(10))
								.publishSubscribeChannel(c -> c
										.subscribe(s ->
												s.handle(m -> 
														Uninterruptibles.sleepUninterruptibly(5, TimeUnit.SECONDS)))// 28
										.subscribe(sub -> sub
												.<OrderItem, String>transform(p ->
														Thread.currentThread().getName()
																+ " prepared hot drink #"
																+ this.hotDrinkCounter.incrementAndGet()
																+ " for order #" + p.getOrderNumber() + ": " + p)
												.handle(m -> System.out.println(m.getPayload()))))))
				.<OrderItem, Drink>transform(orderItem ->                                                            // 29
						new Drink(orderItem.getOrderNumber(),
								orderItem.getDrinkType(),
								orderItem.isIced(),
								orderItem.getShots()))                                                // 30
				.aggregate(aggregator -> aggregator                                                   // 31
						.outputProcessor(g ->                                                         // 32
								new Delivery(g.getMessages()
										.stream()
										.map(message -> (Drink) message.getPayload())
										.collect(Collectors.toList())))                               // 33
						.correlationStrategy(m -> ((Drink) m.getPayload()).getOrderNumber()), null)   // 34
				.handle(CharacterStreamWritingMessageHandler.stdout());                               // 35
	}

}
````