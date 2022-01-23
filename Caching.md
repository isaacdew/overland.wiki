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
### Redis
To use the Redis driver you must first require the [predis composer package](https://packagist.org/packages/predis/predis) in your plugin's root directory: \
`composer require predis/predis`

Redis driver config options are passed on directly to the `Predis\Client` instance. Config example:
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
### Defining Your Own
You can define your own cache driver by extending `Overland\Core\Caching\CacheDriver` and referencing your class as the driver.

```php
use Overland\Core\Caching\CacheDriver;

class MyCacheDriver extends CacheDriver {
    public function get($key)
    {
        
    }

    public function put($key, $value, $seconds = 0)
    {
        
    }

    public function forget($key)
    {
        
    }

    public function has($key)
    {
        
    }

    public function flush()
    {

    }
}
```

Then in your `config.php`:
```php
'app' => [
    ...
    'cache' => [
        'driver' => MyCacheDriver::class,
        'options' => [
            // Any options your driver might need
        ]
    ]
]
```

## Usage
```php
use Overland\Core\Facades\Cache;

// put a value in the cache forever
Cache::put('key', 'value');

// put a value in the cache temporarily
Cache::put('key', 'value', DAY_IN_SECONDS);

// get a value from the cache
Cache::get('key');

// check if key is in cache
Cache::has('key');

// remove value from cache
Cache::forget('key');

// flush cache
Cache::flush();
```
Just like Laravel, the cache implementation also has a `remember` method:
```php
use Overland\Core\Facades\Cache;

$value = Cache::remember('key', DAY_IN_SECONDS, function() {
    return expensiveQuery();
});

```
