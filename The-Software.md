# The code behind connecting-bits
This project's software is entirely written in javascript and runs on [Node.js](https://nodejs.org/en/). The code written is meant to control the boxes's hardware components, to connect [them](https://github.com/FH-Potsdam/connecting-bits#the-boxes) together and to orchestrate the actions they perform.

The major tools used consist of:
- [**Johnny-Five**](http://johnny-five.io/): Provides a javascript API to control the hardware components
- [**Shiftr**](https://shiftr.io/): To manage the communication between boxes
- [**Microsoft Speech API**](https://azure.microsoft.com/en-us/marketplace/partners/speechapis/speechapis/): In order to convert audio input into text
- [**Google Translate API**](https://cloud.google.com/translate/docs): To translate the converted audio texts into different languages 

## The build process
To be executed, the code does not run in a web browser but on a Node.js server. …to be continued

@miduku and @Ourelius, please help me by documenting the parts you wrote 