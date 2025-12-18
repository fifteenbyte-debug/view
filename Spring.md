## 介绍一下Spring的IOC
IOC（inversion of control）是控制反转的意思。
在传统的程序设计中，创建对象都是自己控制的，一个对象需要依赖其他对象，直接new一个对象出来。
而在IOC 中，控制关系发生了反转。把对象生命周期的控制权转移到了Spring容器中，容器负责创建和管理对象，在需要的时候把它们注入到程序中。

IoC（Inversion of Control:控制反转） 将原本在程序中手动创建对象的控制权，交由 Spring 框架来管理。

为什么叫控制反转？
控制：指的是对象创建（实例化、管理）的权力
反转：控制权交给外部环境（Spring 框架、IoC 容器）

## 依赖注入（DI）是什么
指的是容器在实例化对象的时候把它依赖的类注入给它。有的说法 IOC 和 DI 是一回事，有的说法是 IOC 是思想，DI 是 IOC 的实现。

## 为什么要使用 IOC 呢？
最主要的是两个字解耦，硬编码会造成对象间的过度耦合，使用 IOC 之后，我们可以不用关心对象间的依赖，专心开发应用就行。

## 依赖注入的方式有几种
有三种，分别是构造器、setter方法、属性注入。分别在对应的字段或者方法上加注解就可以了。

## 为什么Spring不建议使用基于字段的依赖注入

## Autowired和Resource的关系
1. 支持方不同
- Autowired是Spring提供的自动注入注解，只有Spring容器会支持。
- Resource是JDK官方提供的自动注入注解（JSR-250）。它等于说是一个标准或者约定，所有的IOC容器都会支持这个注解。
2. byName和byType匹配顺序不同
- Autowired在获取bean的时候，先是byType的方式，再是byName的方式。
- Resource在获取bean的时候，和Autowired恰好相反，先是byName方式，然后再是byType方式。
3. 作用域不同
- Autowired可以作用在构造器，字段，setter方法上
- Resource 只可以使用在字段，setter方法上，不支持构造器注入
4. 可选性不同
- Autowire可以通过 required = false属性设置依赖bean可以不必须存在。如果找不到要注入 Bean 时会注入 null，不报错。
- Resource没有直接的 required属性。用它注入的Bean必须存在。如果找不到匹配的 Bean，会抛出异常。


@Autowired 属于 Spring 内置的注解，默认的注入方式为byType（根据类型进行匹配），也就是说会优先根据接口类型去匹配并注入 Bean （接口的实现类）。 当一个接口存在多个实现类的话，byType这种方式就无法正确注入对象了，因为这个时候 Spring 会同时找到多个满足条件的选择，默认情况下它自己不知道选择哪一个。这种情况下，注入方式会变为 byName（根据名称进行匹配），这个名称通常就是类名（首字母小写）。
通过 @Qualifier 注解可以来显式指定名称而不是依赖变量的名称。

@Resource属于 JDK 提供的注解，默认注入方式为 byName。如果无法通过名称匹配到对应的 Bean 的话，注入方式会变为byType。
@Resource 有两个比较常用的属性：name（名称）、type（类型）。如果仅指定 name 属性则注入方式为byName，如果仅指定type属性则注入方式为byType，如果同时指定name 和type属性（不建议这么做）则注入方式为byType+byName。

## Spring Bean的生命周期是怎么样的
实例化：Spring容器根据配置文件或注解实例化Bean对象。
属性注入：Spring将依赖（通过构造器、setter方法或字段注入）注入到Bean实例中。
初始化前的扩展机制：如果Bean实现了BeanNameAware等aware接口，则执行aware注入。
初始化前（BeanPostProcessor）：在Bean初始化之前，可以通过BeanPostProcessor接口对Bean进行一些额外的处理。
初始化：调用InitializingBean接口的afterPropertiesSet方法或通过init-method属性指定的初始化方法。
初始化后（BeanPostProcessor）：在Bean初始化后，可以通过BeanPostProcessor进行进一步的处理。
使用Bean：Bean已经初始化完成，可以被容器中的其他Bean使用。
销毁：当容器关闭时，Spring调用DisposableBean接口的destroyO方法或通过destroy-method属性指定的销毁方法。


Bean的生命周期从Spring容器启动开始，首先根据配置或注解扫描获取Bean的定义信息，随后通过反射实例化对象并填充属性，完成依赖注入。
如果Bean实现了诸如BeanNameAware等Aware接口，容器会在此阶段回调相关方法使其感知自身信息。接下来，
BeanPostProcessor的postProcessBeforeInitialization方法被调用，执行初始化前的自定义逻辑，例如处理@PostConstruct注解的方法。
随后容器触发初始化回调，包括InitializingBean接口的afterPropertiesSet方法或通过XML、注解定义的初始化方法。
BeanPostProcessor的postProcessAfterInitialization在此之后执行，常见于生成AOP代理对象等增强处理。此时Bean已就绪，可被应用程序使用。
当容器关闭时，销毁流程启动，依次执行@PreDestroy注解的方法、DisposableBean接口的destroy方法或配置的销毁方法，最终完成Bean的资源释放与生命周期终结。





## @PostConstruct、init-method和afterPropertiesSet执行顺序
在Spring框架中，使用@PostConstruct、自定义的init-method方法，和InitializingBean接口和afterPropertiesSet方法都是用于在Bean初始化阶段执行特定方法的方式。他们的执行顺序是：构造函数>@PostConstruct > afterPropertiesSet > init-method




## Spring常用的注解

