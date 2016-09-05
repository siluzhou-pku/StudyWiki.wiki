可以使用composer安装

```
composer require league/container
```
现在大部分框架都包括Composer，您需要注意包含以下文件：
```
<?php

// include the Composer autoloader
require 'vendor/autoload.php';

```

您也自行注册自动导入函数，不用composer来使用container

```
spl_autoload_register(function ($class) {
    $prefix = 'League\\Container\\';
    $base_dir = __DIR__ . '/src/';
    $len = strlen($prefix);
    if (strncmp($prefix, $class, $len) !== 0) {
        // no, move to the next registered autoloader
        return;
    }
    $relative_class = substr($class, $len);
    $file = $base_dir . str_replace('\\', '/', $relative_class) . '.php';
    if (file_exists($file)) {
        require $file;
    }
});
```
或者使用其余PSR-4兼容自动导入。