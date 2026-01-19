## 介绍一下Spring的IOC
IOC（inversion of control）是控制反转的意思。
传统的创建对象方式是我们自己控制的，如果一个对象需要依赖其他对象，手动new一个对象出来。
而在IOC 中，控制关系发生了反转。把对象生命周期的控制权转移到了Spring容器中，容器负责创建和管理对象，在需要的时候把它们注入到程序中。

## 依赖注入（DI）是什么
指的是容器在实例化对象的时候把它依赖的类注入给它。有的说法 IOC 和 DI 是一回事，IOC 是思想，DI 是 IOC 的实现。

## 为什么要使用 IOC 呢？
主要目的是为了解耦，硬编码会造成对象间的过度耦合，使用 IOC 之后，我们可以不用关心对象间的依赖，专心开发应用就行。

## 依赖注入的方式有几种
有三种，分别是构造器、setter方法、属性注入。分别在对应的字段或者方法上加注解就可以了。


## Spring的List和Map自动注入
1. 痛点：同一个业务接口有多个实现类。比如支付模块，有支付宝、微信、银联等多种渠道。 以前的代码里，我们通常会写大量的 if-else 或者 switch-case 来判断用户选择了哪个渠道，然后去 new 对应的对象。 
这种写法不仅代码臃肿，而且每次接入一个新的支付渠道，我都得去改核心业务代码，风险很大。
2. 解决方案：为了解决这个问题，Spring利用了集合注入特性来解决这个问题。我定义一个统一的支付接口，然后让所有的支付渠道类（如 AliPayService、WeChatPayService）都实现这个接口，并注册为 Spring Bean。
然后在调用方中直接注入一个List<Interface>或者Map<String,Interface>，在对应的字段上加上@Autowired注解就可以了。
3. 核心原理：Spring发现我们要注入的是一个 Map<String,Interface>或者是List<Interface>的时候，它会自动扫描容器中所有该接口的实现类。对于Map会把Bean的名字作为Map的key，把Bean实例作为Map的value。
对于List，会把所有的实现类打包成一个列表注入。
4. 收益：这样一来，我的业务代码就变得非常干净。 当用户发起支付时，我只需要根据前端传来的标识（比如 'aliPay'），直接从 Map 中 get('aliPay') 就能拿到对应的服务实例，就不用if-else了。
当有新的支付渠道介入，只需要在新增一个实现类并加上 @Service 注解即可，不需要修改任何原有的调用逻辑。如果业务需要用 Enum 或 Integer 做 Key，我通常的做法是，在 @PostConstruct 里做一次二次封装，手动转换一次。

## 如果注入 List，顺序是随机的吗？怎么控制顺序
默认顺序是不确定的，可能跟加载顺序有关。如果业务对顺序敏感（比如责任链模式），我会在实现类上添加 @Order 注解，或者实现 Ordered 接口，Spring 注入 List 时就会自动按这个顺序排列。

## Map 的 Key 只能是 Bean 的名字吗？如果是枚举怎么办
是的，Spring 自动注入 Map 时，Key 默认就是String类型的 Bean Name。如果你想用自定义的枚举（Enum）作为 Key，需要自己在 @PostConstruct 里做一次二次封装，手动把 Map 转换一次。


## 为什么Spring不建议使用基于字段的依赖注入
在实践比较推荐使用构造器注入，使用字段注入的方式可能会带来空指针风险。
1. 构造器注入能保证对象在被 new 出来的时候就是‘完全初始化’的状态。如果使用字段注入，对象创建后可能出现依赖还未注入的情况，调用方可能会报空指针异常。
2. 通过构造器注入，可以把字段声明成final修饰的，防止对象引用被修改。而通过字段注入的话，字段就不能声明成final的了。
3. 单一职责问题：就是一个类只能做一件功能。使用字段注入的话，随着业务的迭代，字段越来越多，我们是很难发现已经中违背了单一职责原则。
4. 单元测试不方便，如果使用字段注入，写单元测试的时候就要通过反射或者启动Spring容器才能注入字段，让代码变的复杂。

## 构造器注入如果有循环依赖怎么办
构造器注入在遇到循环依赖时，Spring 启动会直接抛出异常，这样就暴露了我们的设计问题。可以通过重构代码解决，打破循环。如果实在没法修改，可以通过@Lazy注解来延迟加载其中一个Bean。

## 什么是Spring的循环依赖问题
循环依赖是指两个或多个bean之间相互依赖，形成了一个闭环。导致容器在创建bean的时候不能确定初始化顺序，导致初始化失败。
1. 对于字段或者Setter注入方式造成的循环依赖，Spring可以通过三级缓存解决
2. 对于构造器造成的循环依赖，Spring只能通过@Lazy注解或者优化代码的方式来解决。
3. 发生循环依赖，说明代码的耦合度过高，官方认为循环依赖是一种糟糕的设计，所以在SpringBoot 2.6以前，是默认支持循环依赖的，但是在 SpringBoot 2.6 开始，默认已经不开启对循环依赖的支持了，
需要通过配置开启。或者对于局部的循环依赖，可以@Lazy注解来解决。当然，最根本的办法还是要重构代码，消除循环依赖。

## 什么是Spring的三级缓存
Spring的三级缓存是用来解决在单例模式下的通过setter或者字段注入的方式产生的循环依赖问题的。通过构造器注入的循环依赖，三级缓存是解决不了的。
1. ‌创建A对象:Spring开始创建对象A,在A对象的创建过程中，它需要依赖B 对象，由于B对象还没有创建，Spring会把用于创建A对象的工厂对象放入三级缓存中。
2. 创建B对象：Spring开始创建B对象，在B对象的创建过程中，它需要依赖A对象，Spring检查三级缓存，找到用于创建A对象的工厂对象，使用这个工厂对象创建一个A对象的早期引用，并把它放入到二级缓存中。B对象现在可以使用这个早期引用来完成自己的初始化。
3. ‌完成A和B对象的初始化‌: 一旦B对象完成初始化，它会被放入一级缓存中。A对象接着完成它的初始化过程，此时它可以访问到完整的B对象实例，然后也被放入一级缓存中。
4. Spring 通过三级缓存解决循环依赖的核心逻辑是：在 Bean 实例化之后、属性注入之前，将它的工厂对象放入三级缓存提前暴露。
当发生循环依赖时，被依赖方可以通过三级缓存拿到这个早期对象（如果是代理对象则提前生成），从而完成依赖注入，打破死循环。

