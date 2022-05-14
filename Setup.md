### 1. First migrate table

It is necessary for saving rules on pages

```php

./yii migrate --migrationPath=@vendor/matejch/yii2-page-guide/src/migrations
```

### 2. Add to modules in your web.php

```php
'pageGuide' => [
    'class' => \matejch\pageGuide\PageGuide::class,
]
```

### 3. Add widget on pages you want to use page guide on
By default, it is rendered in place you put widget on


### 4. Additional intro options from intro.js library