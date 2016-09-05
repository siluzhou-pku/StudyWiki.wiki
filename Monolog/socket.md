这个handler可以允许你使用fsockopen 或者 pfsockopen来写自己的写向socket的日志程序。

现在的sockets网络环境中当你在请求中不打开/断开连接的时候很有用。

你可以使用unix:// prefix 来获取 unix sockets ，udp:// 来打开UDP sockets 而不是默认 TCP.
```
Basic Example

<?php

use Monolog\Logger;
use Monolog\Handler\SocketHandler;

// Create the logger
$logger = new Logger('my_logger');

// Create the handler
$handler = new SocketHandler('unix:///var/log/httpd_app_log.socket');
$handler->setPersistent(true);

// Now add the handler
$logger->pushHandler($handler, Logger::DEBUG);

// You can now use your logger
$logger->addInfo('My logger is now ready');
```
在这个例子中，使用 syslog-ng,你可以在日志server中看到下条:

cweb1 [2012-02-26 00:12:03] my_logger.INFO: My logger is now ready [] []