## 为什么构造器注入无法解决循环依赖
Spring通过三级缓存解决循环依赖，其核心是在Bean实例化后、属性注入前通过三级缓存暴露早期引用，来打破循环依赖。
但构造器注入要求注入前对象必须实例化完成，比如说A依赖B，B依赖A，A在实例化的时候B必须实例化完成，而B对象在实例化的时候也要求A必须实例化完成，形成死循环，没有办法提前暴露引用，缓存机制也用不上，就没办法解决。

## 为什么原型模式不能解决循环依赖的问题
因为原型模式的对象每次请求都创建新实例，不能使用单例缓存进行引用的共享。如果两个原型模式的对象相互依赖，Spring在启动的时候就会直接抛出异常。

## 为什么需要三级缓存？只有二级行不行？
如果没有 AOP，只有二级缓存确实够用了。但是， 如果 A 被 AOP 代理了，比如有事务注解，那么 B 注入的应该是 A 的代理对象，而不是 A 的原始对象。
Spring是在Bean生命周期的最后一步才创建代理对象的，如果在 A 刚实例化，还没有初始化完成就直接把它放入二级缓存，那么 B 拿到的是 A 的原始对象，而不是 A 的代理对象。
三级缓存存储的是一个Factory，当 B 需要 A 时，调用这个 Factory，Factory内部会判断，如果 A 需要代理，打破 A 的生命周期，提前把 A对象的代理对象生成出来，然后返回给 B，然后把这个代理对象放入二级缓存。
保证 B 拿到的是A的代理对象。

## @Lazy能解决循环依赖问题吗
可以。 Spring 创建 A 时，发现它依赖 B，但 B 被标记为 @Lazy。那么不会立即初始化 B，而是注入一个 B 的代理对象。等到A第一次真正调用B的方法的时候，代理对象才会触发 B 的实际初始化。
这个时候B 初始化的时候再去注入 A，由于 A 已经存在，循环依赖被解开。

## Autowired和Resource的关系
1. 支持方不同
- Autowired是Spring提供的自动注入注解，只有Spring容器会支持。
- Resource是JDK官方提供的自动注入注解（JSR-250）。它是一个标准或者约定，所有的IOC容器都会支持这个注解。
2. byName和byType匹配顺序不同
- Autowired在获取bean的时候，先是byType的方式，再是byName的方式。
- Resource在获取bean的时候，和Autowired恰好相反，先是byName方式，然后再是byType方式。
3. 作用域不同
- Autowired可以作用在构造器，字段，setter方法上
- Resource 只可以使用在字段，setter方法上，不支持构造器注入
4. 可选性不同
- Autowire可以通过 required = false属性设置依赖bean可以不必须存在。如果找不到要注入 Bean 时会注入 null，不报错。
- Resource没有直接的 required属性。用它注入的Bean必须存在。如果找不到匹配的 Bean，会抛出异常。

## Spring Bean的生命周期是怎么样的
1. ‌实例化：容器通过反射调用 Bean 的构造函数，这个时候对象已经被创建出来了，内存分配了，但属性都是空的
2. 属性赋值：容器解析依赖注入（字段注入，Setter方法注入）并为Bean中的属性设置值
3. 初始化
- 初始化扩展：Aware 接口回调，检查 Bean 是否实现了各种 Aware 接口。如果实现了，Spring 就把相应的资源传给它。让 Bean 能获取容器的信息。
- 初始化前（BeanPostProcessor-Before）：在Bean初始化之前，通过BeanPostProcessor接口对Bean进行一些前置处理，@PostConstruct注解就是在这里处理的。
- 初始化：调用InitializingBean接口的afterPropertiesSet方法或通过init-method属性指定的初始化方法。
- 初始化后：（BeanPostProcessor-After）：如果这个 Bean 需要被代理，比如AOP动态代理就是在这里完成的，Spring 会在这里将原始 Bean 替换为代理对象。
4. 使用Bean：Bean已经初始化完成，可以被容器中的其他Bean使用。
5. 销毁：当容器关闭时，执行销毁逻辑
>- @PreDestroy 注解方法
>- DisposableBean.destroy() 接口方法
>- 自定义 destroy-method

## BeanPostProcessor有什么用
相当于是一个对象创建的拦截器，用来在对象初始化前和初始化后做一些操作。比如@PostConstruct和AOP代理对象的生成都是在这里完成的。

## 实例化（Instantiation）和初始化（Initialization）有什么区别？
- 实例化是“把对象 new 出来”，分配内存，此时属性是空的。
- 初始化是“执行业务上的启动逻辑”，比如加载配置、连接数据库、预热缓存等，此时属性已经注入完毕。


## 为什么 AOP 是在初始化后创建的？
因为要保证 Bean 已经被完整地配置好了，也就是属性注入完了、初始化逻辑执行完了，是一个完全体，然后再给它包上一层代理。如果过早代理，代理对象里的原始对象可能还是个半成品。
如果有循环依赖的话，AOP 会通过三级缓存提前发生，这是特殊情况。

## @Transactional 是通过AOP实现的吗
是的

## @PostConstruct、init-method和afterPropertiesSet执行顺序
他们的执行顺序是：构造函数>依赖注入>aware接口>@PostConstruct > afterPropertiesSet > init-method

## A和B对象都需要afterPropertiesSet才能用，但是A对象的afterPropertiesSet方法中调用了B对象的方法，但是B对象的afterPropertiesSet还没执行，导致B对象报空指针异常
1. 在A中使用@DependsOn("beanB")注解强制排序，初始化A之前，B要先初始化完成
2. 如果不想关心谁先谁后，可以实现SmartInitializingSingleton接口，在afterSingletonsInstantiated中调用。在这里容器中所有的Bean都已经初始化完成了。
3. 改为构造器注入，Spring为了new A（B b），就必须先把B创建好，初始化好以后，才能拿到完整的B传递给A的构造函数。

## @PostConstruct、init-method属性和afterPropertiesSet方法区别
1. 执行顺序：@PostConstruct > afterPropertiesSet > init-method
2. 区别
- @PostConstruct 是 Java 标准注解，不是Spring特有的
- afterPropertiesSet 是 Spring 接口，耦合度高，一般只在写 Spring 扩展组件时才用。
- init-method 是零侵入的，主要用于整合第三方代码（因为改不了源码）

## 如果想要在property注入好了执行一些业务逻辑，是不是必须用afterPropertiesSet方法？
1. @PostConstruct、afterPropertiesSet 和 init-method 这三个，全都是在属性注入（Dependency Injection）完全结束后才执行的。
2. afterPropertiesSet是命名的问题，导致用户的误解。

