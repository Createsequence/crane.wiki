## JSON 支持

### 概述

crane 基于 Jackson 支持根据操作配置动态填充 Json 对象，该功能主要基于`crane-jackson-implement`模块实现。

使用该功能前，请务必确保在 maven 引入该模块依赖：

~~~xml
<dependency>
    <groupId>top.xiajibagao</groupId>
    <artifactId>crane-jackson-implement</artifactId>
    <version>${last-version}</version>
</dependency>
~~~

crane 对 Json 的操作基于 ObjectMapper 的`top.xiajibagao.crane.jackson.impl.module.DynamicJsonNodeModule`模块。本质是在模块注册到 ObjectMapper 实例后，当使用该实例进行序列化时，模块根据操作配置，动态的对 JsonNode 进行读取与改写。



### 1、项目配置

**基本配置**

引入模块后 crane 将会自动向 spring  容器中注册必要的组件，但是核心的`DynamicJsonNodeModule`模块需要自行注册到用户使用的 ObjectMapper 中实例，一般即指 Controller 返回 Json 数据时使用的那个实例。

实例配置如下：

~~~java
@Configuration
public class ExampleCraneJacksonConfig {

    @Primary
    @Bean
    public ObjectMapper serializeObjectMapper(DynamicJsonNodeModule dynamicJsonNodeModule) {
        ObjectMapper objectMapper = new ObjectMapper();
        objectMapper.registerModule(dynamicJsonNodeModule); // 注册动态json模块
        return objectMapper;
    }

}
~~~

> 注意：由于 crane 内部组件默认会注册一个名为 `CraneInnerObjectMapper` 的 ObjectMapper 实例，因此如果再注册 ObjectMapper 的时候务必添加 `@Primary` 注解，否则其他一些框架默认直接根据 `ObjectMapper.class` 查找依赖，此时根据 Class 找到了多个实例，就会报错。

**自定义CraneInnerObjectMapper**

crane 内部会向 spring 注册一个名为 **“CraneInnerObjectMapper”** 的 ObjectMapper 实例，该实例用于构建填充时的 JsonNode 以及一些读写场景。

因此，若用户自定义使用的 ObjectMapper 有一些个性化的配置，比如配置了 `PropertyNamingStrategy` 或者 `SerializationInclusion` 之类，就需要将配置同步到内部的 ObjectMapper，否则处理后的 Json 对象可能会跟预期的有所偏差。

crane 默认的内部实例注册方法如下：

~~~java
@Order
// 仅当不存在名为CraneInnerObjectMapper的ObjectMapper实例时才注册该实例
@ConditionalOnMissingBean(value = ObjectMapper.class, name = CraneJacksonAutoConfiguration.CRANE_INNER_OBJECT_MAPPER) 
@Bean(CraneJacksonAutoConfiguration.CRANE_INNER_OBJECT_MAPPER)
public ObjectMapper objectMapper() {
    ObjectMapper objectMapper = new ObjectMapper();
    objectMapper.setSerializationInclusion(JsonInclude.Include.NON_NULL);
    return objectMapper;
}
~~~

因此，用户可以选择通过 `@PostConstruct` 注解，继承 `AbstractBeanFactoryAwareAdvisingPostProcessor` 或实现 `ApplicationRunner` 等方式，等到内部实例注册完毕后再同步配置，也可以直接重新声明一个同名类，覆盖默认配置。

### 2、类与字段配置

**类配置**

若有类需要在序列化时进行处理，则需要在该类上添加 `top.xiajibagao.crane.jackson.impl.annotation.ProcessJacksonNode` 注解，表示 `DynamicJsonNodeModule` 将在序列化时根据类型上是否存在该注解进行拦截，并为根据其操作配置生成序列化器。

与 `@ProcessResult` 注解相同，`@ProcessJacksonNode` 同样支持根据类型或 beanName 自行指定处理数据时所使用的执行器、解析器以及执行的操作组，如：

~~~java
@ProcessJacksonNode(
	parser = CombineOperationConfigurationParser.class,
    executor = UnorderedOperationExecutor.class,
    groups = { JsonGroup.class } 
)
public class Foo {}
~~~

**字段配置**

针对 Json 对象的字段配置前文字段操作配置一章完全一致，即包括针对对象属性的 `@Assemble` 和 `@Disassemble` 注解，以及针对类的 `@Operation` 注解都与普通的 JavaBean 一样。

但是由于 JsonNode 对象数据结构的特殊性，针对 JsonNode 需要专门的装配器与装卸器：

- `top.xiajibagao.crane.jackson.impl.operator.JacksonAssembler`：JsonNode 装配器；
- `top.xiajibagao.crane.jackson.impl.operator.JacksonDisassembler`：JsonNode 装卸器；

比如说，现在有一个类，他需要同时兼容两套处理方法，则需要为相同字段添加两套配置：

~~~java
// 使用反射装配器处理该类型对应的JavaBean
@Assemble(container = UserContainer.class, props = @prop(src = "name", ref = "userName"), assembler = BeanReflexAssembler.class)
// 使用JsonNode装配器处理该类型对应的Json对象
@Assemble(container = UserContainer.class, props = @prop(src = "name", ref = "userName"), assembler = JacksonAssembler.class)
private String id;
private String userName;
~~~

由于 `JacksonAssembler` 和 `JacksonDisssembler` 无法用于处理普通 JavaBean，而 `BeanReflexAssembler` 和 `BeanReflexDisassembler` 也无法用于处理 JsonNode，如果强行使用可能会导致意外结果，因此一般推荐**针对 Json 的操作配置与针对普通 JavaBean 的操作配置最好分组**，为此 crane 默认为 Json 操作提供了一个分组标识接口 `top.xiajibagao.crane.jackson.impl.helper.JsonGroup`。

> 此处配置略有繁琐，但考虑到一般不太可能一个字段同时需要对 JavaBean 和 Json 对象进行完全相同的填充操作，因此这一块计划留到后续再优化，如果有什么好的想法也欢迎反馈。



### 3、动态Json

由于 JsonNode 的特殊性，相比普通的 JavaBean，它可以直接添加或替换对象的属性值。

**追加字段**

假如我们有如下待序列化的对象，该对象只有一个 `id` 字段：

~~~java
@ProcessJacksonNode
public class Foo {
    private String id;
}
~~~

我们可以根据 id 动态添加 name 和 age 字段：

~~~java
@ProcessJacksonNode
public class Foo {
    @Assemble(assembler = JacksonAssembler, container = UserContainer.class, props = {
        @prop(src = "name", ref = "userName"), 
        @prop(src = "age", ref = "userAge")
    })
    private String id;
}
~~~

在序列化后得到如下 json 串：

~~~json
{
    "id": 1,
    "userName": "foo",
    "userAge": 12
}
~~~

**替换字段**

由于 JsonNode 本身相当于一个大 Map 集合，因此我们可以无视 Class 中的类型，直接替换指定字段的值：

~~~java
@ProcessJacksonNode
public class Foo {
    @Assemble(assembler = JacksonAssembler, container = KeyValueContainer.class, namespace = "sex")
    private Integer sex;
}
~~~

序列化后得到：

~~~java
{
    "sex": "男"
}
~~~

同理，如果是数据源容器中提供的数据源是对象也可以直接替换为对象：

~~~java
{
    "sex": {
        "id": 1,
        "name": "男"
    }
}
~~~