## 介绍一下Spring的AOP
Spring 的 AOP（Aspect-Oriented Programming，面向切面编程）是 Spring 框架中的一项核心特性，用于将应用中的横切关注点与业务逻辑解耦。横切关注点通常指的是日志记录、安全控制、事务管理、性能监控等，它们往往会散落在多个业务模块中，造成代码冗余和维护困难。AOP 的核心思想是通过“切面”将这些公共逻辑从业务代码中抽离出来，并在程序运行时以动态代理或字节码增强的方式将其织入到目标对象的方法调用中。


## BeanFactory和FactoryBean的关系
1. BeanFactory是Spring IoC容器的一个接口，用来获取Bean以及管理Bean的依赖注入和生命周期。
2. FactoryBean是一个接口，用于定义一个工厂Bean，它可以产生某种类型的对象。当在Spring配置文件中定义一个Bean时，如果这个Bean实现了FactoryBean接口，那么Spring容器不直接返回这个Bean实例，而是返回FactoryBean#getObject()方法所返回的对象。

BeanFactory是Spring框架的核心接口，作为IoC容器的基础，负责管理Bean的生命周期，包括创建、配置和装配对象。

FactoryBean是一个特殊的Bean，可以在运行时根据特定条件或需求，通过getObject()方法动态控制Bean的实例化过程，在容器中通过名称前加&符号区分获取FactoryBean本身与其生产的对象。


## Spring的事务传播机制有哪些
Spring的事务规定了7种事务的传播级别，默认的传播机制是REQUIRED

REQUIRED，如果不存在事务则开启一个事务，如果存在事务则加入之前的事务，总是只有一个事务在执行
REQUIRES_NEW，每次执行新开一个事务，如果当前存在事务，则把当前事务挂起
SUPPORTS，有事务则加入事务，没有事务则普通执行
NOT_SUPPORTED，有事务则暂停该事务，没有则普通执行
MANDATORY，强制有事务，没有事务则报异常
NEVER，有事务则报异常
NESTED，如果之前有事务，则创建嵌套事务，嵌套事务回滚不影响父事务，反之父事务影响嵌套事务


PROPAGATION_REQUIRED（默认）
如果当前存在事务，则加入该事务；否则新建一个事务。
所有嵌套方法共享同一个事务，任一方法抛出异常会导致整个事务回滚。
PROPAGATION_REQUIRES_NEW
无论当前是否存在事务，都新建一个独立事务。
内层事务与外层事务完全隔离，外层事务回滚不影响内层事务。
PROPAGATION_NESTED
如果当前存在事务，则在当前事务内嵌套一个子事务；否则创建新事务。
子事务是父事务的一部分，但可以独立回滚。
子事务回滚不影响父事务（需捕获异常），父事务回滚则子事务也会回滚。
PROPAGATION_MANDATORY
必须在一个已存在的事务中运行，否则抛出异常。
PROPAGATION_SUPPORTS
如果当前存在事务，则加入该事务；否则以非事务方式运行。
PROPAGATION_NOT_SUPPORTED
以非事务方式运行，如果当前存在事务则挂起。
PROPAGATION_NEVER
以非事务方式运行，如果当前存在事务则抛出异常。

## Spring中用到了哪些设计模式 
单例模式：Spring 的Bean 默认是单例模式，通过Spring 容器管理Bean的生命周期，保证每个Bean只被创建一次，并在整个应用程序中重用。
工厂模式：Spring使用工厂模式通过BeanFactory和ApplicationContext创建并管理Bean对象。
代理模式：SpringAOP基于动态代理技术，使用代理模式实现切面编程，提供了对AOP编程的支持。
观察者模式：Spring中的事件机制基于观察者模式，通过ApplicationEventPublisher发布事件，由ApplicationListener监听事件，实现了对象间的松耦合。
模板方法模式：Spring中的JdbcTemplate使用了模板方法模式，将一些固定的流程封装在父类中，子类只需实现一些抽象方法即可。
策略模式：Spring中的Handlerlnterceptor和HandlerExecutionChain使用了策略模式，允许开发者自定义处理器拦截器，按照一定顺序执行。
责任链模式：Spring中的过滤器和拦截器使用了责任链模式，多个过滤器和拦截器按照一定顺序执行，每个过滤器和拦截器可以拦并做出相应的处理

## 什么是Spring的循环依赖问题
在Spring框架中，循环依赖是指两个或多个bean之间相互依赖，形成了一个循环引用的情况。如果不加以处理，这种情况会导致应用程序启动失败。

在Spring中，解决循环依赖的方式就是引入了三级缓存。
在SpringBoot 2.6以前，是默认支持循环依赖的，但是在 SpringBoot 2.6 开始，默认已经不开启对循环依赖的支持了

## 什么是Spring的三级缓存
在Spring的BeanFactory体系中，BeanFactory是Spring IoC容器的基础接口，其DefaultSingletonBeanRegistry类实现了BeanFactory接口，并且维护了三级缓存：
1. singletonObjects是一级缓存，存储的是完整创建好的单例bean对象。 在创建一个单例bean时，会先从singletonObjects中尝试获取该bean的实例，如果能够获取到，则直接返回该实例，否则继续创建该bean。
2. earlySingletonObjects是二级缓存，存储的是尚未完全创建好的单例bean对象。 在创建单例bean时，如果发现该bean存在循环依赖，则会先创建该bean的"半成品"对象，并将"半成品"对象存储到earlySingletonObjects中。当循环依赖的bean创建完成后，Spring会将完整的bean实例对象存储到singletonObjects中，并将earlySingletonObjects中存储的代理对象替换为完整的bean实例对象。这样可以保证单例bean的创建过程不会出现循环依赖问题。
3. singletonFactories是三级缓存，存储的是单例bean的创建工厂。 当一个单例bean被创建时，Spring会先将该bean的创建工厂存储到singletonFactories中，然后再执行创建工厂的getObject()方法，生成该bean的实例对象。在该bean被其他bean引用时，Spring会从singletonFactories中获取该bean的创建工厂，创建出该bean的实例对象，并将该bean的实例对象存储到singletonObjects中。