## 介绍一下Spring的AOP
Spring 的 AOP（Aspect-Oriented Programming，面向切面编程）是 Spring 框架中的一项核心特性，用于将应用中的横切关注点与业务逻辑解耦。横切关注点通常指的是日志记录、安全控制、事务管理、性能监控等，它们往往会散落在多个业务模块中，造成代码冗余和维护困难。AOP 的核心思想是通过“切面”将这些公共逻辑从业务代码中抽离出来，并在程序运行时以动态代理或字节码增强的方式将其织入到目标对象的方法调用中。
1. AOP是面向切面编程，它主要可以把一些公共的、和业务逻辑没有关系的代码从业务逻辑中抽象出来，比如日志记录，权限校验。像事务管理和全局异常处理都是AOP的思想体现。
2. AOP主要涉及几个核心概念
- 切面（Aspect）：就是我们要织入的代码逻辑类。
- 切点（Pointcut）：定义了代码要织入到哪些方法上（通常用表达式匹配）。
- 通知（Advice）：定义了代码在什么时候执行。比如方法执行前（@Before）、执行后（@After）、或者环绕执行（@Around）。环绕通知（@Around）是最强大的，因为它不仅能控制目标方法的执行，还能修改返回值和处理异常。
3. Spring AOP 的底层实现，核心是动态代理，Spring 会为目标对象生成一个代理对象。我们在代码里拿到的 Bean，其实都是这个代理对象。它的代理实现主要有两种方式
- JDK 动态代理：这是基于接口的。如果目标对象实现了接口，Spring 默认用这个
- CGLIB 代理：这是基于继承的。如果目标对象没有实现接口，Spring 会通过 CGLIB 字节码技术生成一个子类作为代理。
- 不过在 Spring Boot 2.x 之后，为了性能和方便，默认倾向于强制使用 CGLIB 了。

## AOP的五种通知类型都包含什么
1. @Before（前置通知）：方法执行前执行。
2. @AfterReturning（返回后通知）：方法成功返回结果后执行。
3. @AfterThrowing（异常通知）：方法抛出异常后执行。
4. @After（后置通知）：无论成功还是失败，最后都会执行（类似 finally 块）。
5. @Around（环绕通知）：最强大。它包围了目标方法，你可以在里面决定是否执行目标方法，甚至修改返回值。

## Spring的AOP在什么场景下会失效
Spring AOP失效的原因，一般是因为“绕过了代理对象”或者“方法修饰符和类型限制”
1. 绕过代理对象
一般是因为类内部自调用导致的。在同一个类的内部，方法A调用方法B，方法A没有注解，方法B有AOP注解。代码直接走了目标对象的原生方法，绕过了代理类生成的AOP逻辑。
解决方法：
- 在类中注入它自身的代理对象，然后通过代理对象来调用方法。但是这样会导致循环依赖。
- 使用AopContext.currentProxy()获取当前线程绑定的代理对象，需要开启expose-proxy=true。
- 方法重构，把B方法拆分到一个单独的Service类中，然后把新的Service类注入到方法A所在的类里面。这种方式比较推荐。
2. 代理机制本身的限制
- 方法不是public的。JDK动态代理是基于接口实现的，只能代理接口中声明的方法，也就是说方法都要是public的。CGLIB代理是通过继承和重写来的方法来实现的代理机制。
private方法在子类里面不可见，所以不能被重写。protected和default方法虽然可以被子类重写，但是Spring AOP为了统一，默认也只拦截public方法。
- 方法或类是 final。CGLIB 是通过生成子类来实现代理的。final 类不能被继承，final 方法不能被重写。Spring Boot 2.x+ 默认倾向于 CGLIB。
- 方法是static。静态方法属于类，不属于实例。而 AOP 代理的是实例对象。
- 对象不受Spring管理，在代码中手动 new 一个对象，而不是通过 Spring 容器注入
- 切点表达式写错了，导致没有正确的匹配到想要增强的方法。

## Spring事务失效可能是哪些原因
Spring中的事务是通过AOP实现的，除了AOP的失效场景以外，事务还有自己的场景
1. 异常被catch捕获
> 事务切面需要捕获到异常才会执行回滚。如果你自己在业务代码里把异常 catch 住了且没抛出，切面会认为方法执行成功，就会提交事务。
2. 异常类型不匹配
> 默认情况下事务仅回滚运行时异常和Error，如果抛出的是受检异常，默认是不回滚的。例如IOException。可以通过显式指定回滚的异常类型来修改。@Transactional(rollbackFor = Exception.class)
3. 事务中用了多线程
> Spring 的事务管理是基于 ThreadLocal 的。数据库连接时绑定在当前线程上的，如果在事务方法中开启了新线程，新线程是拿不到原线程的事务连接的。如果必须要这么用，可以考虑使用手动编码的方式开启事务。
4. 事务的传播属性配置错误。
5. 数据库引擎不支持。
6. 还有一个就是需要手动配置开启事务。这个问题在SpringBoot中已经自动开启了，但是在SpringMVC需要手动开启。

## TTL能用来解决多线程导致事务失败的问题吗
从技术上，TTL 可以把 Spring 的数据库连接（Connection）传递给子线程，但是不建议这样用，多线程复用同一个连接会导致并发冲突。而且主线程和子线程的生命周期不一致。
很容易出现主线程已经 commit 关闭连接，子线程还在执行导致的报错。

## Spring的事务传播机制有哪些
Spring的事务规定了7种事务的传播行为，默认的传播机制是REQUIRED。每个事务都可以单独配置自己的传播机制。
1. 支持当前事务
- required：如果不存在事务则开启一个事务，如果存在事务则加入之前的事务，总是只有一个事务在执行
- supports：有事务则加入事务，没有事务则普通执行
- mandatory：强制有事务，没有事务则报异常
2. 不支持当前事务
- requires_new：每次执行新开一个事务，如果当前存在事务，则把当前事务挂起
- not_supported：以非事务方式运行。如果当前存在事务，则把当前事务挂起。
3. 寄生和对立
- never：以非事务方式运行。如果当前存在事务，则抛出异常。
- nested：嵌套事务，如果当前存在事务，则在嵌套事务内执行，就是创建一个保存点，嵌套事务回滚不影响父事务，反之父事务影响嵌套事务。如果没有事务，就创建一个事务。

## @Component 和 @Bean 的区别
1. 位置不同：@Component 注解作用于类，而@Bean注解作用于方法。
2. 场景不同：我们自己开发的类，使用@Component，配置组件扫描。当我们引用第三方库中的类需要装配到 Spring容器时，则只能通过 @Bean来实现。


