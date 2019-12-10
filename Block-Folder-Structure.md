In order for lib to work and register blocks dynamically, block folder structure and naming have to be followed.

Your block structure should look like this:

```
|____block-name
| |____assets
| | |____index.js
| |____components
| | |____block-name-options.js
| | |____block-name-editor.js
| | |____block-name-toolbars.js
| |____view
| |____block-name.js
| |____block-name.php
| |____block-name-editor.scss
| |____block-name-style.scss
| |____manifest.json
```

For example check [here](https://github.com/infinum/eightshift-blocks/tree/develop/example).

### assets
The assets folder is optional. It should contain all custom JavaScript code that must be applied to the block, like a carousel or any other block. For example, if this block is a carousel, you will add some javascript lib that loads the carousel on the frontend.

### index.js
An index file is automatically registered in Webpack. We recommend using [Webpack dynamic imports](https://medium.com/front-end-weekly/webpack-and-dynamic-imports-doing-it-right-72549ff49234) for optimized loading of JavaScript.

### components
Components Folder holds three files `block-name-options.js`, `block-name-editor.js` and `block-name-toolbars.js`. Each of these files represents a part of the Gutenberg block that is used in the editor. We have separated options, editor and toolbars in separate components for the sake of readability and reusing components in different projects.

### block-name-options.js
JavaScript component holds the edit functionality of the block that is displayed in the sidebar. This part holds all the options part of the block.

### block-name-editor.js
JavaScript component holds the edit functionality of the block that is displayed in the main editor part.

### block-name-toolbars.js
JavaScript component holds the edit functionality of the block that is displayed in the toolbar. This part holds all toolbar part of the block.

### View
The view folder is also optional. If your frontend part of the block is complicated and you want to break down one significant component into smaller pieces, you will add this component in this folder. The naming of the files in the folder doesn't need to follow any convection, but it has to be logical. You need to know what this component is from its name.

### block-name.js
This file is `edit` callback component used in WordPress `registerBlockType` method.
We are not using the `save` callback component because this lib is used to create dynamic blocks.

### block-name.php
View.php is the frontend part of your dynamic block. This file has all the attributes inside the `$attributes` variable for you to use. The data comes from the block comments in the database. Also, it has some additional attributes that are shared across all blocks. Due to consistency and maintainability, class naming must be the same in the javascript and PHP part also classes order and HTML structure.

### block-name-editor.php
Holds only the editor styling for the component. You are using this file to override `block-name-style.php` styles in the editor. In 90% of cases, you will not need to write any overrides here. But if you are using any columns layout like a grid, flex, etc., you will need to add some corrections.

Corrections in the columns layout are necessary because Gutenberg adds its additional HTML and you can't change it.


### block-name-style.php
Holds all the frontend and editor styling for the component. Each block has `blockClass` attribute that returns block name with block prefix, for example: `.block-intro.` You can/must use this naming convention when stying your block. Just like any other SCSS components, the Gutenberg block must also be standalone and easy to copy to a different project. All global variables must be defined in the map on the top.

### manifest.json
This file contains all the configuration required for a block to work.
It's used in WordPress `registerBlockType` method to register a block.