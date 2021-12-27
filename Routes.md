### Creating a Route
Inside of the `routes.php` file simply register your route using the Facade:
```php
Route::get('my-path', function() {
    // route code
});
```
As shown above, you can use a closure with a route but you can also use a string like so:
```php
Route::get('test', 'ExampleController@test');
```
Or you can pass in an array with the controller class name and method:
```php
Route::get('test', [ExampleController::class, 'test']);
```

### Groups
Routes with the same attributes can be grouped just like Laravel:
```php
Route::group(['middleware' => ['auth']], function() {
    Route::get('test', 'ExampleController@test');
});
```
Or you can be more declarative:
```php
Route::middleware(['auth'])->group(function() {
    Route::get('test', 'ExampleController@test');
});
```

### Available Attributes

#### Prefix

If you want a group of routes to share a URI prefix:
```php
Route::prefix('my-prefix')->group(function() {
    Route::get('my-route', 'ExampleController@test');
});
```

#### Middleware
Specify the middleware to be used with a specific route or group of routes:
```php
Route::get('my-route', 'ExampleController@test')->middleware(['auth']);
```

#### Name
Name a route:
```php
Route::get('my-route', 'ExampleController@test')->name('route.index');
```
You can get the full route URL of a named route by calling the `overland_route` helper.
```php
overland_route('route.index'); // https://example.com/wp-json/my-plugin/my-route
```

### Route Params
You can define route params like so:
```php
Route::get('posts/{id}', function($request) {
    return get_post($request['id']);
});
```

