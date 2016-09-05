# Handlers、Formatters和Processors
- Handlers
    -  文件日志和系统日志
    -  发送警告和邮件
    -  特定服务器和网络日志
    -  发展中的日志功能
    -  数据库日志
    -  包装、特殊处理程序
- Formatters
- Processors
- 第三方包

## Handlers
### 发送日志和系统日志
- [StreamHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/StreamHandler.php):记录日志到任一PHP流中，用于文档记录。
- [RotatingFileHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/RotatingFileHandler.php)：每天创建一个新的日志文件，记录日志到该文件中。超过$maxFiles的文件会自动删除。
- [SyslogHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/SyslogHandler.php)：记录日志到系统日志中。
- [ErrorLogHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/ErrorLogHandler.php)：记录到PHP error_log()函数的日志。
- [ProcessHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/ProcessHandler.php)：记录日志到任一进程指定命令的标准输入。


### 发送警告和邮件
- [NativeMailerHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/NativeMailerHandler.php):通过PHP的mail()函数发送邮件
- [SwiftMailerHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/SwiftMailerHandler.php): 通过Swift_Mailer实例发送邮件
- [PushoverHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/PushoverHandler.php): 通过 Pushover接口发送手机提醒
- [HipChatHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/HipChatHandler.php): 通过接口在HipChat里记录日志
- [FlowdockHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/FlowdockHandler.php): 在Flowdock账户里记录日志.
- [SlackHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/SlackHandler.php): 在Slack账户里记录日志.
- [SendGridHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/SendGridHandler.php): 通过SendGrid接口发送邮件.
- [MandrillHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/MandrillHandler.php):用Swift_Message实例通过Mandrill API发送日志.
- [FleepHookHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/FleepHookHandler.php): 用Webhook给Fleep 会话记录日志.
- [IFTTTHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/IFTTTHandler.php): 通知 IFTTT触发器日志channel，级别和信息。
### 特定服务器和网络日志

-    [SocketHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/SocketHandler.php):记录日志到 sockets, 用这个handler 来处理 UNIX和 TCP sockets. 
-    [AmqpHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/AmqpHandler.php):记录日志到 记录日志到 amqp compatible server.需要 php-amqp 扩展 (1.0+).
-    [GelfHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/GelfHandler.php):记录日志到 Graylog2 server.
-    [CubeHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/CubeHandler.php):记录日志到Cube server.
-    [RavenHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/RavenHandler.php): 使用 raven 记录日志到Sentry server
-    [ZendMonitorHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/ZendMonitorHandler.php):记录日志到Zend Server上的 Zend Monitor.
-    [NewRelicHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/NewRelicHandler.php):记录日志到 NewRelic应用.
-    [LogglyHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/LogglyHandler.php):记录日志到Loggly 账户.
-    [RollbarHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/RollbarHandler.php):记录日志到 Rollbar 账户.
-    [SyslogUdpHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/SyslogUdpHandler.php):记录日志远程Syslogd server.
-    [LogEntriesHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/LogEntriesHandler.php):记录日志到LogEntries 账户.
-    [LogmaticHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/LogmaticHandler.php):记录日志到 Logmatic 账户.

### 发展中的日志功能

- [FirePHPHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/FirePHPHandler.php): 为FirePHP设计的Handler, 在firebug中提供内联控制信息。
- [ChromePHPHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/ChromePHPHandler.php): 为ChromePHP设计的Handler, 在Chrome中提供内联控制信息。
- [BrowserConsoleHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/BrowserConsoleHandler.php): 不需要额外扩展下发送日志到浏览器的JavaScript控制的Handler，支持大多数浏览器支持 的控制接口。
- [PHPConsoleHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/PHPConsoleHandler.php): 为PHP Console设计的Handler, 在chrome中提供内联控制信息和弹窗通知。

### 数据库日志