## @Lazy能解决循环依赖问题吗
在一定程度上是能解决的
Spring 创建 A 时，发现它依赖 B，但 B 被标记为 @Lazy。
不立即初始化 B，而是注入一个 B 的代理对象（由 Spring 动态生成）。
当 A 的方法首次调用 b.xxx() 时，代理对象才会触发 B 的实际初始化。
此时 B 初始化时再去注入 A，由于 A 已经存在，循环依赖被解开。

## Spring事务失效可能是哪些原因
1. @Transactional 应用在非 public 修饰的方法上
> private方法，只会在当前对象中的其他方法中调用，也就是会进行对象的自调用，这种情况是用this调用的，并不会走到代理对象，而@Transactional是基于动态代理实现的，所以代理会失效。
2. 同一个类中方法调用，导致@Transactional失效
3. final、static方法
>- 由于AOP是通过创建代理对象来实现的，而无法对final方法进行子类化和覆盖，所以无法拦截这些方法。
>- 还有就是调用static方法，因为这类方法是属于这个类的，并不是对象的，所以无法被AOP。
4. 异常被catch捕获导致@Transactional失效
> 因为异常被捕获，所以就没办法基于异常进行rollback了，所以事务会失效。
5. 事务中用了多线程
> 如果是我们常用的@Transactional这种声明式事务的话，在多线程情况下是无法生效的。主要是因为@Transactional 的事务管理使用的是 ThreadLocal 机制来存储事务上下文，而 ThreadLocal 变量是线程隔离的，即每个线程都有自己的事务上下文副本。因此，在多线程环境下，Spring 的声明式事务会“失效”，即新线程中的操作不会被包含在原有的事务中。

## SpringMVC是如何将不同的Request路由到不同Controller中的
客户端请求：用户通过浏览器发送HTTP请求，所有请求都被DispatcherServlet接收。
请求映射：DispatcherServlet根据配置的处理器映射器（HandlerMapping）查找与请求URL对应的控制器(Controller)。
调用控制器方法：找到控制器后，DispatcherServlet将请求转发给对应的控制器方法进行处理。控制器方法处理业务逻辑后，通常返回一个ModelAndView对象，包含数据模型和视图名称。
视图解析：DispatcherServlet根据控制器返回的视图名称，使用视图解析器（ViewResolver）将逻辑视图名称解析为实 际的视图（如JSP、Thymeleaf等）。
视图渲染返回：视图渲染引擎根据数据模型渲染视图，并将生成的HTML响应返回给客户端
SpringMVC还支持返回JSON数据响应，用于构建RESTfulWeb服务，因此上述视图解析部分，如果是JSON响应，则SpringMVC会将对象序列化为JSON，后续返回给客户端。

## Springboot是如何实现自动配置的
SpringBoot的自动配置是通过@EnableAutoConfiguration注解实现，这个注解包含
@Import（{AutoConfigurationImportSelector.class}）注解，导入的这个类会去扫描classpath下所有的META-
INF/spring.factories中的文件，根据文件中指定的配置类加载相应的Bean的自动配置。

这些 Bean 通常会使用@ConditionalonClass、@ConditionalonMissingBean、@ConditionalonProperty 等条件注解。来控制
自动配置的加载条件，例如仅在类路径中存在某个类时，才加载某些配置。

## SpringBoot的启动流程是怎么样的？
1. 启动main方法
应用从main（）方法启动，并通过SpringApplication.run（）引导应用启动。
2. 创建SpringApplication
应用会创建 SpringApplication对象，推断应用类型、设置初始化器、设置启动监听器、确定主应用类。
3. 准备环境（ConfigurableEnvironment)
SpringBoot在启动过程中准备应用环境，加载配置文件、系统环境变量以及命令行参数。
4. 创建并刷新ApplicationContext
创建应用上下文，加载配置类和自动配置类，注册Bean并执行依赖注入等初始化操作。
5. 在刷新上下文时启动嵌入式Web服务器
对于Web应用，SpringBoot会自动启动嵌入式Web容器（如Tomcat），并注册相关的Servlet和Filter。
6. 发布应用已启动事件
对应监听stated事件逻辑会被触发。
7. 执行CommandLineRunner和ApplicationRunner
在应用启动完成后，执行实现了CommandLineRuner 和 ApplicationRunner 接口的初始化逻辑。
8. 发布ready事件、应用启动完成
触发ApplicationReadyEvent，应用进入运行状态，处理业务请求或任务


## Spring的AOP在什么场景下会失效
私有方法调用
静态方法调用
final方法调用
类内部自调用

## SpringBoot和Spring的区别是什么
Spring是一个非常强大的企业级Java开发框架，提供了一系列模块来支持不同的应用需求，如依赖注入、面向切面编程、事务管理、Web应用程序开发等。而SpringBoot的出现，主要是起到了简化Spring应用程序的开发和部署，特别是用于构建微服务和快速开发的应用程序。
相比于Spring，SpringBoot主要在这几个方面来提升了我们使用Spring的效率，降低开发成本：
- 自动配置：Spring Boot通过Auto-Configuration来减少开发人员的配置工作。我们可以通过依赖一个starter就把一坨东西全部都依赖进来，使开发人员可以更专注于业务逻辑而不是配置。
- 内嵌Web服务器：Spring Boot内置了常见的Web服务器（如Tomcat、Jetty），这意味着您可以轻松创建可运行的独立应用程序，而无需外部Web服务器。
- 约定大于配置：SpringBoot中有很多约定大于配置的思想的体现，通过一种约定的方式，来降低开发人员的配置工作。如他默认读取spring.factories来加载Starter、读取application.properties或application.yml文件来进行属性配置等。

