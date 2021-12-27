### Creating Middleware
Inside the Controllers directory, create a new file with the name following the psr-4 standard and create a class that extends `Overland\Core\Interfaces\Middleware`. The handle method can accept the current [WP_REST_Request](https://developer.wordpress.org/reference/classes/wp_rest_request/) instance. For example, `YourMiddleware.php` might look like this:

```php
namespace Overland\App\Middleware;

use WP_REST_Request;
use Overland\Core\Interfaces\Middleware;

class YourMiddleware implements Middleware
{
    public function handle(WP_REST_Request $request)
    {
        // Work your magic here!
    }
}
```

Then inside your `config.php`, you'll want to add your middleware to the list:
```php
...
'middleware' => [
    'your-middleware' => \Overland\App\Middleware\YourMiddleware::class,
    ...
]
...
```

And now you can use it with a route inside your `routes.php`:
```php
Route::middleware(['your-middleware'])->post('/uri', 'YourController@yourMethod');
```