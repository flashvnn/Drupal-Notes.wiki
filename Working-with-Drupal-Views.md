## Add custom relationship

```php
/**
 * Implements hook_views_query_alter().
 */
function fc_additional_field_views_query_alter(&$view, &$query) {
  if ($view->name == 'tank_activities') {
    $join = new views_join();
    $join->table = 'fc_additional_fields';
    $join->field = 'field_id';
    $join->left_table = 'fc_transaction';
    $join->left_field = 'field_id';
    $join->type = 'LEFT';

    $query->add_relationship('fc_additional_field', $join, 'fc_transaction');
  }
}
```