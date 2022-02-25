```
function hook_form_alter(&$form, \Drupal\Core\Form\FormStateInterface $form_state, $form_id) {
    // Check if it's a webform if you want
    if (isset($form['#webform_id'])) {
        $form['elements']['textfield']['#attributes']['class'][] = 'my-class';
    }
}

```

From https://www.generacodice.com/en/articolo/2677393/how-can-i-theme-a-form-element-with-hook-preprocess-form-element#alt6250436