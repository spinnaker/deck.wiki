##Style Guide
Use [Todd Mottos Angular Style Guide](https://github.com/toddmotto/angularjs-styleguide#angular-wrapper-references) as a starting point

##Webpack Conventions
With the introduction of webpack to the deck application we now have 2 module systems in play:

1. The angular module system which is used for Dependency Injection(DI).
1. The CommonsJS style that is used for file system level dependency resolution.

These 2 systems play nicely together as long as you follow a few conventions.

###Export Angular Module Name
Any module that needs to be injected via angular needs to export (CommonsJS style) the name of the module.

File name: **my.service.js**

```javascript
'use strict';

module.exports = angular
  .module('my.module.service', [])
  .factory('myService', function() {
    // service stuff
  })
  .name;   // <-- This returns the name of the module ('my.module.service') for Angular Dependency Injection.
```

We can **require** this CommonsJS style module by it’s relative path file name as an Angular dependency in another module.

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

