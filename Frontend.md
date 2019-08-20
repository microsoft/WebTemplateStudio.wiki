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

[Redux Reducers Documentation](https://redux.js.org/basics/reducers)

### Selectors
Selectors contain helper methods which takes the Redux store as an argument and returns a specific field. 

### Translations
Translations contains all the strings and its translations in different languages.

# Redux Architecture

TODO

# Color Themes
Web Template Studio supports Visual Studio Code's light, dark, and high contrast theme. You can press `Ctrl + K` in Windows/Linux or `Command ⌘ + K` then `Ctrl + T` in Windows/Linux or `Command ⌘ + T` to choose different color themes in Visual Studio Code.


Light Theme:
![image](https://user-images.githubusercontent.com/21695878/63377419-f230fd00-c344-11e9-9700-7ddc2b711dbd.png)

To support different color themes, VSCode CSS theme variables are used so that the webview matches the look and feel of a developer’s VSCode. VSCode's documentation on theme color can be found [here](https://code.visualstudio.com/api/references/theme-color). You can also look at the VSCode CSS variables for each theme by pressing `Ctrl + Shift + P` in Windows/Linux or `Shift ⇧ + Command ⌘ + P` in Visual Studio Code and then running the `Developer: Generate Color Theme From Current Settings` command.

If you want to use these variables in the client, you have to follow a certain format. For example, if you want to apply  VSCode's `"editor.background": "#252526"`, you would convert it to `var(--vscode-editor-background)` in the CSS file.

When the app is being run in the browser imitates these VSCode themes using `themes.css` and `themeslight.css` for dark and light mode respectively. Otherwise, if it is being ran in the extension, the CSS variables will map to VSCode directly.

# Internationalization and localization

Localization is set up using [`react-intl`](https://github.com/formatjs/react-intl) package.

Strings are defined using `defineMessages()`. 

```
const messages = defineMessages({
  changeItemName: {
    id: "draggableSidebarItem.changeItemName",
    defaultMessage: "Change Item Name"
  },
  deleteItem: {
    id: "draggableSidebarItem.deleteItem",
    defaultMessage: "Delete item"
  }
});
```

Components that require localized strings are exported after wrapping them in `injectIntl()`.  
e.g. `export default injectIntl(DraggableSidebarItem);`

Doing this will pass the `intl` as a prop to the component. Then, the component can use `intl.formatMessage()` which will localize the message.

Currently, the client does not have the ability to detect the locale of a developer and understand the developer’s native language. However, instructions on doing this can be found [here](https://medium.freecodecamp.org/setting-up-internationalization-in-react-from-start-to-finish-6cb94a7af725).



