**Old Architecture**
![old architecture](https://user-images.githubusercontent.com/12874317/63382306-46d97580-c34f-11e9-9eb2-5c8f63312a0f.PNG)

**New Architecture**
![new-architecture](https://user-images.githubusercontent.com/12874317/63382312-4b059300-c34f-11e9-88c1-b5c92edefcd7.PNG)

Example:
The frameworks shown in the page, all those 5 frameworks information are coming from CoreTS CLI. In the client you send commands to the extension, then in the extension it receives the command and maps to a function. In the function, it sends the CLI executable the get framework command and receives response from the CLI executable. Then the extension sends the response to the client. In the client app.tsx, it listens messages from the extension and updates the Redux store. Once Redux store updates, the UI gets re-render and show the 5 frameworks.

## How the client and extension communicate

The client receives the webview API by via the function [acquireVsCodeApi()](https://code.visualstudio.com/api/extension-guides/webview), which is then stored in the application state (Redux store). The application state can be brought into any component in the client, thus providing access to the webview API which is used to communicate with the extension.

Sending/receiving information between the client and extension happens through the webview API. A message is sent from the client to the extension with `vscode.postMessage({…})` and messages from the extension is received in the client in `App.tsx`. A listener for the vscode API is implemented there and is initialized one time in the client. There are currently no defined types for the interface between the client and extension – this should be a future backlog item.

In the development environment (running the app in the browser), the Visual Studio Code extension is not available for the client to interact with. The communication is mocked using the `mockVsCodeAPI.ts`, which uses the native `window.postMessage({})` command to send messages to the application. 

## How extension call CoreTS CLI [(link to the code)](https://github.com/microsoft/WebTemplateStudio/pull/916)
To utilize the CoreTS CLI, 
1. build the CLI executable from the CoreTS source code, which is the GitHub submodule code, and store the executable in to the folder src/extension/corets-cli.
2. use a child_process to start the CLI executable.
3. send commands to the CLI and get reponses.

### How to spawn a process to run the cli
`const process = spawn(cliPath, [], {  cwd: cliWorkingDirectory }); `

`// writable stream   `  
                               
`this._processCli.stdin.write(syncCommand);`

`// readable stream `
                                
`process.stdout.on("data", (data) => {console.log(data);}) `

There are 6 commands available in the CLI:
1. sync command
2. get frameworks command
3. get pages command
4. generate: it generates templates based on the project type, pages, front-end and back-end frameworks selected.
5. get features: it returns available Azure services based on the front-end and back-end frameworks (not used in WebTS)
6. get project types: currently we only support 1 project type, it is FullStack (not used in WebTS)
