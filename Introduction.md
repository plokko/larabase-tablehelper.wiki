**Laravel TableHelper** is a Laravel/Inertiajs table helper, based on `spatie/laravel-query-builder`, that helps you easly make interactive AJAX table (
filterable, sortable, etc.).

## Requirements
This package requires

- Laravel >= 8.0
- inertiajs >= 1.0
- Vue 3


## How to install
Install with Composer:
```bash
composer require plokko/larabase-tablehelper
```


## Basic usage
In your controller define a new table by specifying the table or query and  columns
```php
use Plokko\LaravelTableHelper\Facades\TableHelper;
use Plokko\LaravelTableHelper\Columns\FieldColumn;

class UserController extends Controller
{

    public function index()
    {
        // Just a sample query, add all your filters and
        // query that you want to always be present.
        $q = User::with([
            'roles:name',
        ]);

        TableHelper::make($q)
            ->columns([
                'id',// declare columns as string
                //new FieldColumn(name: 'id'), // or with  explicit syntax
                new FieldColumn(name: 'name'),
                new FieldColumn(name: 'email', type: 'email'),
            ])
        // Register the table in the page (as default table, no name)
            ->register();

        // You can add multiple table instances in a page,
        // with different names
        TableHelper::make(Role::class)
            ->columns([
                'id',// declare columns as string
                new FieldColumn(name: 'name'),
            ])
        // Register the table in the page with a name
            ->register('roles');


        // There is no need to pass the table to the view
        return Inertia::render('User/Index', []);
    }
}
```
In your view

```vue
<template>
    <v-container fluid>
        <Head title="User index" />
        <!--- add it to your page -->
        <DataTable ></DataTable>
        <!--- You can add named table by specifying name argument  -->
        <DataTable name="roles"></DataTable>
    </v-container>
</template>
<script>
import DataTable from '@/../../vendor/plokko/larabase-tablehelper/assets/js/DataTable.vue';

export default {
    components: {
        DataTable,
    },
    props: {
       // no need to specify props for table
    }
}
</script>
```