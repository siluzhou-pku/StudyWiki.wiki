# 高级功能
## 委派

委派是一种可以允许您注册一个或多个后台Container的方法，主要用于当这个container无法解决服务时，尝试解析服务。

一个委派器必须是container-interop的实现，并且可以用delegate方法注册。
```
<?php

namespace Acme\Container;

use Interop\Container\ContainerInterface;

class DelegateContainer implements ContainerInterface
{
    // ..
}

```


```
<?php

$container = new League\Container\Container;
$delegate  = new Acme\Container\DelegateContainer;

// this method can be invoked multiple times, each delegate
// is checked in the order that it was registered
$container->delegate($delegate);

```
现在一个委派就被注册了，如果一个服务无法完成，container将会调用委派的has和get方法来解决这个服务请求。

## 自动匹配
注意：自动匹配系统默认是关闭的，但是可以通过注册ReflectionContainer作用container的委派来打开这一设置。

Container可以自动通过检查构造器参数的类型提示自动解析对象和它的递归依赖项。不幸的是，这个方法有一些小的限制，但这些限制对小型的程序有利。首先，你必须使用构造器注入，其次，注入必须为对象。
```
<?php

namespace Acme;

class Foo
{
    public $bar;

    public $baz;

    public function __construct(Bar $bar, Baz $baz)
    {
        $this->bar = $bar;
        $this->baz = $baz;
    }
}

```
```
<?php

namespace Acme;

class Bar
{
    public $bam;

    public function __construct(Bam $bam)
    {
        $this->bam = $bam;
    }
}

```

```
<?php

namespace Acme;

class Baz
{
    // ..
}
```
```
<?php

namespace Acme;

class Bam
{
    // ..
}

```

在上述代码中，Foo有两个依赖项Bar和Baz。Bar又依赖于Bam.通常你需要这么做来返回Foo的实例：
```
<?php

$bam = new Acme\Bam;
$baz = new Acme\Baz;
$bar = new Acme\Bar($bam);
$foo = new Acme\Foo($bar, $baz);
```

在有嵌套的依赖项的前提下，这样子处理会让结果相当的笨重，而且很难跟踪。通过使用Container，返回一个完全配置好的Foo的实例就相当简单。
```
<?php

$container = new League\Container\Container;

// register the reflection container as a delegate to enable auto wiring
$container->delegate(
    new League\Container\ReflectionContainer
);

$foo = $container->get('Acme\Foo');

var_dump($foo instanceof Acme\Foo); // true
var_dump($foo->bar instanceof Acme\Bar); // true
var_dump($foo->baz instanceof Acme\Baz); // true
var_dump($foo->bar->bam instanceof Acme\Bam); // true
```


## 变形器 ？？
变形器允许您定义对某种特殊类型的对象在变为容器前的最后一项操作。

当您想要实现特定接口的对象上的某种方法时，这个非常有用。

想象下你有LoggerAwareInterface接口，想要继承这个接口实现一个叫做setLogger，每次检索到一个类的时候就传递一个记录。

```
$container->register('Some\Logger');
$container->register('Some\LoggerAwareClass'); // implements LoggerAwareInterface
$container->register('Some\Other\LoggerAwareClass'); // implements LoggerAwareInterface

$container->inflector('LoggerAwareInterface')
          ->invokeMethod('setLogger', ['Some\Logger']); // Some\Logger will be resolved via the container
```


这样子除了单独对每一个类增加一个方法调用，我们还可以简单的定义一个变形器，调用这种类型的类的方法。

## 服务提供器

服务提供器可以给您带来这些好处：可以组织您的容器的定义，从而得到更大的应用程序的性能提升。

为了创建服务提供器，只需要简单的扩展基本的服务提供器，并且定义想要注册的内容即可。

```
<?php

namespace Acme\ServiceProvider;

use League\Container\ServiceProvider\AbstractServiceProvider;

class SomeServiceProvider extends AbstractServiceProvider
{
    /**
     * The provides array is a way to let the container
     * know that a service is provided by this service
     * provider. Every service that is registered via
     * this service provider must have an alias added
     * to this array or it will be ignored.
     *
     * @var array
     */
    protected $provides = [
        'key',
        'Some\Controller',
        'Some\Model',
        'Some\Request'
    ];

    /**
     * This is where the magic happens, within the method you can
     * access the container and register or retrieve anything
     * that you need to, but remember, every alias registered
     * within this method must be declared in the `$provides` array.
     */
    public function register()
    {
        $this->getContainer()->add('key', 'value');
        
        $this->getContainer()->add('Some\Controller')
             ->withArgument('Some\Request')
             ->withArgument('Some\Model');

        $this->getContainer()->add('Some\Request');
        $this->getContainer()->add('Some\Model');
    }
}


```

为了注册这服务提供器，使得容器简单传递提供器的实例或者类的全称限定名到League\Container\Container::addServiceProvider 方法

```
<?php

$container = new League\Container\Container;

$container->addServiceProvider(new Acme\ServiceProvider\SomeServiceProvider);
$container->addServiceProvider('Acme\ServiceProvider\SomeServiceProvider');

```

这个注册方法只有当$provides 数组中一个别名被container请求的时候才会唤起，因此，当我们需要检索服务供应器提供的某一项目时，它一直到真正需要的时候才会注册，这提高了当你项目变大依赖增加时的性能。



## 启动服务供应器

如果功能上要求当服务供应器提供给container的时候就需要运行，例如，设置包括配置文件的变形器，我们可以让服务供应器自启动，通过继承
BootableServiceProviderInterface.

```
<?php

namespace Acme\ServiceProvider;

use League\Container\ServiceProvider\AbstractServiceProvider;
use League\Container\ServiceProvider\BootableServiceProviderInterface;

class SomeServiceProvider extends AbstractServiceProvider implements BootableServiceProviderInterface
{
    /**
     * @var array
     */
    protected $provides = [
        // ...
    ];
    
    /**
     * In much the same way, this method has access to the container
     * itself and can interact with it however you wish, the difference
     * is that the boot method is invoked as soon as you register
     * the service provider with the container meaning that everything
     * in this method is eagerly loaded.
     *
     * If you wish to apply inflectors or register further service providers
     * from this one, it must be from a bootable service provider like
     * this one, otherwise they will be ignored.
     */
    public function boot()
    {
        $this->getContainer()
             ->inflector('SomeType')
             ->invokeMethod('someMethod', ['some_arg']);
            
    }

    /**
     * {@inheritdoc}
     */
    public function register()
    {
        // ...
    }
}
```