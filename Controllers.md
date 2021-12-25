## Creating a Controller
Inside the Controllers directory, create a new file with the name following the psr-4 standard and create a class that extends `Overland\Core\Controller`. For example, `YourController.php` might look like this:

```php
namespace Overland\App\Controllers;

use Overland\Core\Controller;

class YourController extends Controller
{
    public function yourMethod()
    {
        // Stuff!!
    }
}

```

Then in your `routes.php` file:

```php
Route::get('your-path', 'YourContoller@myourMethod');
```

## Authorization
The base controller class provides an `authorize` method which calls WordPress' [current_user_can](https://developer.wordpress.org/reference/functions/current_user_can/) and stops execution and returns a 403 forbidden response if it returns false.

Here's an example:

```php
$this->authorize('manage_options');
```
If the authenticated user does not have the `manage_options` capability, the user will get a 403 response. To see how to implement authentication [see the authentication docs](https://github.com/isaacdew/overland/wiki/Authentication).

## Validation
The base controller class has an `validate` method that accepts an array of input data and array of rules. The method uses WordPress' [rest_validate_value_from_schema](https://developer.wordpress.org/reference/functions/rest_validate_value_from_schema/) function under the hood so the validation rules array must follow the requirements of that function.

Here's an example:
```php
$valid = $this->validate($request->get_params(), [
    'test' => [
         'required' => true,
             'type' => 'integer'
         ]
    ]);

```

The method returns validated params. It will ignore anything in the input array that does not have a rule. If validation fails, execution will be stopped and an array of validation errors will be output.