## 为什么不建议直接使用Spring的@Async
@Async中关于线程池的使用部分在AsyncExecutionInterceptor中，在这个类中有一个getDefaultExecutor方法， 当我们没有做过自定义线程池的时候，就会用SimpleAsyncTaskExecutor这个线程池。
SimpleAsyncTaskExecutor 并不是真的线程池，它是不会重用线程的，每次调用都会创建一个新的线程，也没有最大线程数设置。并发大的时候会产生严重的性能问题。
所以，我们应该自定义线程池来配合@Async使用，而不是直接就用默认的。
```java
@Configuration
@EnableAsync
public class AsyncExecutorConfig {
    @Bean("registerSuccessExecutor")
    public Executor caseStartFinishExecutor() {

        ThreadFactory namedThreadFactory = new ThreadFactoryBuilder()
                .setNameFormat("registerSuccessExecutor-%d").build();

        ExecutorService executorService = new ThreadPoolExecutor(100, 200,
                0L, TimeUnit.MILLISECONDS,
                new LinkedBlockingQueue<Runnable>(1024), namedThreadFactory, new ThreadPoolExecutor.AbortPolicy());

        return executorService;
    }

}
```
```java
@Configuration
@EnableAsync
public class AsyncExecutorConfig {
    @Bean("registerSuccessExecutor")
    public Executor caseStartFinishExecutor() {

        ThreadFactory namedThreadFactory = new ThreadFactoryBuilder()
                .setNameFormat("registerSuccessExecutor-%d").build();

        ExecutorService executorService = new ThreadPoolExecutor(100, 200,
                0L, TimeUnit.MILLISECONDS,
                new LinkedBlockingQueue<Runnable>(1024), namedThreadFactory, new ThreadPoolExecutor.AbortPolicy());

        return executorService;
    }

}
```
在@Async中指定registerSuccessExecutor即可。这样在后续执行时，就会用到我们自定义的线程池了。

## Spring 中的 Bean 是线程安全的吗？
Prototype的Bean是线程安全的，无状态的Singleton的Bean是线程安全的。有状态的Singleton的Bean是非线程安全的。
Spring的Bean是否线程安全，这个要取决于他的作用域。Spring的Bean有多种作用域，其中用的比较多的就是Singleton和Prototype。
默认情况下，Spring Bean 是单例的（Singleton）。这意味着在整个 Spring 容器中只存在一个 Bean 实例。
如果将 Bean 的作用域设置为原型的（Prototype） ，那么每次从容器中获取 Bean 时都会创建一个新的实例。对于Prototype这种作用域的Bean，他的Bean 实例不会被多个线程共享，所以不存在线程安全的问题。
但是对于Singleton的Bean，就可能存在线程安全问题了，但是也不绝对，要看这个Bean中是否有共享变量。
```java
@Service
public class CounterService {
    private int count = 0;

    public int increment() {
        return ++count;
    }
}
```
默认情况下，Spring Bean 是单例的，count字段是一个共享变量，那么如果多个线程同时调用 increment 方法，可能导致计数器的值不正确。那么这段代码就不是线程安全的。
我们通常把上面这种Bean叫做有状态的Bean，有状态的Bean就是非线程安全的，我们需要自己来考虑他的线程安全性问题。
那如果一个Singleton的Bean中是无状态的，即没有成员变量，或者成员变量只读不写，那么他就是个线程安全的。

Spring 框架中的 Bean 是否线程安全，取决于其作用域和状态。
几乎所有场景的 Bean 作用域都是使用默认的singleton ，重点关注 singleton 作用域即可。prototype 作用域下，每次获取都会创建一个新的 bean 实例，不存在资源竞争问题，所以不存在线程安全问题。
singleton 作用域下，IoC 容器中只有唯一的 bean 实例，可能会存在资源竞争问题（取决于 Bean 是否有状态）。如果这个 bean 是有状态的话，那就存在线程安全问题（有状态 Bean 是指包含可变的成员变量的对象）。


## Spring中如何实现多环境配置
我们平常在开发的时候，会有多套环境，开发环境、测试环境、预发布环境以及生产环境，不同的环境中应用的配置可能不太一样。那么在如何利用Spring来管理这些配置呢？
1. 定义 Profiles：在配置类或配置文件中定义不同的 Profiles，例如使用 @Profile(“dev”) 在 Java 配置类上。
2. 激活 Profile：可以通过多种方式激活 Profile，如设置环境变量、JVM 参数、Web 应用的上下文参数或在 application.properties 文件中使用 spring.profiles.active 属性。

