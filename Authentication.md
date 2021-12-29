## Configuration
Inside your `config.php`, make sure the auth service provider and the auth middleware are listed:
```php
...
'serviceProviders' => [
    \Overland\Core\Authentication\AuthServiceProvider::class
],
'middleware' => [
    'auth' => \Overland\Core\Authentication\AuthMiddleware::class,
...
```

Also, make sure you've provided a `secretKey` in your `config.php`:
```php
'app' => [
    ...
    'secretKey' => $_ENV['secretKey'],
    ...
```
Make sure you take precautions to keep this key safe. It should not be in source control and your HTTP server should not be able to access it.

## Protecting Routes
First, create an endpoint where users can authenticate:
```php
use Overland\Core\Facades\Auth;

Route::post('/login', function($request) {
    return Auth::authenticate($request->get_param('username'), $request->get_param('password'));
});
```
Then protect the routes that need it:

```php
Route::middleware(['auth'])->group(function() {
    Route::get('protected-route', function() {
        // do stuff as the authenticated user!
    });
});
```
## How it Works
Authentication uses a JWT that is sent via an HTTP-only secure cookie. See the [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies) for more info on cookies.
