# How to Add Typings Manually in a Project

In this project the library "youtube-api-search" had no typings available from NPM:

To add typings manually , create a file called "globals.d.ts":

> We could define each module in its own .d.ts file with top-level export declarations, but it’s more convenient to write them as one larger .d.ts file - [TypeScript Documentation](https://www.typescriptlang.org/docs/handbook/modules.html#ambient-modules)