## Bean 的作用域有哪些
1. singleton : IoC 容器中只有唯一的 bean 实例。Spring 中的 bean 默认都是单例的，是对单例设计模式的应用。
2. prototype : 每次获取都会创建一个新的 bean 实例。也就是说，连续 getBean() 两次，得到的是不同的 Bean 实例。
3. request : 每一次 HTTP 请求都会产生一个新的 bean，该 bean 仅在当前 HTTP request 内有效。
4. session : 每一个 HTTP Session 会产生一个新的 bean，只要用户不退出，这个bean就一直存在。

## Spring中拦截器和过滤器的区别
1. 规范不同：Filter 是基于 Servlet 规范的，依赖 Web 容器；而 Interceptor 是 Spring 框架特有的，依赖 Spring 上下文。
2. 执行顺序不同：Request -> Filter (过滤器) -> DispatcherServlet -> Interceptor (拦截器)-> Aspect (AOP) -> Controller
3. 核心区别：Filter 只能拿到原始的 HTTP 请求，不知道由哪个 Bean 处理。而Interceptor 可以通过 Handler 参数拿到目标 Controller 的方法信息（反射），比如方法上的注解，这在做细粒度的权限控制时非常有用。
4. 场景建议：
- Filter适合做一些与 Spring 业务逻辑无关的、底层的 HTTP 处理。比如字符编码设置，跨域处理，防XSS、SQL注入
- Interceptor适合做一些和业务逻辑比较紧密相关的处理。比如权限认证。

## BeanFactory和FactoryBean的关系
BeanFactory 是 Spring 的核心容器，负责管理容器中所有Bean的生命周期。
FactoryBean 是一个特殊的接口，它本质上是一个 Bean。通过实现这个接口，可以在运行时通过getObject()方法动态控制Bean的实例化逻辑。主要用来进行复杂类的创建，或者创建目标接口或者类的动态代理


## Spring MVC的核心流程
1. 接收请求：用户发送 HTTP 请求，请求首先到达前端控制器DispatcherServlet，它负责统一分发请求
2. HandlerMapping：DispatcherServlet通过HandlerMapping查询到URI对应的Handler，并生成一个执行链条，包含Handler本身和一些拦截器，然后返回给DispatcherServlet
3. HandlerAdapter：DispatcherServlet 拿到了 Handler，但它不会直接调用，而是通过HandlerAdapter来进行处理。
4. 执行逻辑：HandlerAdapter 经过适配，调用真正的 Controller中的方法执行业务逻辑，并返回ModelAndView
5. 解析渲染视图：DispatcherServlet 调用 ViewResolver 解析视图，最后渲染并返回。
6. 但是，现在的项目通常使用 @ResponseBody，这种情况下 Controller 直接返回数据，通过 HttpMessageConverter 转成 JSON 响应给前端，就不走视图解析器那一套了。

## Spring, Spring MVC, SpringBoot是什么关系
- Spring Framework 是核心容器，提供了 IoC 和 AOP，是所有功能的基础。
- Spring MVC 是 Spring 生态下的一个子模块，专门用来进行 Web 开发，基于 Servlet API 处理 HTTP 请求。是运行在 Spring 容器之上的。
- Spring Boot 是一个脚手架。是为了简化 Spring 应用的配置和部署。Spring Boot = Spring Framework + Spring MVC + 自动配置 + 内嵌容器 (Tomcat)

## SpringBoot和Spring的区别是什么
Spring是核心容器，提供了 IoC 和 AOP，是所有功能的基础。比如依赖注入、面向切面编程、事务管理、Web应用程序开发等。而SpringBoot的出现，主要是起到了简化Spring应用程序的开发和部署，特别是用于构建微服务和快速开发的应用程序。
相比于Spring，SpringBoot主要在这几个方面来提升了我们使用Spring的效率，降低开发成本：
- 基于约定大于配置的思想进行自动配置：如他默认读取spring.factories来加载Starter、读取application.properties或application.yml文件来进行属性配置等，降低我们的配置工作。
- 内嵌Web服务器：Spring Boot内置了常见的Web服务器（如Tomcat、Jetty），这意味着您可以轻松创建可运行的独立应用程序，而无需外部Web服务器。


## @PathVariable 和 @RequestParam 的区别
1. @PathVariable用于获取URL路径中的参数，需要配合占位符使用。 /users/{id} → /users/123
2. @RequestParam用于获取URL问号后面的查询参数。/users?id=123

## Spring常用的注解
1. Bean定义和注册的
@Controller、@RestController=@Controller + @ResponseBody、@Service、@Repository、@Component、@Bean、@Configuration
2. 依赖注入
@Autowired、@Resource、@Primary、@Qualifier、@Value
3. Web开发
@RequestMapping、@GetMapping、@PostMapping、@PutMapping、@DeleteMapping、@RequestBody、@ResponseBody、@PathVariable、@RequestParam
4. 生命周期与配置
@Bean、@PostConstruct、@PreDestroy、@Scope
5. 全局和功能型
@SpringBootApplication、@Transactional、@Aspect、@Before、@After、@Around、@EnableScheduling、@Scheduled

## Spring中如何实现多环境配置
1. 配置文件层面：通常使用 application-{profile}.yml,bootstrap-{profile}.yml 的命名方式，比如 application-dev.yml、application-prod.yml来隔离不同环境的配置。在启动的时候，可以通过命令行参数 --spring.profiles.active=prod来动态指定当前环境。
2. 代码层面：对于不同环境需要加载不同 Bean 的场景，可以使用 @Profile("dev") 注解来控制 Bean 的条件装配。
 
## @Primary 和 @Qualifier注解的作用是什么？
这两个注解都是为了解决 Spring 依赖注入中“当容器中有多个相同类型的 Bean 时，Spring 该注入哪一个”的问题
1. @Primary是作用在定义Bean的地方（类上或者@Bean方法上），告诉 Spring：“当面临多个选择时，请优先选择我。”
2. @Qualifier作用在注入 Bean 的地方。告诉Spring：“我指定要名字叫某某某的那个 Bean”。是精确指定的
3. 如果两个注解同时存在，那么@Qualifier优先级最高。如果两个都不存在，就报错。

## @RequestBody和@ResponseBody注解的作用是什么?
1. @RequestBody注解用于将HTTP请求体中的内容绑定到方法的参数上，它主要作用在方法的参数上。
2. @ResponseBody注解用于将方法的返回值直接写入HTTP响应体中，它可以标注在方法或类上。
   在Spring 4.0之后，可以使用@RestController注解替代@Controller+@ResponseBody的组合

