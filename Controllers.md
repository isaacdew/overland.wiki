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

The method returns validated params. It will ignore anything in the input array that does not have a rule.
