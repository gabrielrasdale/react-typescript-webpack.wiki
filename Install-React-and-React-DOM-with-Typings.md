# Long story short...

When using external libraries like NPM packages, TypeScript requies the definitions for the library. In the past this was a painful process, since TypeScript 2.0([More info...](https://blogs.msdn.microsoft.com/typescript/2016/06/15/the-future-of-declaration-files/)) this is now managed by NPM. In order to install the libraries we require to use React, enter the following at the command prompt:

npm install --save react 
npm install --save react-dom

If the project was developed using es5,es6..., this is all we would need.

However TypeScript requires the typings, again use NPM to install:

npm install --save @types/react
npm install --save @types/react-dom


## Not all Libraries Have Typings

If a library you are using does not have typings on NPM, these will need to be added manually. Click the link below to see how typings can be added:

[Add Typings Manually >](https://github.com/gabrielrasdale/react-typescript-webpack/wiki/Add-Typings-Manually)