## Spring Boot 的核心注解有哪些？
Spring Boot 最核心的注解是放在启动类上的 @SpringBootApplication，它其实是一个组合注解，有三个重要的注解构成：
1. @SpringBootConfiguration：本质上是 @Configuration，声明当前类是一个配置类。
2. @ComponentScan：默认扫描当前包及其子包下的组件（如 Controller、Service），把它们注册到容器中。
3. @EnableAutoConfiguration：开启了SpringBoot的自动配置功能。它利用 SPI 机制（加载 imports 文件或 spring.factories），结合条件注解（如 @ConditionalOnClass），自动将符合条件的配置类加载到容器中。
4. 另外，实际开发中我们还常用 @ConfigurationProperties 来读取配置文件并绑定到对象中。

## @SpringBootConfiguration和@Configuration区别
1. 在功能上两个是完全一致的。
2. 我们不需要手动写 @SpringBootConfiguration，因为你直接写 @SpringBootApplication 就好了。自己写的配置类，是需要配置@Configuration的
3. @SpringBootConfiguration 代表这是应用的“根配置”。主要是给Spring Boot 的测试框架用的。
- 当使用 @SpringBootTest 运行单元测试时，Spring 需要加载 ApplicationContext（容器）。但是容器从哪里启动呢？它需要找到主配置类。
- Spring Boot 的测试工具会在包层级中向上扫描，直到找到一个标记了 @SpringBootConfiguration 的类，把它作为配置的起点。
- 如果你用 @SpringBootConfiguration（或 @SpringBootApplication）： 测试框架能自动找到它，测试顺利运行。
- 如果你只用 @Configuration： 测试框架可能会找不到主配置类，导致报错。

## Spring Boot 是如何实现自动配置的？
启动类上的 @SpringBootApplication 注解。 它里面包含了一个名为 @EnableAutoConfiguration 的注解。 它的意思是告诉 Spring Boot，“请开启自动配置功能”。
它通过 @Import 导入了一个类，叫 AutoConfigurationImportSelector（自动配置导入选择器）。
这个 Selector 会利用 SPI 机制，去扫描所有 Jar 包下的配置文件（旧版本是 spring.factories，新版本是 imports 文件）。它会将文件里列出的所有自动配置类加载进来作为候选名单。
这些配置类上都加了 @Conditional 系列注解（比如 @ConditionalOnClass）。只有满足条件的配置类，才会真正被实例化并注册到 Spring 容器中。


## @Configuration的作用
1. @Configuration 的主要作用是声明一个类为配置类，用于替代传统的 XML 配置文件。
Spring 容器启动时，会优先加载被 @Configuration 标记的类，根据里面的逻辑初始化 Bean。
2. 它和普通组件最大的区别在于对‘方法调用’的拦截机制：
- 如果加上 @Configuration，Spring 会利用 CGLIB 动态代理技术，增强这个类。这被称为 Full 模式。
>- 在这种模式下，我们在 @Bean 方法之间互相调用，代理对象会拦截方法调用，去容器里检查 Bean 是否已存在。如果存在就直接返回，保证了 Bean 的 单例性（Singleton）。
- 如果不加 @Configuration（或者只加 @Component），这被称为 Lite 模式。
>- 此时没有代理增强。如果在方法内部直接调用另一个 @Bean 方法，就会把它仅仅当成一个普通的 Java 方法调用，导致重复创建对象，破坏了 Spring 的单例约束。
所以，只要涉及配置类内部的 Bean 依赖，就必须使用 @Configuration。
3. Configuration = @Component + CGLIB 代理（保证单例）。

## 介绍一下@Conditional
@Conditional的作用是根据条件，动态决定是否将 Bean 注册到容器中。它底层依赖于 Condition 接口的 matches() 方法。Spring 在解析配置类时，会调用这个方法，返回 true 则加载 Bean，false 则跳过。
它有一些衍生注解
1. @ConditionalOnClass：判断 classpath 下有没有某个 jar 包
2. @ConditionalOnProperty：根据配置文件中的属性来决定。
3. @ConditionalOnMissingBean：判断容器里没有某个 Bean 时才创建
4. @ConditionalOnBean：判断容器里如果有某个Bean存在的话再加载。比如只有当A存在的时候，再加载B

## 什么是Spring Boot Starters
Spring Boot Starter 提供了一组“依赖包集合”。它的主要作用是简化依赖管理。
在以前，我们要开发一个 Web 项目，需要手动引入 Spring MVC、Tomcat、Jackson 等很多 jar 包，还容易出现版本冲突。
现在，我们只需要引入一个 spring-boot-starter-web，它就会利用 Maven 的传递依赖特性，自动把所有相关的、版本兼容的 jar 包都打包拉取进来。
就像‘开箱即用’的工具包一样，让我们开发者只需要关注业务，而不用花时间在 jar 包的兼容性调试上。

## SpringBoot的启动流程是怎么样的？
1. 启动main方法
从main（）方法启动，并通过SpringApplication.run（）引导应用启动。
2. 创建SpringApplication对象：应用会创建 SpringApplication对象，推断应用类型，从 spring.factories 或者是 imports 文件中加载初始化器和监听器
3. 准备环境：读取 application配置文件，加载系统环境变量、命令行参数。
4. 创建容器：创建ApplicationContext，创建一个空的IOC 容器
5. 刷新
- 触发自动配置（加载各种 AutoConfiguration 类）
- 注册Bean并执行依赖注入等初始化操作。
- 启动内嵌的web容器，并注册相关的Servlet和Filter。
6. 发布应用已启动事件: 对应监听started事件逻辑会被触发，表示上下文已经刷新，但 Runner 还没运行。
7. 查找所有实现了 CommandLineRunner 或 ApplicationRunner 接口的 Bean，会遍历并串行执行它们的 run() 方法。
8. 所有Runner执行完成后，发布ready事件、应用启动完成: 触发ApplicationReadyEvent，应用进入运行状态，处理业务请求或任务

## Spring Boot 支持哪些嵌入式 Web 容器？默认是哪个？
1. Spring Boot 主要支持 Tomcat、Jetty、Undertow 三种嵌入式容器。
2. 默认使用的是 Tomcat，因为它的生态最成熟，稳定性最好。
3. Jetty: 架构简单，启动快，内存占用小。对 WebSocket (长连接) 支持得非常好。
4. Undertow: 高并发场景下，为了追求更高的吞吐量，可以考虑使用Undertow。

