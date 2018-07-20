# PHP Hosts Manager

A very simple and minimalistic hosts file manager.

With this library you can create, edit and delete hosts in your `/etc/hosts` file.

### Requirements
- Linux, Windows or macOS
- PHP5.6

### Installation
```bash
$ composer require tyurderi/hosts
```

### Basic Usage
```php
require_once __DIR__ . '/vendor/autoload.php';

$editor = new tyurderi\Hosts\Editor();

// Create a new host entry
$host = $editor->push('127.0.0.1', 'example.com');

// Edit an existing host entry
$host = $editor->find('example.com');
echo $host->ip, PHP_EOL;      // => 127.0.0.1
echo $host->hosts, PHP_EOL;   // => example.com
echo $host->ignored, PHP_EOL; // => false
echo $host->empty, PHP_EOL;   // => false

$host->ip = '127.0.0.2';

$host->remove();

$editor->write();
```