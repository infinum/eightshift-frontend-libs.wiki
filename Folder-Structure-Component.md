Component naming and folder structure are not strict as in block case, but we would like it to look like a block structure and have consistency in a project.

Your component structure should like this:
```
|____component-name
| |____components
| | |____component-name-options.js
| | |____component-name-editor.js
| | |____component-name-toolbars.js
| |____component-name.php
| |____component-name-editor.scss
| |____component-name-style.scss
```
For example check [here](https://github.com/infinum/eightshift-blocks/tree/develop/blocks/components/heading).

### components
This folder contains all components that are used in the component.

### component-name-options.js
JavaScript component for handling component options.

### component-name-editor.js
JavaScript component for handling component editor.

### component-name-toolbars.js
JavaScript component for handling component toolbars.

### component-name.php
This file contains the frontend part of the component used in your project when the page reloads.

### component-name-editor.scss
This file only contains the editor styles for the component.

### component-name-style.scss
This file contains the editor and the frontend styles for the component.