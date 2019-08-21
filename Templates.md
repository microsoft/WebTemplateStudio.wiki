# How to add a Framework into WebTS
## Add Frontend Framework

### A Default Template

The first step is to create some default templates for the frontend framework. The default template is that part of the generated frontend that would be generated no matter if the user selects any pages. The default templates code is under _templates/Web/Project/{FrameworkName}Default_. Typically, it would contain the folder structure of the frontend application, including navigation component and footer component.

The second step is to create pages templates for the frontend framework. There are 4 pages (Blank, Grid, Master Detail, List) for each frontend framework. Based on what pages a user selects, each selected page template gets inserted into the generated project.

### Composition Templates

This portion of templates are depending on users’ pages selection, some code snippets will need to be inserted into the default templates, like items on the navigation bar, routings, etc. [How to do composition](https://github.com/microsoft/WindowsTemplateStudio/blob/dev/docs/templates.md)

**Status about Angular/React/Vue**

React is the most popular frontend framework. **TODO**: However, there is some feedback from React experienced users that could be implemented. More details can be found in [GitHub Issue #1067](https://github.com/microsoft/WebTemplateStudio/issues/1067).

Angular got verified by experts and experienced users, we implemented the feedback from them. More details and merged PRs can be found in [GitHub Issue #681](https://github.com/microsoft/WebTemplateStudio/issues/681). **TODO**: there is feedback from John Papa and it would be nice to implement them, details can be found in [GitHub Issue #1123](https://github.com/microsoft/WebTemplateStudio/issues/1123)

Vue.js was also verified by experts and improved based on the feedback. [GitHub Issue #978](https://github.com/microsoft/WebTemplateStudio/issues/978)

## Add Backend Framework

### A Default Template

The first step is to create some default templates for the backend framework. The default template is that part of the generated backend that would be generated no matter if the user selects any pages or azure services. A general convention would be to store the default templates under templates/Web/Project/{FrameworkName}Default Folder. Typically, it would contain the folder structure of the backend application, spin up the server and has 404 route handlers.

### Composition Templates
The composition templates represent pieces of code that gets merged with the default template based on different selections by the user. For instance, if the user selects a grid page, there would be a corresponding composition template that would add appropriate route handlers for grid routes and any other relevant information relating to grid route like sample data or any other constants.

The criteria to choose which component should be chosen is described in the .template.config/template.json file in the composition template folder. The file contains an attribute called ‘wts.compositionFilter’. This filter can be used to give a boolean expression that determines if the content under that composition template should be added to the generated application code.

### Features
This Features currently represent pieces of code that gets merged with the default template based on different azure services selected by the user. Currently supported Azure services are CosmosDB with Mongo API, CosmosDB with SQL API and Azure Functions. These code to be merged from this folder should be common to all backend frameworks (ex. .env file). The code for integrating these features that is specific to the backend framework should be added through the composition templates.