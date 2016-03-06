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
- **babel**: To compile ECMAScript 2015 and ECMAScript 2016 javascript into ECMAScript5 javascript (using [babel](https://babeljs.io/))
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

## Orchestration
### Initialization
In order to connect the boxes together and to manage at what time which action is to be performed, each Box has been assigned a class that manages itself independently. In other words, for each box there is one instance of the box class with as only difference a configuration object containing a name, a reference to its direct siblings, the relevant mqtt and j5 ids. These unique informations are defined and designated from outside once and after that, every boards can work independently, without being managed from outside.

### Using promises to perform synchronous and asynchronous actions
As any action of the box may precede and/or succeed another one and because its duration cannot always be known,  all major functions are written to use es2015 promises. Using promises offers a flexible way to orchestrate operations while keeping them logically traceable and understandable. On top of it, they allow an adaptive reaction on failures and an easy handling of errors.

### Boxes _Independence_ 
Because this installation should work a whole day without necessitating the external control of a human, the boxes were made totally independent. As every box is built and works the same way, any of them can [start the show](http://fh-potsdam.github.io/connecting-bits/class/js/components/box/index.js~Box.html#instance-method-startTheShow). As the chain starts, all boxes know what to do and when to stop. 

The communication between one box and the other is done using mqtt. For instance, when a Box is about to speak, it will first send an mqtt event to the topics its next sibling box is subscribed. Then, this second will lift up to show that it's listening and it will send back another event called "ready to listen" which will cause the first box to speak further. 

## The classes
### [_BoardChain_ class](http://fh-potsdam.github.io/connecting-bits/class/js/index.js~BoardsChain.html) - index.js
- Loads and extends the config
  - **boardName:** Any name used to identify your photon board
  - **id:** Decive id to be found in the [particle.io build service](https://build.particle.io/build)
  - **token:** Token of your [particle.io](http://particle.io) account
  - **shiftr.usr:** The project's shiftr username
  - **shiftr.psw:** The project's shiftr password
- Initializes all Box instances with the relevant config
- Grabs the master Box and calls [_startTheShow()_](http://fh-potsdam.github.io/connecting-bits/class/js/components/box/index.js~Box.html#instance-method-startTheShow)

### [_Box_ class](http://fh-potsdam.github.io/connecting-bits/class/js/components/box/index.js~Box.html) - components/box/index.js
- Connects other components (motors, leds, translator, etc.) together
- Orchestrates the box's actions
- Works independently from whether it is a master or not (will be defined when initialized)
- Sends/receives shiftr events to/from sibling boxes

### [_Infrared_ class](http://fh-potsdam.github.io/connecting-bits/class/js/components/infrared/index.js~Infrared.html) - components/infrared/index.js
- Has a method to start detecting presence: [detectPresence()](http://fh-potsdam.github.io/connecting-bits/class/js/components/infrared/index.js~Infrared.html#instance-method-detectPresence) that returns a promise which resolves after a long presence is detected (Presence detected at start AND after x amount of time) 

### [__Light__ class](http://fh-potsdam.github.io/connecting-bits/class/js/components/light/index.js~Light.html) - components/light/index.js
- Makes one box's LEDs to start or stop blinking

### [__Microphone__ class](http://fh-potsdam.github.io/connecting-bits/class/js/components/microphone/index.js~Microphone.html) - components/microphone/index.js
- Has a method [startRecording()](http://fh-potsdam.github.io/connecting-bits/class/js/components/microphone/index.js~Microphone.html#instance-method-startRecording) which records the user voice and temporary saves it as an audio file.
- Creates a json report of the recordings for later use

### [__Record__ class](http://fh-potsdam.github.io/connecting-bits/class/js/components/microphone/records.js~Record.html) - components/microphone/records.js
- Accesses the microphone input and saves an audio file

### [__Report__ class](http://fh-potsdam.github.io/connecting-bits/class/js/components/microphone/reports.js~Report.html) - components/microphone/reports.js
- Create an audio report (json)

### [__SpeechToText__ class](http://fh-potsdam.github.io/connecting-bits/class/js/components/microphone/speechtotext.js~SpeechToText.html) - components/microphone/speechtotext.js
- Sends to audio report and record to the [speech API](http://www.bing.com/dev/speech) of bing and save the converted text in a text file

### [__Motor__ class](http://fh-potsdam.github.io/connecting-bits/class/js/components/motor/index.js~Motor.html) - components/motor/index.js
- Moves one box's motors to a certain position: 
  - Looking straight
  - Looking up
  - Standing
  - Lying (sitting)

### [__Speaker__ class](http://fh-potsdam.github.io/connecting-bits/class/js/components/speaker/index.js~Speaker.html) - components/speaker/index.js
- Uses the integrated Mac __say__ command to speak out loud:
  - The rules
  - The converted text
  - The recording error message

### [__Translate__ class](http://fh-potsdam.github.io/connecting-bits/class/js/components/translator/index.js~Translate.html) - components/translator/index.js
- Uses the google translate API to convert the converted text into another language  

## Utilities

### [__BoardsUtil__ class](http://fh-potsdam.github.io/connecting-bits/class/js/utils/boardsUtil.js~BoardsUtil.html) - utils/boardsUtil.js
- Helper to initialize Johnny Five board instances

### [__ClientsUtil__ class](http://fh-potsdam.github.io/connecting-bits/class/js/utils/clientsUtil.js~ClientsUtil.html) - utils/clientsUtil.js
- Helper to initialize Shiftr client instances

### [__LogUtil__ class](http://fh-potsdam.github.io/connecting-bits/class/js/utils/logUtil.js~LogUtil.html) - utils/logUtil.js
- Nicely formatted color coded logs for node (home built with [chalk](https://www.npmjs.com/package/chalk)) 