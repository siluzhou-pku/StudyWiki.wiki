# 使用Monolog
- 安装
- 核心内容
- 日志分级
- 配置logger
- 在记录中添加额外数据
- 利用渠道
- 自定义日志格式

## 安装
Monolog可以从packagist上获得([monolog/monolog](http://packagist.org/packages/monolog/monolog))，并且可以从[Composer](http://getcomposer.org/)上安装。
```
    composer require monolog/monolog
```
如果你不用Composer,你可以从github上下载代码，然后使用PSR-0的兼容自动加载器（例如 [Symfony2 ClassLoader component](https://github.com/symfony/ClassLoader)）来加载Monolog 类。

## 核心内容

每一个logger实例都有一个channel(名称),和一个handler堆栈。只要给logger添加一条记录，它都会遍历处理handler堆栈。每一个handler决定是否充分处理记录。如果是的话，这条记录的传播在这里停止。

这样可以让日志设置更灵活，比如说，在堆栈的底部有一个StreamHandler，它把所有记录都记录到磁盘上。而在堆栈的顶部有一个MainHandler，它只会把记录的error信息发送到邮件里。Handler也有一个$bubble属性，主要是决定处理程序处理记录的时候是否阻塞。在这个例子中，MailHandler的$bubble属性设置为false。意味着MailHandler处理过的记录不会再传递给StreamHandler。

你可以创建多个Logger，每一个定义一个channel（例如，db,request,router,...)每一个都合并多个handler，这些可以被分享或者不被分享。这些channel在记录中得以体现，可以让你很容易的看见或者筛选记录。

每一个Handler也有一个Formatter，如果没有手动设置的话这个默认格式会生效。Formatter可以格式化传入规范和传入记录可以让handler输出有用的信息。

Monolog不允许自定义严重级别，只提供8个RFC5424等级（debug, info, notice, warning, error, critical, alert, emergency）以达到基本过滤的目的，但是为了可以排序等其他情况，等级需要更多的灵活性。你可以给Logger添加Processors来给记录在处理前添加多余的信息(tags,user ip...)

## 日志等级
Monolog支持以下RFC 5424描述的日志等级：
- DEBUG (100): 详细的调试信息
- INFO (200): 感兴趣的事件，例如:用户登录，SQL信息等。
- NOTICE (250): 正常但是重要的事件。
- WARNING (300): 异常但没出错的事件。例如：使用弃用的APIs，没有好好使用APIs，不如意但是没有出错的事情。
- ERROR (400): 运行出错这类不需要立刻回应但是必须要记录和监测的事件。
- CRITICAL (500): 紧急情况，例如，应用程序组件不可得，意外的错误等。
- ALERT (550): 必须立刻采取行动的情况。例如：整个网站关闭，数据库不可得等。这些应该触发短信提醒叫你起床。
- EMERGENCY (600):系统不可用。


## 配置Logger
下面是一个基本的设置：在DEBUG等级上给文件和firephp发送日志：
```
<?php

use Monolog\Logger;
use Monolog\Handler\StreamHandler;
use Monolog\Handler\FirePHPHandler;

// Create the logger
$logger = new Logger('my_logger');
// Now add some handlers
$logger->pushHandler(new StreamHandler(__DIR__.'/my_app.log', Logger::DEBUG));
$logger->pushHandler(new FirePHPHandler());

// You can now use your logger
$logger->addInfo('My logger is now ready');
```
下面来解释下上述代码：

第一步建立代码中需要使用的logger实例，该参数是一个Channel名称，这会在你使用多个logger的时候非常有用。（更多有关详细信息请参考下文）

这个logger实例本身不知道如何处理一条记录，它把这委派给一些handlers。上述代码在栈中注册了两个handlers，可以用两种不同的方法来处理记录。

注意到FirePHPHandler首先被召唤，因为它在堆栈的顶部。这可以让你在想要覆盖其他配置好的logger而冒泡禁用的时候临时增加一条记录

> 如果你独立使用Monolog，并且想要找到一种简单的方法来配置处理器，[theorchard/monolog-cascade](https://github.com/theorchard/monolog-cascade)可以帮助你用PHP数组、yaml或者json来配置复杂的logging

## 在记录中添加额外数据
Monolog提供两种方法，在简单的文本信息中添加额外的方法。

### 使用logging上下文
第一种方式是上下文，允许在记录中传递一个数据数组。
```
$logger->addInfo('Adding a new user', array('username' => 'Seldaek'));
```

简单的handler，比如说StreamHandler会简单处理数组为字符串，但是复杂的handler会利用上下文，比如firePhp可以用很漂亮的方式呈现数组。

### 使用processors
第二种添加额外数据的方式是通过processor。processor是请求及付的，他们会获取记录作为参数，而且在最终改变额外部分后返回。接下来让我们写一个processor在记录中增加一些虚拟数据：
```
<?php

$logger->pushProcessor(function ($record) {
    $record['extra']['dummy'] = 'Hello world!';

    return $record;
});
```
Monolog提供一些可以在程序中使用的内置processors，具体列表请看[专用章节](https://github.com/Seldaek/monolog/blob/master/doc/02-handlers-formatters-processors.md#processors)
>Tip:processor也以用特定的handler替代只适用于该handler的logger注册。

### 利用channel

channel是用于确定记录和应用哪一部分相关的重要方法。这在大工程中很有用。

想象两个loggers共享一个handler，写入记录到文件中。channel可以允许你确定每条记录由哪个logger记录的。你还可以通过这个在文件中查找或者过滤信道。
```

use Monolog\Logger;
use Monolog\Handler\StreamHandler;
use Monolog\Handler\FirePHPHandler;

// Create some handlers
$stream = new StreamHandler(__DIR__.'/my_app.log', Logger::DEBUG);
$firephp = new FirePHPHandler();

// Create the main logger of the app
$logger = new Logger('my_logger');
$logger->pushHandler($stream);
$logger->pushHandler($firephp);

// Create a logger for the security-related stuff with a different channel
$securityLogger = new Logger('security');
$securityLogger->pushHandler($stream);
$securityLogger->pushHandler($firephp);

// Or clone the first one to only change the channel
$securityLogger = $logger->withName('security');
```

### 定制日志格式
在Monolog中定制文件、通道、邮件、数据库等中的日志格式。大多数handler使用：
```
$record['formatted']
```
数值即可被自动导入到日志设备中。这个数值由格式设置决定。你可以在预定义的格式类中选择或者自己定义。（例如，设置为人工可读的多行文本文件）

为了配置一个预定义的格式类，在处理程序领域内设置：
```
// the default date format is "Y-m-d H:i:s"
$dateFormat = "Y n j, g:i a";
// the default output format is "[%datetime%] %channel%.%level_name%: %message% %context% %extra%\n"
$output = "%datetime% > %level_name% > %message% %context% %extra%\n";
// finally, create a formatter
$formatter = new LineFormatter($output, $dateFormat);

// Create a handler
$stream = new StreamHandler(__DIR__.'/my_app.log', Logger::DEBUG);
$stream->setFormatter($formatter);
// bind it to a logger object
$securityLogger = new Logger('security');
$securityLogger->pushHandler($stream);
```

你也可以在多个handler间多次使用同样的格式，并且在多个logger中分析这些handler。