-  [RedisHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/RedisHandler.php): 在redis服务器上记录日志.
-  [MongoDBHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/MongoDBHandler.php): 通过Mongo扩展在MongoDB上写记录。
-  [CouchDBHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/CouchDBHandler.php): 在CouchDB服务器上写日志.
-  [DoctrineCouchDBHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/DoctrineCouchDBHandler.php): 通过Doctrine CouchDB ODM在CouchDB上记录日志。
-  [ElasticSearchHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/ElasticSearchHandler.php): 在Elastic Search服务器上写日志.
-  [DynamoDbHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/DynamoDbHandler.php): 用[AWS SDK](https://github.com/aws/aws-sdk-php)在DynamoDB表上写日志.



### Wrappers、特殊的Handlers
- [FingersCrossedHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/FingersCrossedHandler.php):一个非常有意思的Wrapper，它把logger作为参数，聚集所有级别的日志记录，直到超过定义的危险级别。超过时它将会提供包括低危险级别的全部记录，来处理程序。这意味着在一个错误真正发生前你在日志中看不到任何记录，但是当错误发生时你将会得到全部信息，包括debug,info的记录。这在当且仅当你需要的时候，提供需要的所有信息。
- [DeduplicationHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/DeduplicationHandler.php):当危急错误发生的时候你需要发送通知或者邮件时很有用。它把logger作为参数，聚集所有等级的日志记录直到请求结束（或者调用flush()时）。该时刻会提供所有记录用于处理，但是仅当这些记录在给定时间段内是独一无二的（默认时间60s）。如果记录重复则简单丢弃。该处理器的主要在发生危急失败的时候使用，例如数据库不可读，会导致所有请求失败，将会产生大量要发送的通知，添加这个handler可以减少通知数量到一个可控制的数量级。
- [WhatFailureGroupHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/WhatFailureGroupHandler.php): 这个Handler由GroupHandler 扩展来，忽略每一个子handler引起的异常。这允许你在远程TCP连接可能失效但是希望其他handler继续处理不想让全体程序失败的情况下忽略问题。
- [BufferHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/BufferHandler.php): 这个handler会将接收到的所有记录都放在缓存中，直到调用close()时才会调用handler上的handleBatch，一次性包装所有的日志信息。举例来说，这样子可以在一条邮件里包括所有的日志记录，而不是每一条记录发送一封邮件。
- [GroupHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/GroupHandler.php): 这个handler和其他handlers组为一组.每一个handler接收到的记录都会发送到一组内的其余handler上。
- [FilterHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/FilterHandler.php): 这个handler只会处理经过包装handler的特定等级的记录。
- [SamplingHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/SamplingHandler.php): 包装其他handler，当你想要存储一些记录的时候可以获得范例记录。
- [NullHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/NullHandler.php): 它可以处理的所有记录都会被抛弃。这可以置于一个现有handler堆栈的顶部来临时禁用它。
- [PsrHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/PsrHandler.php): 可以用于将日志记录转发到一个现有的PSR-3 logger上。
- [TestHandler](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/TestHandler.php): 可以用于测试，它记录发送到它的所有记录，并且有权利读出所有信息。
- [HandlerWrapper](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Handler/HandlerWrapper.php): 一个简单的handler wrapper，你可以很容易的继承它来自定义包装器。

### Formatters

-    [LineFormatter](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Formatter/LineFormatter.php): 将日志记录格式化为一行字符串.
-    [HtmlFormatter](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Formatter/HtmlFormatter.php): 将日志记录格式化为人工可读的html表格形式，大部分邮件可用。
-    [NormalizerFormatter](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Formatter/NormalizerFormatter.php): 将对象、源标准化为字符串，使得一条日志可以很容易序列化和编码。
-    [ScalarFormatter](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Formatter/ScalarFormatter.php): 将日志记录格式化为标量数据的关联数组。
-    [JsonFormatter](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Formatter/JsonFormatter.php): 将日志记录编为json形式。
-    [WildfireFormatter](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Formatter/WildfireFormatter.php): 将日志记录格式化为Wildfire/FirePHP规定的形式，仅用于FirePHPHandler.
-    [ChromePHPFormatter](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Formatter/ChromePHPFormatter.php): 将日志记录格式化为ChromePHP格式，仅用于ChromePHPHandler.
-    [GelfMessageFormatter](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Formatter/GelfMessageFormatter.php): 将日志记录格式化为 Gelf信息实例，仅用于GelfHandler.
-    [LogstashFormatter](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Formatter/LogstashFormatter.php): 将日志记录格式化为 logstash event json,仅用于输入下所列的所有handler.
-    [ElasticaFormatter](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Formatter/ElasticaFormatter.php):将日志记录格式化为Elastica\Document对象，仅用于ElasticSearchHandler.
-    [LogglyFormatter](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Formatter/LogglyFormatter.php):将日志记录格式化为Loggly信息，仅用于LogglyHandler.
-    [FlowdockFormatter](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Formatter/FlowdockFormatter.php): 将日志记录格式化为Flowdock 信息，仅用于FlowdockHandler.
-    [MongoDBFormatter](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Formatter/MongoDBFormatter.php): 将DateTime实例格式化为MongoDate，对象递归转化为数组，仅用于MongoDBHandler.
-    [LogmaticFormatter](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Formatter/LogmaticFormatter.php): 将日志记录格式化为Logmatic信息，仅用于LogmaticHandler.

### Processors
- [PsrLogMessageProcessor](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Processor/PsrLogMessageProcessor.php): 根据PSR-3规则处理日志记录，将 {foo} 替换为$context['foo'].
- [IntrospectionProcessor](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Processor/IntrospectionProcessor.php): 从日志调用时添加 line/file/class/method .
- [WebProcessor](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Processor/WebProcessor.php): 添加现有需要的 URI, 向日志记录请求方法和客户端IP.
- [MemoryUsageProcessor](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Processor/MemoryUsageProcessor.php): 在日志记录里添加当前内存使用情况.
- [MemoryPeakUsageProcessor](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Processor/MemoryPeakUsageProcessor.php): 在日志记录里添加峰值内存使用情况。.
- [ProcessIdProcessor](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Processor/ProcessIdProcessor.php): 在日志记录里添加 process id。
- [UidProcessor](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Processor/UidProcessor.php): 在日志记录里添加独一无二的ID.
- [GitProcessor](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Processor/GitProcessor.php): 在日志记录里添加当前git分支和提交.
- [TagProcessor](https://github.com/Seldaek/monolog/blob/master/src/Monolog/Processor/TagProcessor.php): 在日志记录里添加预定义的tag数组.

### 第三方包
第三方 handlers, formatters 和processors列在了wiki中，如果你自己发布一个新的也可以自己使用。