## Spring在业务中常见的使用方式
1. Spring IoC 可以通过 @Autowired 或 @Resource 自动注入所有策略实现类，然后通过 Map<String, Strategy> 选择使用。
```java
public interface PaymentStrategy {
    void pay();
}

@Component("alipay")
public class AliPayStrategy implements PaymentStrategy {
    @Override
    public void pay() {
        System.out.println("支付宝支付");
    }
}

@Component("wechat")
public class WechatPayStrategy implements PaymentStrategy {
    @Override
    public void pay() {
        System.out.println("微信支付");
    }
}

@Service
public class PaymentService {
    @Autowired
    private Map<String, PaymentStrategy> paymentStrategies;

    public void pay(String type) {
        paymentStrategies.get(type).pay();
    }
}
```
通过 IoC 容器自动管理和注入策略类，避免了 if-else 逻辑，提升可扩展性。
2. 通过AOP实现拦截
- 参数校验
```java
@Target({ ElementType.METHOD, ElementType.FIELD})
@Retention(RetentionPolicy.RUNTIME)
public @interface ParamsCheck {
    boolean ignore() default false;
}

@Aspect
@Component
public class ValidateAspect {

    @Around("@annotation(com.hollis.annotation.ParamCheck)")
    public void ParamCheckAround(JoinPoint joinPoint) throws Throwable {
        // 判断是否需要校验
        MethodSignature signature = (MethodSignature) joinPoint.getSignature();
        Method method = signature.getMethod();
        ParamsCheck paramsCheckAnnotation = method.getAnnotation(ParamsCheck.class);
        if (paramsCheckAnnotation != null && paramsCheckAnnotation.ignore()) {
            return joinPoint.proceed();
        }
        Object[] objects = joinPoint.getArgs();
        for (Object arg : objects) {
            if (arg == null) {
                break;
            }
           // 校验参数，失败抛出异常
        }
    }
}
```
- 日志打印
```java
@Aspect
@Component
public class LogAspect {
    @Around("@annotation(org.springframework.web.bind.annotation.GetMapping)")
    public Object logExecution(ProceedingJoinPoint joinPoint) throws Throwable {
        long start = System.currentTimeMillis();
        Object result = joinPoint.proceed();
        long end = System.currentTimeMillis();
        System.out.println("方法 " + joinPoint.getSignature() + " 执行耗时: " + (end - start) + "ms");
        return result;
    }
}
```
- 通过Event异步解耦
```java
// 定义事件
public class OrderCreatedEvent extends ApplicationEvent {
    public OrderCreatedEvent(Object source) {
        super(source);
    }
}

// 发布事件
@Service
public class OrderService {
    @Autowired
    private ApplicationEventPublisher publisher;

    public void createOrder() {
        System.out.println("订单创建成功");
        publisher.publishEvent(new OrderCreatedEvent(this));
    }
}

// 监听事件
@Component
public class NotificationListener {
    @EventListener
    @Async
    public void onOrderCreated(OrderCreatedEvent event) {
        System.out.println("发送通知：订单已创建");
    }
}

```
- 通过Spring管理事务
```java
@Component
public class TransactBean {

    @Autowired
    private TransactionTemplate transactionTemplate;

    public void test() {
        transactionTemplate.execute((status) -> {
            // doTransaction
            return null;
        });
    }
}
```

## 在Spring中如何使用Spring Event做事件驱动
1. 事件（Event）：事件是一个普通的Java对象，用于封装关于事件发生的信息。通常，事件类会包含一些数据字段，以便监听器能够获取事件的相关信息。
2. 事件发布者（Event Publisher）：事件发布者是负责触发事件并通知所有注册的监听器的组件。
3. 事件监听器（Event Listener）：事件监听器是负责响应特定类型事件的组件。它们实现了一个接口或者使用注解来标识自己是一个事件监听器，并定义了在事件发生时需要执行的逻辑。
假设我们在用户注册成功之后，需要发送一条欢迎短信，那么就可以通过事件来实现。
- 首先定义一个Event，需要继承ApplicationEvent类。
```java
public class RegisterSuccessEvent extends ApplicationEvent {

    public RegisterSuccessEvent(RegisterInfo registerInfo) {
        super(registerInfo);
    }
}
```
- 然后再定义一个事件的监听者：
```java
/**
 * 案件中心内部事件监听器
 *
 * @author Hollis
 */
@Component
public class RegisterEventListener {

    @EventListener(RegisterSuccessEvent.class)
    //@Async
    public void onApplicationEvent(RegisterSuccessEvent event) {
        RegisterInfo registerInfo = (RegisterInfo) event.getSource();

        //执行发送欢迎短信的逻辑
    }
}
```
以上这个监听器，在监听到一个RegisterSuccessEvent事件被发出来之后，会调用onApplicationEvent方法，我们就可以在这个方法中实现我们的发送欢迎短信的业务逻辑。
有了监听者，那么发送者也需要定义：
```java
@Service
public class RegisterService{

  @Autowired
  protected ApplicationContext applicationContext;

	public RegisterResponse register(RegisterInfo registerInfo){

		//用户注册核心代码

  	//发送一个注册完成的事件
    applicationContext.publishEvent(new RegisterSuccessEvent(registerInfo));

  }

}

```
默认情况下，Spring Event的调用时同步调用的。如果想要实现异步调用，也是支持的，最简单的方式就是借助@Async 注解，但是，一般来说不建议大家直接用@Async，最好是自定义线程池来实现异步



### 说说对 Spring 中事件机制的理解
Spring 的事件机制是一种基于观察者模式设计的解耦通信方式，允许组件在特定动作发生时通过事件传递信息，而不必直接依赖彼此。开发者可以自定义继承 ApplicationEvent 的事件类，由事件发布者通过 ApplicationEventPublisher 触发事件，而监听者通过实现 ApplicationListener 接口或使用 @EventListener 注解来捕获并处理事件。这种机制默认以同步方式运行，但结合 @Async 或自定义线程池可支持异步处理，提升系统响应能力。例如，用户注册成功后发布事件，由监听器异步发送邮件或初始化数据，避免主流程阻塞。

