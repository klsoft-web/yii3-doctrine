# YII3-DOCTRINE

The package provides an easy way to integrate the [Yii3 framework](https://yii3.yiiframework.com) with the [Doctrine ORM](https://www.doctrine-project.org/).

See also:

- [YII3-CACHE-DOCTRINE](https://github.com/klsoft-web/yii3-cache-doctrine) - The package provides the [PSR-16](https://www.php-fig.org/psr/psr-16/) cache using the [Doctrine ORM](https://www.doctrine-project.org/).
- [YII3-RBAC-DOCTRINE](https://github.com/klsoft-web/yii3-rbac-doctrine) - The package provides [Yii RBAC](https://github.com/yiisoft/rbac) storage using the [Doctrine ORM](https://www.doctrine-project.org/).
- [YII3-DATAREADER-DOCTRINE](https://github.com/klsoft-web/yii3-datareader-doctrine) - The package provides a [Yii3 data reader](https://github.com/yiisoft/data?tab=readme-ov-file#reading-data) that uses the [Doctrine ORM](https://www.doctrine-project.org/).
- [YII3-DOCTRINE-APP](https://github.com/klsoft-web/yii3-doctrine-app)  - A [Yii3](https://yii3.yiiframework.com) web application template that supports the [Doctrine ORM](https://www.doctrine-project.org/). 
- [Yii CMS](https://github.com/klsoft-web/yii3-cms) - A content management system based on the [Yii3 framework](https://yii3.yiiframework.com) that uses the [Doctrine ORM](https://www.doctrine-project.org/). It can be customised using the [Composer](https://getcomposer.org/) package manage.

## Requirement

 - PHP 8.2 or higher.

## Installation

```bash
composer require klsoft/yii3-doctrine
```

## How to use

### 1. Configure the EntityManagerInterface.

Add the Doctrine parameters to the `config/common/params.php`:

```php
return [
    // ...
    'doctrine' => [
        'paths' =>  [__DIR__ . '/../../src/Data/Entities'],
        'isDevMode' => false,
        'connection' => [
            'driver'   => 'pdo_mysql',
            'user'     => 'mydb',
            'password' => 'secret',
            'dbname'   => 'mydb',
        ]
    ],
];
```

Register the Doctrine dependencies in the `config/common/di/application.php`:

```php
use Doctrine\DBAL\Tools\Console\ConnectionProvider;
use Doctrine\DBAL\Tools\Console\ConnectionProvider\SingleConnectionProvider;
use Doctrine\ORM\ORMSetup;
use Doctrine\DBAL\DriverManager;
use Doctrine\ORM\Configuration;
use Doctrine\ORM\EntityManagerInterface;
use Doctrine\ORM\EntityManager;
use Doctrine\ORM\Tools\Console\EntityManagerProvider;
use Doctrine\ORM\Tools\Console\EntityManagerProvider\SingleManagerProvider;
use Psr\Cache\CacheItemPoolInterface;
use Psr\Container\ContainerInterface;
use Symfony\Component\Cache\Adapter\FilesystemAdapter;
use Doctrine\ORM\Proxy\ProxyFactory;
use Yiisoft\Aliases\Aliases;

return [
    // ...
    CacheItemPoolInterface::class => static function (ContainerInterface $container) {
        return new FilesystemAdapter(directory: $container->get(Aliases::class)->get('@runtime/cache/doctrine'));
    }, //One of the following adapters can be used instead: Psr16Adapter, RedisAdapter, MemcachedAdapter, DoctrineDbalAdapter, and so forth.
    Configuration::class => static function (ContainerInterface $container) use ($params) {
        $arguments = [
            'paths' => $params['doctrine']['paths'],
            'isDevMode' => $params['doctrine']['isDevMode'],
            'cache' => $container->get(CacheItemPoolInterface::class),
        ];

        if (PHP_VERSION_ID >= 80400) {
            $config = ORMSetup::createAttributeMetadataConfig(...$arguments);
            $config->enableNativeLazyObjects(true);
        } else {
            $config = ORMSetup::createAttributeMetadataConfiguration(...$arguments);
            $config->setAutoGenerateProxyClasses(ProxyFactory::AUTOGENERATE_FILE_NOT_EXISTS_OR_CHANGED);
        }

        return $config;
    },
    EntityManagerInterface::class => static function (ContainerInterface $container) use ($params) {
        $configuration = $container->get(Configuration::class);
        return new EntityManager(
            DriverManager::getConnection(
                $params['doctrine']['connection'],
                $configuration
            ),
            $configuration);
    },
    EntityManagerProvider::class => SingleManagerProvider::class,
    ConnectionProvider::class => static function (ContainerInterface $container) use ($params) {
        $configuration = $container->get(Configuration::class);
        return new SingleConnectionProvider(
            DriverManager::getConnection(
                $params['doctrine']['connection'],
                $configuration
            )
        );
    },
];
```

### 2. Run the Doctrine console command.

Example:
```bash
./yii doctrine:orm:schema-tool:create
```

The following commands are currently available:

- doctrine:orm:schema-tool:create
- doctrine:orm:schema-tool:drop
- doctrine:orm:schema-tool:update
- doctrine:orm:validate-schema
- doctrine:orm:mapping-describe
- doctrine:orm:generate-proxies
- doctrine:orm:run-dql
- doctrine:orm:info
- doctrine:orm:clear-cache:metadata
- doctrine:orm:clear-cache:query
- doctrine:orm:clear-cache:result
- doctrine:dbal:run-sql

Display help for a command:
```bash
./yii <command> --help
```

### 3. Inject the EntityManagerInterface.

Example:

```php
use Doctrine\ORM\EntityManagerInterface;

final class ProductRepository implements ProductRepositoryInterface
{
    public function __construct(private EntityManagerInterface $entityManager)
    {
    }
}
```
