Access index and form for creation of rules with 

```php 
{key_of_module_you_use_in_web.php}/page-guide/index
```

### 1. Create new set of rules

Insert url on your yii web page into first input

Press button go to page that opens url in new window

From this window drag and drop elements you want to use into previous window

You can also set it by hand, just add step number, element id and text

check image of page guide form
![guide form](https://github.com/Matej-ch/yii2-page-guide/blob/master/readme/Create%20page%20guide.png)

### 2. Add widget to the page you want to use it on

When you are in creator mode, every draggable element is highlighted with blue dashed border

By default, in creator mode all visible input elements on page are set as draggable, and if form is detected on page

also, all elements with form-group class are set.

------

With widget option _**'selectors'**_ (array), you can set multiple class names or ids or other valid _css selectors_

for picking draggable elements in creator mode.

```php 
<?= \matejch\pageGuide\widget\PageAssist::widget(['selectors' => ['.guide','#selectable_id']]) ?>

```


Here is example how it looks, when rules are set and user can display guide/assistant
![guide](https://github.com/Matej-ch/yii2-page-guide/blob/master/readme/Contact%20with%20guide.png)
