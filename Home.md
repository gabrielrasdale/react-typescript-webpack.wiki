# Welcome to the react-typescript-webpack wiki!

This Wiki is written by a developer who is new to Webpack, React and TypeScript, and so is aimed at developers within the same level.

## Webpack
This project uses the global([CLI](https://webpack.github.io/docs/cli.html)) install of webpack, I made no conscious decision on this it's just the way it turned out.

### Configuration
As the project is using the global install of webpack, the [CLI Config](https://webpack.github.io/docs/configuration.html) option applies, the webpack.config.js file looks like this:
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

As you can see the target here is set to es5, this can be set to whatever version of JavaScript you need to transpile to.

The entry point is used to set the function first executed when the app.js file loads in a browser, in this case it is set to "./src/index.tsx" in the webpack.config.js file, theTypeScript file looks like this:
```
class App extends React.Component<AppProps,AppState> {
    constructor(props){
        super(props);

        this.state = {videos: [],selectedVideo: null};

        this.videoSearch('surfboards');
    }

    videoSearch(term){
            YTSearch({key: API_KEY, term: term},
                (videos) => {
                    this.setState({videos: videos, selectedVideo: videos[0]})
                }
            );

    }

    render(){
    const videoSearch = _.debounce((term)=> {this.videoSearch(term)},300)

    return ( 
    <div>
        <SearchBar onSearchTermChange={videoSearch} />
        <VideoDetail video={this.state.selectedVideo}/>
        <VideoList onVideoSelect={selectedVideo => this.setState({videos:this.state.videos, selectedVideo})} videos={this.state.videos} />
    </div>
    );
    }
}

ReactDOM.render(<App />,document.querySelector('.container'));
```

When transpiled it looks like this within the app.js:
```
/* 1 */
/***/ function(module, exports, __webpack_require__) {

	"use strict";
	var __extends = (this && this.__extends) || function (d, b) {
	    for (var p in b) if (b.hasOwnProperty(p)) d[p] = b[p];
	    function __() { this.constructor = d; }
	    d.prototype = b === null ? Object.create(b) : (__.prototype = b.prototype, new __());
	};
	var _ = __webpack_require__(2);
	var React = __webpack_require__(4);
	var ReactDOM = __webpack_require__(35);
	var search_bar_1 = __webpack_require__(181);
	var YTSearch = __webpack_require__(182);
	var video_list_1 = __webpack_require__(196);
	var video_detail_1 = __webpack_require__(198);
	var api_key_1 = __webpack_require__(199);
	;
	;
	var App = (function (_super) {
	    __extends(App, _super);
	    function App(props) {
	        var _this = _super.call(this, props) || this;
	        _this.state = { videos: [], selectedVideo: null };
	        _this.videoSearch('surfboards');
	        return _this;
	    }
	    App.prototype.videoSearch = function (term) {
	        var _this = this;
	        YTSearch({ key: api_key_1.API_KEY, term: term }, function (videos) {
	            _this.setState({ videos: videos, selectedVideo: videos[0] });
	        });
	    };
	    App.prototype.render = function () {
	        var _this = this;
	        var videoSearch = _.debounce(function (term) { _this.videoSearch(term); }, 300);
	        return (React.createElement("div", null,
	            React.createElement(search_bar_1.default, { onSearchTermChange: videoSearch }),
	            React.createElement(video_detail_1.default, { video: this.state.selectedVideo }),
	            React.createElement(video_list_1.default, { onVideoSelect: function (selectedVideo) { return _this.setState({ videos: _this.state.videos, selectedVideo: selectedVideo }); }, videos: this.state.videos })));
	    };
	    return App;
	}(React.Component));
	ReactDOM.render(React.createElement(App, null), document.querySelector('.container'));


/***/ }
```

## Summary

Webpack(configured globally) will bundle the the TypeScript, ts-loader will transpile the TypeScript to es5 and set the entry point for the application.



# [NEXT - TypeScript Typings>](https://github.com/gabrielrasdale/react-typescript-webpack/wiki/Install-React-and-React-DOM-with-Typings)