## 如何根据配置动态生成Spring的Bean
1. 基于条件的 Bean 注册
Spring提供了@Conditional（或者@CondationOnProperties）注解，允许你在满足特定条件时才创建Bean。你可以定义自己的条件，这些条件实现了Condition接口。
```java
public class MyCondition implements Condition {
    @Override
    public boolean matches(ConditionContext context, AnnotatedTypeMetadata metadata) {
        return context.getEnvironment().getProperty("my.condition.enabled", Boolean.class, false);
    }
}

@Configuration
public class MyConfiguration {
    @Bean
    @Conditional(MyCondition.class)
    public MyBean myBean() {
        return new MyBean();
    }
}
```
my.condition.enabled可以通过配置文件或者配置中心进行配置，然后当my.condition.enabled属性为true时，MyBean才会被创建。
2. 使用@ConfigurationProperties
@ConfigurationProperties注解可以将配置文件中的属性绑定到Bean的属性上，然后就可以基于他做动态配置了。
```java
@ConfigurationProperties(prefix = "app.datasource")
public class DataSourceProperties {
    private String url;
    private String username;
    private String password;
    // 省略getters和setters
}

@Configuration
@EnableConfigurationProperties(DataSourceProperties.class)
public class DataSourceConfig {
    @Autowired
    private DataSourceProperties properties;

    @Bean
    public DataSource dataSource() {
        BasicDataSource dataSource = new BasicDataSource();
        dataSource.setUrl(properties.getUrl());
        dataSource.setUsername(properties.getUsername());
        dataSource.setPassword(properties.getPassword());
        return dataSource;
    }
}
```
3. 编程式Bean注册
我们还可以通过实现BeanDefinitionRegistryPostProcessor接口来编程式地注册Bean。
```java
public class DynamicBeanRegistrar implements BeanDefinitionRegistryPostProcessor {
    @Override
    public void postProcessBeanDefinitionRegistry(BeanDefinitionRegistry registry) throws BeansException {
        if (满足某个条件) {
            GenericBeanDefinition beanDefinition = new GenericBeanDefinition();
            beanDefinition.setBeanClass(MyDynamicBean.class);
            registry.registerBeanDefinition("myDynamicBean", beanDefinition);
        }
    }

    @Override
    public void postProcessBeanFactory(ConfigurableListableBeanFactory beanFactory) throws BeansException {
        // 通常不需要在这个方法中实现任何逻辑
    }
}
```
4. 使用@Profile
@Profile注解允许根据活动的Spring Profiles来创建Bean。一般是用于区分开发、测试和生产环境的。
```java
@Configuration
public class ProfileConfig {
    @Bean
    @Profile("dev")
    public DataSource devDataSource() {
        return new EmbeddedDatabaseBuilder().setType(EmbeddedDatabaseType.H2).build();
    }

    @Bean
    @Profile("prod")
    public DataSource prodDataSource() {
        // 返回生产环境的DataSource实例
    }
}
```

## SpringBoot和传统的双亲委派有什么不一样吗
1. Spring Boot 打破了传统的双亲委派模型，采用 自定义的 LaunchedURLClassLoader 进行类加载，主要为了支持 “Fat JAR”（可执行 JAR） 的运行。
2. 在 Spring Boot 中，使用 Maven 或 Gradle 构建项目时，lib/ 目录中的第三方依赖是以 JAR 形式打包进主 JAR 内部，默认会生成一个包含所有依赖项的 fat jar。
3. 传统的 Application ClassLoader 只能从 外部 classpath 加载类，无法直接加载 JAR 包内嵌的其他 JAR（fat jar）。 因此 Spring Boot 需要自定义类加载器。
为了支持 Fat JAR 运行模式，Spring Boot 使用 LaunchedURLClassLoader 替代 AppClassLoader，打破双亲委派机制，核心做法是：
- 先加载 BOOT-INF/classes 目录下的应用类（优先于 JDK 类）。
- 再加载 BOOT-INF/lib/ 目录下的依赖 JAR（传统 AppClassLoader 无法加载嵌套 JAR）。
- 最后才交给父类加载器（即 JDK 提供的 AppClassLoader）。
4. 也就是说Spring Boot 先尝试加载自身的类和依赖 JAR，找不到才交给父类加载器，从而打破双亲委派。

## Spring, Spring MVC, SpringBoot是什么关系
Spring 包含了多个功能模块，Spring MVC是其中一个模块，专门处理Web请求。Spring Boot 只是简化了配置，如果需要构建 MVC 架构的 Web 程序，还是需要使用 Spring MVC 作为 MVC 框架，只是说 Spring Boot 简化了 Spring MVC 的很多配置，真正做到开箱即用。

## @Component 和 @Bean 的区别
1. @Component 注解作用于类，而@Bean注解作用于方法。
2. 当我们引用第三方库中的类需要装配到 Spring容器时，则只能通过 @Bean来实现。

## 为什么Spring 官方推荐构造函数注入
依赖完整性：确保所有必需依赖在对象创建时就被注入，避免了空指针异常的风险。
不可变性：有助于创建不可变对象，提高了线程安全性。
初始化保证：组件在使用前已完全初始化，减少了潜在的错误。
测试便利性：在单元测试中，可以直接通过构造函数传入模拟的依赖项，而不必依赖 Spring 容器进行注入。

## Bean 的作用域有哪些
singleton : IoC 容器中只有唯一的 bean 实例。Spring 中的 bean 默认都是单例的，是对单例设计模式的应用。
prototype : 每次获取都会创建一个新的 bean 实例。也就是说，连续 getBean() 两次，得到的是不同的 Bean 实例。
request : 每一次 HTTP 请求都会产生一个新的 bean，该 bean 仅在当前 HTTP request 内有效。
session : 每一个 HTTP Session 会产生一个新的 bean，该 bean 仅在当前 HTTP session 内有效。


