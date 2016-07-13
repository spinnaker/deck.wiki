##TOC
* [Style Guide](#style-guide)
* [Naming Conventions](#naming-conventions)
  * [Directories](#directories)
  * [JavaScript File](#javascript-files)
  * [Unit Test Files](#unit-test-files)
  * [HTML Files](#html-files)
* [CSS](#css)
* [Angular Modules Names](#angular-module-names)
* [Webpack Conventions](#webpack-conventions)
  * [Export Angular Module Name](#export-angular-module-name)
  * [Export HTML Files](#export-html-files)
* [ES6](#es6)

##Style Guide
Use <a href="https://github.com/toddmotto/angularjs-styleguide" target="_blank">Todd Motto's Angular Style Guide</a> as a starting point

##Naming Conventions
####Directories
All files that have a close relation should reside in the same file structure. This includes html, js, less/css, and unit test files.

**Example** <br>
We have a module that is responsible for viewing a cluster. This would probably be called the cluster module.  The file structure would look something like this:

<pre>
app/scripts/modules 
├── cluster 
│   ├── cluster.module.js
│   ├── cluster.service.js
│   ├── cluster.service.spec.js
│   ├── clusterToggles.directive.html
│   └── clusterToggles.directive.js

</pre>

####Javascript Files
**[moduleName].[artifactType].js**

Artifact Types:<br>
- controller
- service
- component
- directive (deprecated - favor use of components)
- provider
- values
- constants

**Examples** <br>
pipeline.controller.js <br>
pipeline.service.js <br>
pipelineSelector.component.js <br>
feedback.modal.controller.js (slight deviation from other examples)<br>

####Unit Test Files
Name the tests the same as the file under test and append **.spec.js**

**Example**<br>

File under test: <br>
 `pipeline.controller.js `

Test name: <br>
` pipeline.controller.spec.js`


####HTML Files
**[moduleName].[templateType].html**

Template Types:<br>
- component: if the template is included in a component via `templateUrl`
- include: if the template is used via `ng-include` 
- modal: if the template is used in a modal
- view: if the template is used in a ui-router's `ng-view`

**Examples** <br>
pipeline.component.html <br>
pipeline.modal.html <br>


##Angular Modules Names
The angular module names should loosely follow the file naming rules for the JavaScript files.

**[namespace].[module].[artifactType]**

Namespace:<br>
- spinnaker.core: core Spinnaker code
- spinnaker.aws: AWS-specific code
- spinnaker.gce: GCE-specific code

**Example** <br>
File Name: pipeline.controller.js
```javascript
'use strict';

export.module = angular
  .module('spinnaker.core.pipeline.controller', [])  
  .controller('pipelineController', function() {
     // controller stuff
  })
  .name:
```

***

##CSS
Deck uses LESS to generate CSS. If you need to customize the CSS for a component, create a LESS file with the same name as the component, e.g. `pipeline.component.less`. Favor [BEM](http://getbem.com/) for class names, and restrict the CSS to the component:
```less
@import "../less/imports/commonImports.less";

pipeline {
  display: block;
  background-color: @light_blue_background;
  h3 {
    font-size: 90%;
  }
  .pipeline-stage {
    padding: 10px;
  }
  .pipeline-stage-active {
    font-weight: 600;
  }
}
```

***

##Webpack Conventions
With the introduction of webpack to the deck application we now have 2 module systems in play:

1. The angular module system which is used for Dependency Injection (DI).
1. The CommonsJS style that is used for file system level dependency resolution.

These 2 systems play nicely together as long as you follow a few conventions.

###Export Angular Module Name
Any module that needs to be injected via angular needs to export (CommonsJS style) the name of the module.

File name: **my.service.js**

```javascript
'use strict';

module.exports = angular
  .module('spinnaker.core.my.service', [])
  .factory('myService', function() {
    // service stuff
  })
  .name;   // <-- This returns the name of the module ('my.module.service') for Angular Dependency Injection.
```

We can **require** this CommonsJS style module by its relative path file name as an Angular dependency in another module.

```javascript
'use strict';

module.exports = angular
  .module('my.controller.module', [
    require('./my.service.js')           //<- require by relative file path
  ])
  .controller('myController', function (‘myService’) {  //<- Angular DI
    //controller stuff
  })
  .name;
```

###Export HTML Files
HTML templates can also be required via the CommonsJS.  This is is useful for directives that use `templateUrl`.

**NOTE:**  The require statements needs to be outside the angular module declaration to ensure that the template is added to the the Angular `$templateCache`.

```javascript
'use strict'

module.exports = angular
  .module('spinnaker.aws.my.module.name', [])
  .directive('myDirective', function() {
    return {
       templateUrl: require('../../pathTo.html')
    }
  })
  .name;
```

##ES6

Webpack runs all the JavaScript files through the <a href="https://babeljs.io/" target="_blank">Babel JS</a> transpiler.  

This allows the use of ES6/ES2015 features until browsers obtain feature parity.  
However, because Babel was introduced to the project after about a year of development (July 2015) there is limited use in the source code.  

ES6 features we like:
* `let`: for block scoped variables
* `const`: for constant variables
* arrow functions
* object destructuring, e.g. `let [match] = collection.filter(x => x.id === id);`
* spread/rest operators
* default params for functions
* string templates for multi-line strings or simple substitutions