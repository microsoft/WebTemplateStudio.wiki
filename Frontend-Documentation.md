# Introduction

The front-end for Web Template Studio is built using React, Redux, and TypeScript. This document covers the basics required to get started on developing the client side and contributing to the project.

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
Actions are pulled into a component when an interaction requires the redux store to change. The helper method provided by the `react-redux` package is called `mapDispatchToProps`. This helper method maps actions to a component’s props so that actions can be dispatched from interaction with the component.
Async actions are handled using `redux-thunk`.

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

Reducers: https://redux.js.org/basics/reducers

### Selectors
Selectors contain helper methods which takes the Redux store as an argument and returns a specific field. 

React-select: https://github.com/JedWatson/react-select

### Translations
Translations contains all the strings and its translations in different languages.

# Redux Architecture

# Communication with Extension

# Color Themes

