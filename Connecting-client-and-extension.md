TODO below is old docs

Architecture
The client receives the webview API by using the helper function acquireVsCodeApi(), which is then stored in the application state (Redux store). The application state can be brought into any component in the client, thus providing access to the webview API which is used to communicate with the extension.
All of the source code for the client side is in src/client/src. The folder structure is organized as follows:
Components (React components that do not use the Redux store)
Containers (React components that are connected to the Redux store)
Actions (used by client to specify which part of the application state to update https://redux.js.org/basics/actions)
Reducers (used by the client to modify the application state https://redux.js.org/basics/reducers)
Selectors (used to mutate the application state so that it can be used in a specific way by components https://github.com/JedWatson/react-select)

Connecting Extension/Controller/Receiver
Sending/receiving information between the client and controller happens primarily through the Webview API. When a message is sent from the client to the extension (vscode.postMessage({…})), messages from the extension must be received in App.tsx. A listener for the vscode API is implemented there and can only be initialized one time in the client.
The switch case is large and verbose. To reduce the complexity of the App.tsx component, this controller should be refactored, perhaps in the same way as it is done in the extension currently.
There are also no defined types for the interface between the client and extension – this should be a future backlog item.
Again, the vscode API is accessible via the application state. It is acquired only once during application startup, and the same instance is brought into multiple components in order to send commands to the extension.
In the development environment, the extension is often not available for the client to interact with (running in chrome with no extension backend). The messages from the extension can be mocked using the mockVsCodeAPI file, which uses the native window.postMessage({}) command to send messages to the application. In production, this data will not be used.
Relevant Documentation:
-	https://code.visualstudio.com/api/extension-guides/webview
