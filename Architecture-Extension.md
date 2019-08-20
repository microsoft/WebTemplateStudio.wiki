**Old Architecture**
![old architecture](https://user-images.githubusercontent.com/12874317/63382306-46d97580-c34f-11e9-9eb2-5c8f63312a0f.PNG)

**New Architecture**
![new-architecture](https://user-images.githubusercontent.com/12874317/63382312-4b059300-c34f-11e9-88c1-b5c92edefcd7.PNG)

Example:
The frameworks shown in the page, all those 5 frameworks information are coming from CoreTS CLI. In the client you send commands to the extension, then in the extension it receives the command and maps to a function. In the function, it sends the CLI executable the get framework command and receives response from the CLI executable. Then the extension sends the response to the client. In the client app.tsx, it listens messages from the extension and updates the Redux store. Once Redux store updates, the UI gets re-render and show the 5 frameworks.

## How the client communicates with the extension
The client receives the webview API by using the helper function [acquireVsCodeApi()](https://code.visualstudio.com/api/extension-guides/webview), which is then stored in the application state (Redux store). The application state can be brought into any component in the client, thus providing access to the webview API which is used to communicate with the extension.
All of the source code for the client side is in src/client/src.

## How extension call CoreTS CLI [(link to the code)](https://github.com/microsoft/WebTemplateStudio/pull/916)
To utilize the CoreTS CLI, 
1. build the CLI executable from the CoreTS source code, which is the GitHub submodule code, and store the executable in to the folder src/extension/corets-cli.
2. use a child_process to start the CLI executable.
3. send commands to the CLI and get reponses.

There are 6 commands available in the CLI:
1. sync command
2. get frameworks command
3. get pages command
4. generate: it generates templates based on the project type, pages, front-end and back-end frameworks selected.
5. get features: it returns available Azure services based on the front-end and back-end frameworks (not used in WebTS)
6. get project types: currently we only support 1 project type, it is FullStack (not used in WebTS)

## The extension
### connecting Extension/Controller/Receiver
Sending/receiving information between the client and controller happens primarily through the Webview API. When a message is sent from the client to the extension (vscode.postMessage({…})), messages from the extension must be received in App.tsx. A listener for the vscode API is implemented there and can only be initialized one time in the client.
The switch case is large and verbose. To reduce the complexity of the App.tsx component, this controller should be refactored, perhaps in the same way as it is done in the extension currently.
There are also no defined types for the interface between the client and extension – this should be a future backlog item.
Again, the vscode API is accessible via the application state. It is acquired only once during application startup, and the same instance is brought into multiple components in order to send commands to the extension.
In the development environment, the extension is often not available for the client to interact with (running in chrome with no extension backend). The messages from the extension can be mocked using the mockVsCodeAPI file, which uses the native window.postMessage({}) command to send messages to the application. In production, this data will not be used.
[More documentation](https://code.visualstudio.com/api/extension-guides/webview)