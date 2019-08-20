![architecture](https://user-images.githubusercontent.com/12874317/63375639-0672fb00-c341-11e9-8893-b79ac1c8a42b.PNG)

## How the client communicates with the extension
The client receives the webview API by using the helper function [acquireVsCodeApi()](https://code.visualstudio.com/api/extension-guides/webview), which is then stored in the application state (Redux store). The application state can be brought into any component in the client, thus providing access to the webview API which is used to communicate with the extension.
All of the source code for the client side is in src/client/src.

## The extension
### connecting Extension/Controller/Receiver
Sending/receiving information between the client and controller happens primarily through the Webview API. When a message is sent from the client to the extension (vscode.postMessage({…})), messages from the extension must be received in App.tsx. A listener for the vscode API is implemented there and can only be initialized one time in the client.
The switch case is large and verbose. To reduce the complexity of the App.tsx component, this controller should be refactored, perhaps in the same way as it is done in the extension currently.
There are also no defined types for the interface between the client and extension – this should be a future backlog item.
Again, the vscode API is accessible via the application state. It is acquired only once during application startup, and the same instance is brought into multiple components in order to send commands to the extension.
In the development environment, the extension is often not available for the client to interact with (running in chrome with no extension backend). The messages from the extension can be mocked using the mockVsCodeAPI file, which uses the native window.postMessage({}) command to send messages to the application. In production, this data will not be used.
[More documentation](https://code.visualstudio.com/api/extension-guides/webview)


## How extension call CoreTS CLI
There are 6 commands available in the CLI:
1. sync command
2. get frameworks command
3. get pages command
4. generate: it generates templates based on the project type, pages, front-end and back-end frameworks selected.
5. get features: it returns available Azure services based on the front-end and back-end frameworks (not used in WebTS)
6. get project types: currently we only support 1 project type, it is FullStack (not used in WebTS)

Example:
The frameworks shown in the page, all those 5 frameworks information are coming from CoreTS CLI.

[Code](https://github.com/microsoft/WebTemplateStudio/pull/916)