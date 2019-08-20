# Introduction

The front-end for Web Template Studio is built using React, Redux, and TypeScript. This document covers the basics required to get started on developing the client side and contributing to the project.

![image](https://user-images.githubusercontent.com/21695878/63377365-d88fb580-c344-11e9-8a1b-9d95a269df8a.png)

It is recommended that you get comfortable with at least React and TypeScript before getting started on developing. Documentation for the technologies can be found here: 
1)	[React](https://reactjs.org)
2)	[TypeScript](https://www.typescriptlang.org/docs/home.html)
3)	[Redux](https://redux.js.org/)

The front-end is imported into the Visual Studio Code extension via the Visual Studio Code webview, which is essentially an iframe within Visual Studio Code. The webview API is also used for communication between extension and the client. Documentation for the webview API can be found [here](https://code.visualstudio.com/api/extension-guides/webview).

Required set-up and instructions for running the client locally on a browser can be found [here](https://github.com/microsoft/WebTemplateStudio/blob/dev/docs/getting-started-developers.md).

After the set up, running `yarn start` from `src/client` will start the React app in the browser. The browser is useful for quickly testing HTML or CSS changes, and for debugging since you can use Chrome extensions such as React and Redux developer tools. Note that the behavior of on the browser may differ from the behavior in the extension so make sure to test out both.

Chrome Extensions:
1) [React Developer Tools](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi)
2) [Redux Developer Tools](https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd)

# Folder Structure

All of the source code for the client can be found in `src/client`.

### Actions
Actions for the Redux store are defined in the Actions folder. An action is a JSON object that consists of a type (a `string`) and a payload (an `object`). All the types and creators for the actions are defined in this folder. 

[Redux Actions Documentation](https://redux.js.org/basics/actions)  
[Redux Thunk Tutorial](https://alligator.io/redux/redux-thunk/)

### Assets
Assets directory contains all the SVGs used for the front-end. SVGs are preferred because over other image types because they are responsive and scalable. For accessibility, all SVG files in this folder should always have an alt tag and role=img. 

To import SVGs into other React components with:  
`import { ReactComponent as Cancel } from “./assets/cancelIcon.svg”;`

Then, you can render them with:  
`<Cancel tabIndex={1} aria-label={“cancel icon for sign in modal”} onKeyDown={keyDownHandler} />`

As shown in the example above, the rendered SVG component should have a tab index specified  (since the extension is tab navigable start to end) and an aria label should be added so that the extension is accessible to screen readers.

### Components
Components contains all React components that are not connected to the Redux store. Each component has its own folder. In each folder, there is an `index.tsx` which contains the code for the component, `styles.module.css` which is the styling for the component, and a test file which contains the unit test for the component.

### Containers
Containers are React components that are connected to the Redux store. This is the only difference between components and containers. 

### CSS
CSS contains styling that is global. For example, all buttons in the front-end use `buttonStyles.module.css` so that the button looks and feels the same throughout the wizard. 

### Reducers
All reducers for the Redux store are defined here. 

[Redux Reducers Documentation](https://redux.js.org/basics/reducers)

### Selectors
Selectors contain helper methods which takes the Redux store as an argument and returns a specific field. 

### Translations
Translations contains all the strings and its translations in different languages.

# Redux Architecture

Redux is employed as the state management library for the Front-end application. Read Redux docs for more information [here](https://redux.js.org/introduction/getting-started). Docs for integrating Redux with a React application can be found [here](https://redux.js.org/basics/usage-with-react).

Screenshot of Redux DevTools:
![image](https://user-images.githubusercontent.com/21695878/63388153-4e534b80-c35c-11e9-821b-6891c56d972d.png)

Below is an overview of the state structure of the application:

* **vscode**
    * **isVsCodeApiAcquired**: Boolean expression to check if the state contains vscode object
    * **vscodeObject**: Actual vscode object that client gets from the extension when the wizard launches.

* **wizardContent**
    * **backendOptions**: Object containing information about all the backend frameworks supported by the application
    * **frontendOptions**: Object containing information about all the frontend frameworks supported by the application
    * **pagesOptions**: Object containing information about all the pages supported by the application given the frontend framework.
    * **previewStatus**: Boolean that is true if the extension is launched in preview mode
    * **createProjectButton**: Boolean that is true if the `Create Project` button should be enabled.
    * **enableQuickStart**: Boolean that is true if the user chooses the quick start option to generate the project.

* **selection**
    * **appType**: Information that contains what type of application has been selected. In the current setup, this has been defaulted to a Full Stack Application.
    * **frontendFramework**: Object containing information about the front-end framework currently selected by the user.
    * **backendFramework**: Object containing information about the back-end framework currently selected by the user.
    * **pages**: Array signifying all the pages selected by the user
    * **services**:
         * **AzureFunctions**: contains information about the available azure functions and the selections made by the user.
         * **cosmosDB**: contains information about the available Cosmos DB APIs and the selections made by the user.
         * **AppService**: contains information about the app service and the selections made by the user.
    * **outputPathObject**: Object containing the destination path of the project and validation status.
    * **pageCount**: Object containing information about the count of each type of page selected. This helps to determine the count that would be appended to the next page selected by the user.

* **azureProfileData**:
    * **isLoggedIn**: Boolean that is true if the user is logged into azure portal
    * **profileData**: information about the subscriptions created by the user

* **wizardRoutes**:
    * **isVisited**: Object containing the visited status for each page in the wizard.

* **generationStatus**:
    * **genStatus**:
        * **templates**: Object containing information if the templates were generated successfully
        * **cosmos**: Object containing information if the comsosDB selected was deployed successfully.
        * **azureFunctions**: Object containing information if the azure Functions selected were deployed successfully.
        * **AppService**: Object containing information if the azure app service was deployed successfully.

* **dependencyInfo**:
    * **dependencies**: Object containing the various dependencies like `Node` and `Python` along with the status if they have been installed in the user’s machine.

* **versions**:
    * **templatesVersion**: current version of the templates used by the extension.
    * **wizardVersion**: current version of the wizard used by the extension
