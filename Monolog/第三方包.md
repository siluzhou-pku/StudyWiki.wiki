
该页列出了使用有用的monolog handlers, formatters 和 processors的第三方包.

# Handlers

- [**tylercd100/monolog-sms**](https://github.com/tylercd100/monolog-sms) 发送日志到 SMS 消息服务，比如 Plivo 和 Twilio
- [**nackjicholson/monolog-gitter-im**](https://github.com/nackjicholson/monolog-gitter-im) 发送日志到 [gitter.im](https://gitter.im/) API.
- [**logentries/logentries-monolog-handler**](https://github.com/logentries/logentries-monolog-handler)发送日志到 [logentries.com](https://logentries.com/) 账户.
- [**mead-steve/mono-snag**](https://github.com/meadsteve/MonoSnag) 发送日志到 [bugsnag](https://bugsnag.com/) 账户.
- [**bartlett/monolog-callbackfilterhandler**](https://github.com/llaville/monolog-callbackfilterhandler)根据callback函数列表筛选记录的 handler wrapper。
- [**waza-ari/monolog-mysql**](https://github.com/waza-ari/monolog-mysql) 孕育存储日志信息到 MySQL 表格
- [**bartlett/monolog-growlhandler**](https://github.com/llaville/monolog-growlhandler) 发送提醒到Mac OS X 或 Windows上Growl的handler。
- [**yegortokmakov/monolog-fluentd**](https://github.com/yegortokmakov/monolog-fluentd)  发送提醒到Fluentd / td-agent的handler。
- [**do3meli/monolog-cassandra**](https://github.com/do3meli/monolog-cassandra)  基于[DataStax PHP-Driver](https://github.com/datastax/php-driver) 的Cassandra 数据库handler
- [**understand/understand-monolog**](https://github.com/understand/understand-monolog) 发送日志到 [Understand.io](http://www.understand.io/).
- [**bradmkjr/monolog-wordpress**](https://github.com/bradmkjr/monolog-wordpress) 允许很容易使用wordpress  $wpdb连接存储日志信息.
- [**websoftwares/monolog-zmq-handler**](https://github.com/websoftwares/MonologZMQHandler) 通过 [ZeroMQ (ØMQ)](http://zeromq.org/) socket发送日志。
- [**max13/monobullet**](https://github.com/max13/Monobullet)通过[Pushbullet](http://pushbullet.com/)发送日志.
- [**maxbanton/cwh**](https://github.com/maxbanton/cwh) 发送日志到 [Amazon CloudWatch Logs](http://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_GettingStarted.html)

# Formatters

- [**bramus/monolog-colored-line-formatter**](https://github.com/bramus/monolog-colored-line-formatter) 继承 LineFormatter ，添加 ANSI 颜色容量.
- [**vube/monolog-splunk-formatter**](https://github.com/vube/monolog-splunk-formatter) 继承 LineFormatter and optimizes for Splunk log ingestion, specifically for context name=value data.
- [**lunatic666/monolog-bunyan-formatter**](https://github.com/Lunatic666/monolog-bunyan-formatter) 格式化日志 [bunyan style](https://github.com/trentm/node-bunyan)
- [**superbalist/monolog-google-cloud-json-formatter**](https://github.com/Superbalist/monolog-google-cloud-json-formatter)为Google云日志格式化你的日志g.
- [**serendipity_hq/monolog_colorful_html_line_formatter**](https://github.com/Aerendir/MonologColorfulHtmlLineFormatter) 格式化日志为有颜色的html，但是像lineformatter 一样遵循一条记录短的一行。


# Processors

- [**glopgar/monolog-timer-processor**](https://github.com/glopgar/monolog-timer-processor) 通过在信息中添加时间信息，允许代码暗战时间分段.

# Others

- [**theorchard/monolog-cascade**](https://github.com/theorchard/monolog-cascade) 让你用PHP 数组，yaml或者json设置很容易的配置复杂的 handler 

- [**bitrix-expert/monolog-adapter**](https://github.com/bitrix-expert/monolog-adapter)用于Bitrix CMS 的 handler和 formatter。 