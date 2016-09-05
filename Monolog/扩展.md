

Monolog是完全可扩展的，可以允许你按照自己的需求调整logger。

## 写自己的handler

Monolog提供了许多内置的handler，但是如果你需要用的包不存在，你可以自己写一个，在自己的logger中使用。

让我们写一个PDOHandler，将日志记录存在数据库里。我们可以继承Monolog提供的抽象类。
```
<?php

use Monolog\Logger;
use Monolog\Handler\AbstractProcessingHandler;

class PDOHandler extends AbstractProcessingHandler
{
    private $initialized = false;
    private $pdo;
    private $statement;

    public function __construct(PDO $pdo, $level = Logger::DEBUG, $bubble = true)
    {
        $this->pdo = $pdo;
        parent::__construct($level, $bubble);
    }

    protected function write(array $record)
    {
        if (!$this->initialized) {
            $this->initialize();
        }

        $this->statement->execute(array(
            'channel' => $record['channel'],
            'level' => $record['level'],
            'message' => $record['formatted'],
            'time' => $record['datetime']->format('U'),
        ));
    }

    private function initialize()
    {
        $this->pdo->exec(
            'CREATE TABLE IF NOT EXISTS monolog '
            .'(channel VARCHAR(255), level INTEGER, message LONGTEXT, time INTEGER UNSIGNED)'
        );
        $this->statement = $this->pdo->prepare(
            'INSERT INTO monolog (channel, level, message, time) VALUES (:channel, :level, :message, :time)'
        );

        $this->initialized = true;
    }
}
```

你可以在你的logger里这样使用这个handler：
```
<?php

$logger->pushHandler(new PDOHandler(new PDO('sqlite:logs.sqlite')));

// You can now use your logger
$logger->addInfo('My logger is now ready');
```
这个 Monolog\Handler\AbstractProcessingHandler类可以提供handler需要的大部分逻辑，包括processor的使用和日志格式的设置（这里我们使用$record['formatted']而不是$record['message']）