Tambahkan kode berikut pada model:

```php
use Illuminate\Database\Eloquent\Builder;

protected static function boot()
    {
        parent::boot();

        // Order by name ASC
        static::addGlobalScope('order', function (Builder $builder) {
            $builder->limit(30) // set limit jika diperlukan 
            ->orderBy('field1', 'asc')
            ->orderBy('field2', 'asc')
            ->orderBy('field3', 'asc')
            ->orderBy('rek4', 'asc');
        });
    }
`