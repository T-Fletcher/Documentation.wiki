**NOTE:** Form fields use templates with different levels of hierarchy. A class added with this method may render at different levels per element. Be sure to check the HTML output!

```
function hook_form_alter(&$form, \Drupal\Core\Form\FormStateInterface $form_state, $form_id) {
    // Check if it's a webform if you want
    if (isset($form['#webform_id'])) {
        $form['elements']['myElementName']['#attributes']['class'][] = 'my-class';
    }
}

```

From https://www.generacodice.com/en/articolo/2677393/how-can-i-theme-a-form-element-with-hook-preprocess-form-element#alt6250436

## Looping over form elements correctly

Interestingly, using a PHP loop to iterate over the form elements can add the class to the `#attributes` array, but won't render in the HTML. The element must be apparently called in full, i.e .

```
$form['elements']['textfield']['#attributes']['class'][] = 'DIRECT_CLASS';
```

Rather than:

```
 foreach ($form['elements'] as $item) {
    $item['#attributes']['class'][] = 'LOOP_CLASS';
}
```

A workaround is to use the first loop to iterate over the form elements and store their names in an array, then iterate over _that_ array to call each element in full:

```
$itemList = [];

foreach ($form['elements'] as $item) {
  array_push($itemList, $item['#type']);    
}

foreach ($itemList as $item) {
  $form['elements'][$item]['#attributes']['class'][] = 'DIRECT_CLASS';
}
```