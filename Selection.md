You can add a checkbox to allow the user to select one or multiple rows with the **selection** function on the *TableBuilder*.


```php
TableHelper::make(User::class)
 ->columns([
           'name',
           'email',
           //...
 ])
 ->selection(true) //<-- Enables selection
 // ->selection('id') //<-- Enables selection for the id column
 ->register();
```

The **selection** method allows multiple values:

* `null` or `false` - Disables selection
* `true` - Enable selection and select the entire row (as an object)
* `string` - Enable selection and select row value with the specified key (ex.'id' will return an array of id for the selected rows)