## Spring中拦截器和过滤器的区别
1. 过滤器（Filter）是Servlet规范的一部分，其作用范围覆盖整个Web应用，能够处理所有进入Servlet容器的请求，例如修改请求参数、设置字符编码或实现全局安全控制。它的执行时机在请求到达DispatcherServlet之前，因此可以作用于静态资源等非Spring管理的请求。
2. 拦截器（Interceptor）是Spring MVC框架提供的组件，其实现依赖于HandlerInterceptor接口，通过Spring的配置类注册到拦截器链中。它的核心作用范围集中在Spring管理的控制器（Controller）层，
3. 能够在请求进入具体Controller方法前（preHandle）、方法执行后视图渲染前（postHandle）以及整个请求完成后（afterCompletion）这三个关键节点插入逻辑。所以拦截器更适合处理与业务紧密相关的操作，例
4. 如基于会话的权限校验、日志记录或接口性能监控。从执行顺序上看，整体上过滤器的处理会先于拦截器完成。过滤器更偏向底层请求的通用处理，而拦截器则聚焦于Spring MVC流程中的业务逻辑增强。

## Spring Boot的配置优先级
1. 命令行参数（–key=value）
2. java系统属性（-Dkey=value）
3. application.properties
4. application.yml

## @PathVariable 和 @RequestParam 的区别
1. @PathVariable用于获取路径参数 /users/{id} → /users/123
2. @RequestParam用于获取查询参数。/users?id=123

## 介绍一下@SpringBootApplication注解
@SpringBootApplication是SpringBoot项目的核心注解，通常用于标记应用程序的主类（即包含main方法的类）。它的主要作用是一站式地启用SpringBoot的关键特性，简化项目的初始配置。
1. @SpringBootConfiguration
继承自 @Configuration，标记当前类为配置类，允许通过 @Bean 注解定义和注册 Bean。
2. @EnableAutoConfiguration
启用 Spring Boot 的自动配置机制。根据项目依赖中META-INF/下后缀为.imports 文件加载预定义的配置类，结合条件注解（如 @ConditionalOnClass）自动配置 Spring 应用所需的 Bean。
3. @ComponentScan
默认扫描当前类所在包及其子包下的组件，并将它们注册为 Spring Bean。

## 如何使用Spring Boot实现全局异常处理
在 Spring Boot 中，可以通过 @ControllerAdvice 和 @ExceptionHandler 注解实现全局异常处理。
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

## Spring 中如何实现定时任务
1. 在 Spring Boot 主类或配置类上添加 @EnableScheduling
2. 使用 @Scheduled注解标记方法，支持 cron、fixedRate、fixedDelay 等参数

## 什么是Spring Boot Starters
Spring Boot Starters 是一组便捷的依赖描述符，它们预先打包了常用的库和配置。当我们开发 Spring 应
用时，只需添加一个 Starter 依赖项，即可自动引入所有必要的库和配置，而无需手动逐一添加和配置相关
依赖。

这种机制显著简化了开发过程，特别是在处理复杂项目时尤为高效。通过添加一个简单的Starter 依赖，开
发者可以快速集成所需的功能，避免了手动管理多个依赖的繁琐和潜在错误。这不仅节省了时间，还减少
了配置错误的风险，从而提升了开发效率。

## 如何在 Spring Boot 中读取配置信息？
1. 使用 @Value 注解
```java
    // 直接注入配置项，支持默认值（如未配置则使用默认值）
    @Value("${book.author:defaultAuthor}")
    private String author;
```
2. 使用 @ConfigurationProperties 注解
```yaml
# 配置文件 application.yml
book:
  name: 三国演义
  author: 罗贯中
  price: 30
  chapters:
    - 第一章
    - 第二章
```
```java
@Component
@ConfigurationProperties(prefix = "book")
public class BookProperties {
    private String name;
    private String author;
    private int price;
    private List<String> chapters;
}
```
3. 使用 Environment 接口
```java
 @Autowired
    private Environment env;
    
    public String getAppInfo() {
        String appName = env.getProperty("app.name");
        String maxRetry = env.getProperty("app.max-retry", "defaultRetry");
    }
```

## ApplicationContext是什么
ApplicationContext是Spring框架的核心容器接口，它作为高级容器不仅继承了BeanFactory的基础功能来管理和配置Bean，还扩展了众多企业级特性。它整合了资源加载、国际化支持、事件发布与监听机制，同时支持AOP、事务管理等高级功能。

## Spring Boot 如何做请求参数校验
1. 验证请求体
- 在DTO类上使用校验注解
```java
public class UserDTO {
    @Size(min = 2, max = 20, message = "用户名长度必须在2-20之间")
    private String username;
}
```
- 在 Controller 中使用 @Valid 注解触发校验（@Validated也行）
```java
@PostMapping("/users")
public ResponseEntity<?> createUser(@RequestBody @Valid UserDTO userDTO) {
    // 业务逻辑
    return ResponseEntity.ok("用户创建成功");
}
```
2. 验证请求参数
直接在方法参数上使用校验注解：需要在 Controller 类上添加 @Validated 注解，只能在类上添加这个才有用
```java
@GetMapping("/users/{id}")
public ResponseEntity<?> getUserById(@PathVariable @Min(1) Long id) {
    // 业务逻辑
    return ResponseEntity.ok(...);
}
```
```java
@RestController
@Validated
public class UserController {
    // ...
}
```
3. 分组校验
```java
public class UserDTO {
    @NotBlank(message = "用户名不能为空", groups = {CreateGroup.class, UpdateGroup.class})
    private String username;

    @Email(message = "邮箱格式不正确", groups = CreateGroup.class) // 仅创建时需要校验邮箱
    private String email;

    @NotNull(message = "ID不能为空", groups = UpdateGroup.class)  // 仅更新时需要校验ID
    private Long id;

    // Getter 和 Setter
}
```
```java
@PostMapping("/users")
public ResponseEntity<?> createUser(@RequestBody @Validated(CreateGroup.class) UserDTO userDTO) {
    return ResponseEntity.ok("创建用户校验通过");
}
```

