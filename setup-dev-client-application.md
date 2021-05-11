Setting up the client application.

The client application can be found here: [github.com/farin/JCloisterZone-Client](https://github.com/farin/JCloisterZone-Client)

### Requirements:
* yarn
* NodeJS
* VS C++ package


### Steps:
1. Download the git repo
2. run `yarn install`
   1. fix errors.
3. run `yarn run dev`
   1. if application starts 👍 


### Client application use dev engine 
1. Go to %AppData%
   1. open 'Electron/jcz-config.json'
   2. edit:
      1. 'devMode': 'true'
      2. 'enginePath': 'localhost:9000'
2. start local engine: [local engine setup](setup-dev-engine#running-the-engine-on-localhost-for-the-jcloisterzone-client)
3. run `yarn run dev`