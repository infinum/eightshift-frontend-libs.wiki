Locate and return template part with passed attributes for a block.

Helper is located [here](https://github.com/infinum/eightshift-blocks/blob/develop/src/class-block-view-helper.php).

Usage:

```php
use Eightshift_Blocks\Helpers\Block_View_Helper;

Block_View_Helper::render_block_view(
  '/components/paragraph/paragraph.php',
  [
    'blockClass' => $attributes['blockClass'] ?? '',
    'content' => $attributes['content'] ?? '',
    'styleAlign' => $attributes['styleAlign'] ?? '',
    'styleColor' => $attributes['styleColor'] ?? '',
  ]
);
```