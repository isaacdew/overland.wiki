### Creating a Route
Inside of the `routes.php` file simply register your route using the Facade:
```php
Route::get('my-path', function() {
    // route code
});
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