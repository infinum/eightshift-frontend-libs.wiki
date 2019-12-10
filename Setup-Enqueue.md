To be able to use blocks, you also need to enqueue style and scripts in your project. Gutenberg uses 2 new hooks for assets registration: `enqueue_block_editor_assets` and `enqueue_block_assets`.

`Class-enqueue.php` already incorporates all the registration hooks that you would need. All you need to provide are four methods in your project.

The best way would be to create a new class in your project and extend `class-enqueue.php`.

Keep in mind that `get_project_manifest` methods expect manifest.json file form Webpack build. If your project doesn't use it, you can check [this lib](https://www.npmjs.com/package/webpack-manifest-plugin) for more details.

`Class-Enqueue.php` is located [here](https://github.com/infinum/eightshift-blocks/blob/develop/src/class-enqueue.php) where you can find all methods that you can extend in your project.

Implementation details can be found [here](https://github.com/infinum/eightshift-blocks/blob/develop/blocks/class-enqueue.php).

```php
  /**
   * Get project name used in enqueue methods for scripts and styles.
   *
   * @return string
   *
   * @since 1.0.0
   */
  protected function get_project_name() : string {
    return 'project_name';
  }
```

```php
  /**
   * Get project version used in enqueue methods for scripts and styles.
   *
   * @return string
   *
   * @since 1.0.0
   */
  protected function get_project_version() : string {
    return 'project_version';
  }
```


```php
  /**
   * Method to provide projects manifest array.
   * Using this manifest you are able to provide project specific implementation of assets locations.
   *
   * @return array
   *
   * @since 1.0.0
   */
  public function get_project_manifest() : array {
    return [Manifest data];
  }
```