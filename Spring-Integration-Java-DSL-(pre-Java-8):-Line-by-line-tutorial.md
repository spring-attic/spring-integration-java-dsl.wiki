Dear Spring Community!

Recently we published the [Spring Integration Java DSL: Line by line tutorial](https://spring.io/blog/2014/11/25/spring-integration-java-dsl-line-by-line-tutorial), which has been like some Java 8 Lambda support tutorial. We received several recalls that this is good introduction to the Framework, but it scares a bit those users who can't move to the Java 8 and, therefore, aren't familiar with `Lambdas` still.

Do not miss those Spring Integration users who want get rid of XML configuration in favor of Java & Annotation configuration, we provide this `line-by-line tutorial` to demonstrate that even without `Lambdas` we get a gain from Spring Integration Java DSL usage.

We analyse here the same [Cafe Demo](https://github.com/spring-projects/spring-integration-samples/tree/master/dsl/cafe-dsl), but pre Java 8 variant for configuration. Many options are the same, so we just copy/paste here their description to achieve a complete picture. Since this Spring Integration Java DSL configuration is fully different from the previous Java 8 style, it will be useful for all users to get a knowlage how we can achieve the same result with a rich variety of options provided by Spring Integration Java DSL.

Well, the source code for our application is placed only in a single class, which is `Boot` application in the end; significant lines are annotated with a number corresponding to the comments, which follow:

<table cellpadding="0" cellspacing="0" border="0">
   <tr>
     <td>1</td>
     <td>
     ````java
@SpringBootApplication
@IntegrationComponentScan
public class Application {

	public static void main(String[] args) throws Exception {
		ConfigurableApplicationContext ctx = SpringApplication.run(Application.class, args);

		Cafe cafe = ctx.getBean(Cafe.class);
		for (int i = 1; i <= 100; i++) {
			Order order = new Order(i);
			order.addItem(DrinkType.LATTE, 2, false);
			order.addItem(DrinkType.MOCHA, 3, true);
			cafe.placeOrder(order);
		}

		System.out.println("Hit 'Enter' to terminate");
		System.in.read();
		ctx.close();
	}

	@MessagingGateway
	public interface Cafe {

		@Gateway(requestChannel = "orders.input")
		void placeOrder(Order order);

	}

	private AtomicInteger hotDrinkCounter = new AtomicInteger();

	private AtomicInteger coldDrinkCounter = new AtomicInteger();

	@Bean(name = PollerMetadata.DEFAULT_POLLER)
	public PollerMetadata poller() {
		return Pollers.fixedDelay(1000).get();
	}

	@Bean
	public IntegrationFlow orders() {
		return IntegrationFlows.from("orders.input")
				.split(Order.class, Order::getItems)
				.channel(c -> c.executor(Executors.newCachedThreadPool()))
				.<OrderItem, Boolean>route(OrderItem::isIced, mapping -> mapping
						.subFlowMapping("true", sf -> sf
								.channel(c -> c.queue(10))
								.publishSubscribeChannel(c -> c
										.subscribe(s -> s.handle(m -> Uninterruptibles.sleepUninterruptibly(1, TimeUnit.SECONDS)))
										.subscribe(sub -> sub
												.<OrderItem, String>transform(p ->
														Thread.currentThread().getName()
																+ " prepared cold drink #" + this.coldDrinkCounter.incrementAndGet()
																+ " for order #" + p.getOrderNumber() + ": " + p)
												.handle(m -> System.out.println(m.getPayload())))))
						.subFlowMapping("false", sf -> sf
								.channel(c -> c.queue(10))
								.publishSubscribeChannel(c -> c
										.subscribe(s -> s.handle(m -> Uninterruptibles.sleepUninterruptibly(5, TimeUnit.SECONDS)))
										.subscribe(sub -> sub
												.<OrderItem, String>transform(p ->
														Thread.currentThread().getName()
																+ " prepared hot drink #" + this.hotDrinkCounter.incrementAndGet()
																+ " for order #" + p.getOrderNumber() + ": " + p)
												.handle(m -> System.out.println(m.getPayload()))))))
				.<OrderItem, Drink>transform(orderItem ->
						new Drink(orderItem.getOrderNumber(),
								orderItem.getDrinkType(),
								orderItem.isIced(),
								orderItem.getShots()))
				.aggregate(aggregator -> aggregator
						.outputProcessor(g ->
								new Delivery(g.getMessages()
										.stream()
										.map(message -> (Drink) message.getPayload())
										.collect(Collectors.toList())))
						.correlationStrategy(m -> ((Drink) m.getPayload()).getOrderNumber()), null)
				.handle(CharacterStreamWritingMessageHandler.stdout())
				.get();
	}

}
````
     </td>
   </tr>
</table>