## Spring Boot 读取配置文件的几种方式
1. @Value读取单个简单的配置项
2. @ConfigurationProperties适合将一组配置批量绑定到一个 Java Bean 上
3. Environment读取，Spring 所有的配置最后都会汇总到 Environment 对象里。
4. 如果需要加载不是 application 开头的，自定义 properties 文件，可以使用 @PropertySource 注解指定加载路径，这种方式不支持yml文件


## 如何使用Spring Boot实现全局异常处理
通过全局异常处理，可以避免在每个方法里都写一遍try-catch。全局异常处理的底层其实就是 Spring AOP，Spring 定义了一个切面，拦截所有 Controller 抛出的异常，然后转交给被 @RestControllerAdvice 标记的类去处理。
在 Spring Boot 中，可以通过 @RestControllerAdvice 和 @ExceptionHandler 注解实现全局异常处理。
1. 针对自定义的业务异常（如 BusinessException），返回特定的业务错误码和提示信息。
2. 针对参数校验异常（MethodArgumentNotValidException），提取校验失败的信息返回给前端。
3. 最后有一个兜底的 Exception 处理，捕获所有未知的运行时异常，统一返回‘500 系统繁忙’。

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    // 处理自定义异常
    @ExceptionHandler(BusinessException.class)
    public ResponseEntity<ErrorResponse> handleBusinessException(BusinessException ex) {
        ErrorResponse error = new ErrorResponse(ex.getCode(), ex.getMessage());
        return ResponseEntity.status(ex.getHttpStatus()).body(error);
    }

    // 处理所有未捕获的异常
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGenericException(Exception ex) {
        ErrorResponse error = new ErrorResponse("ERROR_500", "系统内部错误");
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(error);
    }
}
```

## @ControllerAdvice 和 @RestControllerAdvice 有什么区别？
1. @ControllerAdvice是Spring MVC 提供的传统注解，默认是跳转页面的，如果你想返回 JSON，需要在每个方法上加 @ResponseBody
2. @RestControllerAdvice是Spring Boot 提供的组合注解，等同于 @ControllerAdvice + @ResponseBody。在这个类下的所有异常处理方法，默认都直接返回 JSON 数据。

## Spring Boot Actuator 是什么？有什么用？
它为应用提供了生产级别的监控和管理能力。引入 spring-boot-starter-actuator 依赖后，应用会自动暴露一系列 HTTP 接口。
1. /health，我们主要用它来配合 K8s 或负载均衡器做健康检查，判断应用是否存活。
2. /metrics，它提供了 JVM、线程池、数据库连接池等核心指标，可以把它对接到 Prometheus 和 Grafana，实现了可视化的监控报警。
3. /loggers，查看和修改日志级别。它允许我们在不重启应用的情况下，动态调整线上服务的日志级别。
4. 当然，因为涉及敏感信息，我们在生产环境中通常会给 Actuator 配置独立端口，并做权限控制，防止信息泄露。

  
## Spring 中如何实现定时任务
1. 在 Spring Boot 主类或配置类上添加 @EnableScheduling
2. 使用 @Scheduled注解标记方法，支持 cron、fixedRate 固定频率、fixedDelay 固定延迟 等参数
3. Spring 默认的任务调度器是单线程的。如果任务耗时长，会阻塞其他任务。所以通常会配置一个线程池来并行执行任务。


## SpringBoot和传统的双亲委派有什么不一样吗
1. 为了实现 可执行 Jar 包（Fat Jar），它自定义了一个 LaunchedURLClassLoader。是为了解决 JDK 默认的类加载器无法加载 Jar 包内部嵌套的 Jar 包的问题。
2. 在META-INF/MANIFEST.MF文件中定义了JarLauncher作为启动入口，启动时，JarLauncher 会创建 LaunchedURLClassLoader，这个自定义加载器支持解析特殊的 URL 协议
（jar:file:...!/），从而能够定位并加载 BOOT-INF/lib 下的嵌套依赖和 BOOT-INF/classes 下的业务代码。
3. 利用 AppClassLoader 把自己放进内存跑起来。然后创建 LaunchedURLClassLoader 来处理那些复杂的、嵌套的、AppClassLoader 处理不了的 Jar 包依赖。
遇到 JDK 核心类依然向上委托给 AppClassLoader 及其长辈处理。
4. 也就是说Spring Boot 先尝试加载自身的类和依赖 JAR，找不到才交给父类加载器，从而打破双亲委派。

## 可是tomcat不是违背了双亲委派吗？springboot是运行在tomcat上的
在 Spring Boot 默认的 java -jar（内嵌 Tomcat）模式下： Tomcat 被降级为一个普通的 Java 类库。它不再通过复杂的 WebAppClassLoader 体系去管理应用，
而是直接由 Spring Boot 的 LaunchedURLClassLoader 统一加载。 在这种情况下，应用只有一个，不需要隔离，所以并没有发生传统 Tomcat 那种破坏双亲委派的行为，整体依然遵循 Spring Boot 的加载逻辑。

## 为什么 Tomcat 要破坏双亲委派？
1. 版本隔离：一个 Tomcat 跑两个 App，App1 用 Spring 4，App2 用 Spring 5，不能冲突。
2. 自身安全：Tomcat 自身的类库（catalina.jar）不能被 WebApp 随意覆盖或篡改。
3. JSP 热部署：Tomcat 修改 JSP 不需要重启，是因为每个 JSP 都有一个独立的类加载器，改了就扔掉旧的换新的。

## 为什么不建议直接使用Spring的@Async
1. 是因为@Async默认没有使用线程池，它不复用线程，每次都会新建线程。并发大的时候会产生严重的性能问题。所以@Async要配合自定义的线程池来使用。
2. 需要注意的是@Async是通过AOP实现的，如果是A调用B，然后B上面有@Async注解，那么代理失效，会导致异步不起作用。
3. 如果只在方法上写了 @Async 而没有在配置类或启动类上加 @EnableAsync，那么这个注解会失效，程序会像普通方法一样在当前线程同步执行。

## 为什么SpringBoot不自动开启@EnableAsync
虽然 Spring Boot 提倡“约定优于配置”，但对于这种会**改变代码执行行为（同步变异步）**的功能，Spring 采用的是 “显式开启（Opt-in）” 的原则。

## Spring 中的 Bean 是线程安全的吗？
Bean是否线程安全，首先要看Bean是单例还是多例的，如果是多例的情况下，每次获取都会创建一个新的 bean 实例，不存在资源竞争问题，所以不存在线程安全问题。
一般使用Bean都是单例的，那么对象中如果有共享资源的话，可能会存在资源竞争问题，那线程安全的问题，就需要我们代码自己来保证。

## 说说对 Spring 中事件机制的理解
1. Spring 的事件驱动模型基于观察者模式。它主要由 Event（事件）、Publisher（发布器）、Listener（监听器）组成。
2. 它的核心价值在于业务解耦。比如用户注册后，需要发邮件、发短信、送积分。如果不用事件，Service 代码会非常臃肿。用了事件，核心业务只需要发布一个 Event，其他辅助业务监听这个 Event 即可。
3. 使用的时候要注意是：默认是同步执行的。也就是事件发布、和监听的业务逻辑都是一个线程执行的。如果监听逻辑耗时，需要配合 @Async 实现异步解耦
4. 它仅限于单机 JVM 内部通信，没有持久化，应用重启后，没有处理的事件就丢失了。是用来进行模块级别的结耦的。如果是微服务之间的解耦，还是需要用 MQ。

## 如果用 Spring Event 异步执行，怎么处理事务问题？
一旦加上 @Async，主线程事务提交了，子线程如果报错，主线程是回滚不了的。所以异步事件通常只用于“非核心、允许失败”的逻辑（如发通知），或者必须在子线程里自己处理重试和补偿。

## TransactionalEventListener 的原理是什么
它利用了 Spring 的 TransactionSynchronizationManager，在事务的 afterCommit 阶段注册了一个回调钩子。只有当数据库事务真正 commit 成功后，Spring 才会去触发这个事件。


## ApplicationContext是什么
ApplicationContext 是Spring 上下文，是 Spring 的核心容器接口，继承了BeanFactory的基础功能来管理和配置Bean，它整合了资源加载、国际化支持、事件发布与监听机制，同时支持AOP、事务管理等高级功能。

## Spring Boot 如何做请求参数校验
用的是Hibernate Validator。需要引入starter
1. 对于DTO的校验，在 DTO 类的字段上添加 @NotBlank、@Size 等约束注解。如果有嵌套对象，还需要在字段上加 @Valid。在 Controller 方法参数前加上 @Validated 注解。
2. 对于 GET 请求校验 @RequestParam 或 @PathVariable，可以在参数前加注解。需要注意的是这种情况必须在 Controller 类级别加上 @Validated 注解
3. 针对‘新增’和‘修改’共用 DTO 但规则不同的情况，我们会自定义空的 Java 接口（如 Create, Update）作为分组标识。为了避免在 Controller 里重复写 Default 组，我们会让自定义接口继承 Default 接口，这样在 Controller 里只要指定 @Validated(Update.class)，就能同时覆盖特有规则和基础规则。
5. 为了给前端返回统一的 JSON 格式，我们需要定义全局异常处理器。而且对DTO校验失败和对单参数校验失败的异常是不一样的，要分别处理。

## 如果校验参数和DTO同时存在，在Controller类上加了校验注解，那DTO前面还需要加吗？
需要加。如果你只在类上加，不在参数前加，Spring 会把DTO 当作一个普通对象传进来。不会校验的。
- 类上的 @Validated是基于AOP实现的，主要责拦截方法参数本身的校验，不会去DTO内部检查字段。
- 参数前的 @Validated是告诉 Spring MVC 的参数解析器在把JSON转成对象的时候，要把对象里面的字段也都检查一遍


## @Import 注解
@Import 是 Spring 提供的一种显式注册 Bean 的方式。它主要有三种用法：
1. 直接导入类：直接把某个类注册为 Bean，如果要注册的bean对象来自于第三方，可以用Import注解导入，如果导入的是 @Configuration 类，那个类里面的 Bean 也会被加载。
2. 动态导入类：配合ImportSelector决定导入的类，如果想要根据条件决定导入A还是导入B，可以实现ImportSelector接口，重写 selectImports 方法，返回一个 字符串数组（类全名）。所有的@EnableXXX注解底层几乎都是用的它。
Spring Boot 的 @EnableAutoConfiguration 底层就是 @Import(AutoConfigurationImportSelector.class)。它根据 classpath 下的 jar 包，动态计算出需要导入哪些配置类。
3. 手动注册：实现ImportBeanDefinitionRegistrar接口。前两种方式是 Spring 帮我们 new 对象，而这种方式是 你自己造Bean并注册到容器中，你可以控制 Bean 的属性、作用域等所有细节。像 MyBatis 的 @MapperScan 就是用它来扫描接口并生成代理 Bean 的，普通的导入是做不到的。

## 请详细总结一下 @ComponentScan、@Bean 和 @Import 的区别，以及在实际开发中如何选择？
1. @ComponentScan 主要用于业务层。对于我们自己写的 Controller、Service，因为我们有源码权限，加上注解就能被容器接管。
2. @Bean 当我们引入第三方库（如 Druid、Gson）时，无法修改源码加注解，我们需要在创建对象时进行复杂的初始化，比如进行属性设置，这个时候就使用@Bean。
3. @Import 主要用于框架层。 它不只是能导入单个对象，还可以配合 ImportSelector 接口，实现**‘按需加载’和‘条件装配’**。SpringBoot 的自动装配原理（@EnableAutoConfiguration）底层完全依赖 @Import。

## 为什么Spring中的对象叫bean，而不叫对象
bean也是对象，但是在 Spring 中，Bean 特指那些由 Spring IoC 容器管理的对象。 它们和普通的 new 出来的对象不同，它们经过了完整的 Spring 生命周期
，并且具备了 Spring 赋予的依赖注入、AOP 增强等特性。 所以，叫 Bean 是为了强调它 ‘受管组件’ 的特殊身份。”


## Spring中用到了哪些设计模式
单例模式：Spring 的Bean 默认是单例模式，通过Spring 容器管理Bean的生命周期，保证每个Bean只被创建一次，并在整个应用程序中重用。
工厂模式：Spring使用工厂模式通过BeanFactory和ApplicationContext创建并管理Bean对象。
代理模式：SpringAOP基于动态代理技术，使用代理模式实现切面编程，提供了对AOP编程的支持。
观察者模式：Spring中的事件机制基于观察者模式
模板方法模式：Spring中的JdbcTemplate使用了模板方法模式，将一些固定的流程封装在父类中，子类只需实现一些抽象方法即可。
策略模式：Spring中的HandlerInterceptor和HandlerExecutionChain使用了策略模式，允许开发者自定义处理器拦截器，按照一定顺序执行。
责任链模式：Spring中的过滤器和拦截器使用了责任链模式，多个过滤器和拦截器按照一定顺序执行，每个过滤器和拦截器可以拦并做出相应的处理

## 如何自定义starter
1. 在starter的pom里面引入springboot开发starter有关的依赖
2. 定义属性配置类，配置类上加 @ConfigurationProperties(prefix = "xxx")注解，用来接收 application.yml 中的配置。
3. 编写业务逻辑类
4. 编写自动配置类，我会编写一个带有 @Configuration 的类，在里面定义 @Bean 方法来创建核心业务对象。关键点在于条件注解的使用：
- 用@EnableConfigurationProperties 让配置类注入到IOC容器中。
- 用@ConditionalOnProperty 来做功能开关（用户配了 enabled=true 才生效）。
- 用@ConditionalOnMissingBean 来保证用户自定义的 Bean 优先级更高（如果用户自己定义了，我就不加载默认的，实现可扩展性）。
5. 注册自动配置类，把自动配置类写到spring.factories或者imports文件里。
6. 打包
7. 使用方引入starter依赖，然后在application配置文件中配置属性，这样就可以在代码里使用了

## springboot默认是多少个线程
一个 springboot 默认 tomcat 支持 200 个线程


## application.properties 和 application.yml 有什么区别
1. 语法结构：properties 是扁平的键值对，写法臃肿；而 yml 是树状结构，利用缩进（空格）表示层级，可读性更高。
2. 高级功能：yml 天然支持列表（数组）写法，而且支持使用 --- 分隔符在同一个文件中定义多环境配置，这是 properties 做不到的。
3. 优先级：如果两者同时存在，properties 配置的优先级通常高于 yml（因为加载顺序靠后，会覆盖 yml）。
4. 在现在的项目中，我更推荐使用 yml。因为它结构清晰，且符合 Kubernetes 等云原生技术的配置规范，是目前的主流选择。

## bootstrap.yml 和 application.yml 有什么区别
1. bootstrap.yml 是在程序启动的时候最先加载。比如连接配置中心，
   因为它必须在主应用启动前，先把远程的配置拉取下来，所以必须早于 application 加载。如果在配置中心中没有配置的话，一些应用程序自身的业务逻辑可以在application中配置。比如数据库连接配置，端口号，这些不常变化，可以放在application中
2. 如果 application.yml 中的属性和 bootstrap.yml 冲突，默认情况下，application.yml 中的属性会覆盖 bootstrap.yml 中的属性，如果不想被覆盖，需要标记为不可覆盖。
3. 版本注意事项：在 Spring Cloud 2020 版本以后，默认禁用了 bootstrap，需要额外引入 spring-cloud-starter-bootstrap 依赖才能生效。

## 各种配置的优先级顺序
命令行参数 > 系统属性 > 环境变量 > 远程配置中心 (Nacos/Config) > >本地application.properties > 本地 application.yml > 本地 bootstrap.properties > 本地application.yml


## CommandLineRunner 或 ApplicationRunner 接口的作用和区别
1. 共同点：这两个接口都是 Spring Boot 提供的应用启动后的回调接口，用于在容器启动完成后执行一些初始化逻辑
2. 区别：它们的区别主要在于对启动参数的处理方式
- CommandLineRunner 接收的是原生的 String[] 数组。它就像 main 方法一样，拿到的是原始数据。如果只是想执行一段代码，不关心参数，可以这种方式。
- ApplicationRunner 会把原始的参数解析成一个对象，获取参数更方便。如果应用启动时需要读取命令行参数，可以用这种方式。
- 如果你定义了多个 Runner（无论是 CommandLineRunner 还是 ApplicationRunner），它们的执行顺序是不确定的。如果你需要指定顺序，必须使用 @Order 注解 或实现 Ordered 接口。

## @EnableConfigurationProperties 的作用是什么
1. 它的主要作用是让使用了 @ConfigurationProperties 注解的类生效，并将它们注册为 Spring Bean。如果只是加了@ConfigurationProperties注解，但是没有加@Component注解的话，是不是生效的。
2. 虽然我们可以直接在配置类上加 @Component 来让 Spring 扫描，这样就不需要配置这个注解了，
但是在开发 自定义 Starter 或者整合 第三方库 时，我们无法修改源码添加 @Component，这时必须使用 @EnableConfigurationProperties 在配置类中显式激活并注册这些属性类。

## @PreDestroy、DisposableBean.destroy()、destroy-method区别
1. 执行顺序：@PreDestroy > DisposableBean.destroy() > destroy-method
2. 区别：
- @PreDestroy 是java的标准，不是spring独有的。
- DisposableBean是spring的接口，但是使用上需要实现接口，稍微麻烦点。
- destroy-method：是用来配合@Bean使用的，如果引用了第三方库，在容器关闭的时候想要调用它的销毁方法，又没有让第三方库加@PreDestroy和让它实现Spring的接口，这个时候就可以使用destroy-method的指定了。
3. 推断：@Bean 注解，如果你不指定 destroyMethod，Spring 默认会自动检查该类是否有 public 的 close 或 shutdown 方法，如果有，会自动作为销毁方法调用。如果你想关闭这个默认行为，需要显示设置 @Bean(destroyMethod="")。

## CommandLineRunner 或 ApplicationRunner 接口是会等方法执行完再发布SpringBoot的Ready事件吗
是的，如果你的 Runner 方法中存在耗时操作（例如加载大量缓存、预热连接池）甚至是死循环，Spring Boot 将永远不会发布“Ready”事件。尤其要注意
1. Kubernetes Readiness Probe（就绪探针）： Spring Boot 的 LivenessState（存活状态）通常在容器刷新后就 OK 了，但 ReadinessState（就绪状态）是与 ApplicationReadyEvent 绑定的。如果你的 Runner 执行太久，K8s 会认为服务一直没准备好，从而不会将流量导入该 Pod。
2. 异常处理： 如果任何一个 Runner 在执行过程中抛出了未捕获的异常，SpringApplication.run() 会直接中断。此时 Ready 事件不会发布，应用甚至可能直接退出（取决于你的配置）。
3. 如果你有一些非核心的初始化逻辑（比如拉取一些不影响业务启动的埋点数据），但不希望它阻塞 Ready 事件的发布，可以考虑以下方案
>- 开启新线程：在 Runner 内部手动开启 new Thread() 或使用线程池。
>- 使用 @Async：在 Runner 方法上标注 @Async（前提是主类开启了 @EnableAsync）。
>- 监听事件：直接监听 ApplicationReadyEvent，在这个事件触发后再去执行你的逻辑，这样就不会影响应用本身的“就绪”判定。