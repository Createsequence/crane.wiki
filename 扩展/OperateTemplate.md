## OperateTemplate

参考 spring 提供提供的各种 XXXTemplate，crane 也提供了用于快速处理数据的封装类`OperateTemplate`。

他是对 crane 功能的封装，用于在代码中快速的调用 crane 的填充功能，以免去繁琐的样板代码：

~~~java
List<Foo> foos = Arrays.asList(new Foo(), new Foo(), new Foo(), new Foo());
operateTemplate.process(foos); // 通过spring容器获取
~~~

`OperateTemplate`创建时会指定好各项默认组件，然后使用时自行选择带有不同方法参数的重载方法即可。

~~~java
// 处理数据，使用自定义的配置类与执行器
operateTemplate.process(data, configuration, operationExecutor);
// 处理数据，使用自定义的配置类与默认执行器
operateTemplate.process(data, configuration);
// 处理数据，使用默认的解析器解析配置，然后再使用默认执行器执行
operateTemplate.process(data);
// 处理数据，使用默认的解析器解析配置，然后再使用自定义的执行器执行
operateTemplate.process(data, operationExecutor);
~~~

当用户不需要使用特定组件时，OperateTemplate 会直接使用默认配置，当用户指定使用特定组件时，它会使用该组件替换默认配置。