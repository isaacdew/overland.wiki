## Enabling the Cache
First, you must add the `CacheServiceProvider` to the list of service providers in your `config.php`:
```php
...
'serviceProviders' => [
    ...
    \Overland\Core\Caching\CacheServiceProvider::class
],
...
```
Then add a `cache` key to your config with the driver specified and any options required:
```php
'app' => [
    ...
    'cache' => [
        'driver' => 'redis',
        'options' => [
            'scheme' => 'tcp',
            'host'   => '127.0.0.1',
            'port'   => 6379
        ]
    ]
]
```
## Drivers
### Transient
This leverages WordPress' transient cache under the hood and doesn't require any options.
```php
'app' => [
    ...
    'cache' => [
        'driver' => 'transient'
    ]
]
```
