# How to Add Typings Manually in a Project

In this project the library "youtube-api-search" had no typings available from NPM:

To add typings manually , create a file called "globals.d.ts":

> "We could define each module in its own .d.ts file with top-level export declarations, but it’s more convenient to write them as one larger .d.ts file" - [TypeScript Documentation](https://www.typescriptlang.org/docs/handbook/modules.html#ambient-modules)

We need to add a definition for the "youtube-api-search" module

> "To do so, we use a construct similar to ambient namespaces, but we use the module keyword and the quoted name of the module which will be available to a later import" - [TypeScript Documentation](https://www.typescriptlang.org/docs/handbook/modules.html#ambient-modules)

```
declare module "youtube-api-search" {

    interface options {key:string, term:string}
    interface callback {(data)}
    interface YTSearch  {(options:options,callback:callback)}

    var YTSearch: YTSearch;
    export = YTSearch;
}
```

This definition covers the "youtube-api-search" module:
```
var axios = require('axios');

var ROOT_URL = 'https://www.googleapis.com/youtube/v3/search';

module.exports = function (options, callback) {
  if (!options.key) {
    throw new Error('Youtube Search expected key, received undefined');
  }

  var params = {
    part: 'snippet',
    key: options.key,
    q: options.term,
    type: 'video'
  };

  axios.get(ROOT_URL, { params: params })
    .then(function(response) {
      if (callback) { callback(response.data.items); }
    })
    .catch(function(error) {
      console.error(error);
    });
};

```

We keep the same [export syntax](https://www.typescriptlang.org/docs/handbook/modules.html#export--and-import--require) in the definition as the module itself



