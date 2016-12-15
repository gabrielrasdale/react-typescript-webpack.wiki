# Welcome to the react-typescript-webpack wiki!

This Wiki is written by a developer who is new to Webpack, React and TypeScript, and so is aimed at developers within the same level.

## Webpack
This project uses the global([CLI](https://webpack.github.io/docs/cli.html)) install of webpack, I made no conscious decision on this it's just the way it turned out.

### Configuration
As the project is using the global install of webpack, the [CLI Config](https://webpack.github.io/docs/configuration.html) option applies, it looks like this:
```
module.exports = {
    entry: [
    "./src/index.tsx"
  ],
    output: {
    path: __dirname + "/build/",
    publicPath: "/build/",
    filename: "app.js"
  },
    resolve: {
    extensions: ["", ".ts", ".tsx", ".js"]
  },
   module: {
    loaders: [
        {
          test: /\.tsx?$/,
          loaders: ['ts-loader'],
          exclude: /node_modules/
        }
      ]
  },
}
```

On a very, very basic level of understanding this is what happens when you run webpack on this project:

     1. Bundles all the TypeScript files into one file called app.js which has been transpiled to es5.
     2. Sets the entry point for the appliction.

The [ts-loader](https://www.npmjs.com/package/ts-loader) is what transpiles the TypeScript code to es5. It uses the        same config as the TypeScript compiler, the tsconfig.json file:
```
{
    "compilerOptions":{
        "target": "es5",
        "jsx":"react",
        "moduleResolution":"classic",
        "sourceMap" : true
    }
}
```





