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
````