## @Primary 和 @Qualifier注解的作用是什么？
1. @Primary标记某个Bean为“默认首选”的候选对象。当存在多个相同类型的Bean时，Spring会优先选择带有@Primary注解的Bean进行注入。
2. @Qualifier通过显式指定 Bean 的名称或标识符来解决多个同类型 Bean 的冲突。

## @RequestBody和@ResponseBody注解的作用是什么?
1. @RequestBody注解用于将HTTP请求体中的内容绑定到方法的参数上，它主要作用在方法的参数上。
2. @ResponseBody注解用于将方法的返回值直接写入HTTP响应体中，它可以标注在方法或类上。
在Spring 4.0之后，可以使用@RestController注解替代@Controller+@ResponseBody的组合

## @Configuration注解
@Configuration 注解用于标识一个类为配置类。
@Configuration 注解告诉Spring容器，这个类包含一个或多个用 @Bean 注解标记的方法，这些方法将返回由Spring管理的Bean实例。
```java
@Configuration
public class AppConfig {

    @Bean
    public MyService myService() {
        return new MyServiceImpl();
    }

    @Bean
    public MyRepository myRepository() {
        return new MyRepositoryImpl();
    }
}
```

## @AutoConfiguration注解
@AutoConfiguration 注解用于标识一个类为自动配置类。
这个注解一般是在被引入的jar包中用的，比如我们想引一个starter组件，想在引入的时候spring就能自动注入相关的bean对象
在被引入的jar包中，就需要@AutoConfiguration 注解，并在resources下的META-INF/spring下的org.springframework.boot.autoconfigure.AutoConfiguration.imports（spring boot 2.7版本引入，以前是META-INF/spring.factories）文件中写入要自动配置的类的全类名

实际上，对于手动配置来说，不加@Configuration不会影响@Bean的操作
对于自动配置来说，不加@AutoConfiguration和@Bean，只要在imports文件中写了全类名，也不影响bean的注入

## @Import 注解
1.  一般用于导入哪些类
- 配置类（通常是用@Configuration注解标记的类）
- 组件类（用@Component、@Service、@Repository等注解标记的类）
- 导入自定义的ImportSelector或ImportBeanDefinitionRegistrar实现
2. 使用场景
- 如果要注册的bean对象来自于第三方（不是自定义的），是无法用 @Component 及衍生注解声明bean的，可以用@Import 注解导入配置类
- 在大型项目中，通常会将配置分散到多个模块中。@Import注解可以帮助你将这些模块化的配置类集中到一个主配置类中。意思就是模块A中需要的配置类可能是由模块B实现的，这个时候模块A的启动类是扫描不到B的配置类的，可以用@Import注解导入进A模块
3. 基本使用
```java
@Configuration
public class DatabaseConfig {
    @Bean
    public DataSource dataSource() {
        // 配置数据源
        return new DataSource();
    }
}

@Configuration
@Import(DatabaseConfig.class)
public class AppConfig {
    // 其他配置
}
```
```java
@Configuration
@Import({DatabaseConfig.class, SecurityConfig.class, UserService.class})
public class AppConfig {
    // 其他配置
}
```
ImportSelector 接口
```java
import org.springframework.context.annotation.ImportSelector;
import org.springframework.core.type.AnnotationMetadata;

public class MyImportSelector implements ImportSelector {

    @Override
    public String[] selectImports(AnnotationMetadata importingClassMetadata) {
        // 根据条件动态选择要导入的配置类
        if (someCondition) {
            return new String[]{"com.example.ConfigA"};
        } else {
            return new String[]{"com.example.ConfigB"};
        }
    }


}
```
```java
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Import;

@Configuration
@Import(MyImportSelector.class)
public class AppConfig {
}
```
Spring 在解析和加载 @Configuration 类时，会检测到 @Import 注解，并调用与之关联的 ImportSelector 实现类。在这个过程中，Spring 会将当前 @Configuration 类的元数据封装成 AnnotationMetadata 对象，并传递给 ImportSelector 的 selectImports 方法。

## 自动配置原理
在主启动类上添加了@SpringBootApplication注解,这个注解组合了@EnableAutoConfiguration注解，@EnableAutoConfiguration注解又组合了@Import注解,导入了AutoConfigurationImportSelector类，实现selectImports方法,这个方法经过层层调用,最终会读取META-INF目录下的后缀名为imports的文件,boot2.7以前的版本,读取的是spring.factories文件,读取到全类名了之后,会解析注册条件,也就是@Conditional及其衍生注解,把满足注册条件的Bean对象自动注入到IOC容器中。

## 如何自定义starter
使用@AutoConfiguration和@Bean定义要自动配置的类和bean
在META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports中写上自动配置类的全类名
打包发布，在其他项目中引入即可

## SpringBoot中为何不推荐@Autowired注入

## Spring MVC的核心流程
