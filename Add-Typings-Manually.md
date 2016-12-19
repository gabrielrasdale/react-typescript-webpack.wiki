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







