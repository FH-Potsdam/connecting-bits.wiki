###### Quick link: [jsDoc code documentation](http://fh-potsdam.github.io/connecting-bits) 
[![Javascript documentation](http://fh-potsdam.github.io/connecting-bits/badge.svg?build=123)](http://fh-potsdam.github.io/connecting-bits/source.html)

# The code behind connecting-bits
This project's software is entirely written in javascript and runs on [Node.js](https://nodejs.org/en/). The code written is meant to control the boxes's hardware components, to connect [them](https://github.com/FH-Potsdam/connecting-bits#the-boxes) together and to orchestrate the actions they perform.

The major tools used consist of:
- [**Johnny-Five**](http://johnny-five.io/): Provides a javascript API to control the hardware components
- [**Shiftr**](https://shiftr.io/): To manage the communication between boxes
- [**Microsoft Speech API**](https://azure.microsoft.com/en-us/marketplace/partners/speechapis/speechapis/): In order to convert audio input into text
- [**Google Translate API**](https://cloud.google.com/translate/docs): To translate the converted audio texts into different languages 

## The build process
We used a build process to benefit of some advantages when writing code and to optimize our workflow. To define and manage our build tasks we use [Gulp.js](http://gulpjs.com/). In our gulpfile (the configuration file) you can find the following tasks:
- **clean-js**: To remove the destination folder before each build operation (using [gulp-rimraf](https://www.npmjs.com/package/gulp-rimraf)
- **babel**: To compile ECMAScript 2015 and ECMAScript 2016 javascript info ECMAScript5 javascript (using [babel](https://babeljs.io/))
- **serve**: To reload the node server on crashes and file changes (using [nodemon](http://nodemon.io/))
- **lint-js**: To lint the javascript file and ensure code consistency (using [ESLint](http://eslint.org/))
- **document-js**: To generate a code documentation (using [ESDoc](https://esdoc.org/))
- **geploy-esdoc**: To deploy the code documentation to the [Github Pages](http://fh-potsdam.github.io/connecting-bits) (using [gh-pages-deploy](https://www.npmjs.com/package/gh-pages-deploy))

## The code structure
The code is organized in way that separates concerns and that keeps components as simple as possible:
```shell
├── components
│   ├── box
│   ├── infrared
│   ├── light
│   ├── microphone
│   ├── motor
│   ├── speaker
│   └── translator
├── constants
├── index.js # All starts here
└── utils
    ├── boardsUtil.js
    ├── clientsUtil.js
    └── logUtil.js
```
### [_BoardChain_ class](http://fh-potsdam.github.io/connecting-bits/class/js/index.js~BoardsChain.html) - index.js
- Loads and extends the config
-- **boardName:** Any name used to identify your photon board
-- **id:** Decive id to be found in the [particle.io build service](https://build.particle.io/build)
-- **token:** Token of your [particle.io](http://particle.io) account
-- **shiftr.usr:** The project's shiftr username
-- **shiftr.psw:** The project's shiftr password
- Initializes all Box instances with the relevant config
- Grabs the master Box and calls [_startTheShow()_](http://fh-potsdam.github.io/connecting-bits/class/js/components/box/index.js~Box.html#instance-method-startTheShow)

### [_Box_ class](http://fh-potsdam.github.io/connecting-bits/class/js/index.js~Box.html) - components/box/index.js
- …

@miduku and @Ourelius, please help me by documenting the parts you wrote 