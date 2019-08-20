# How to add a Framework into WebTS
## Add Frontend Framework

**A Default Template**

The first step is to create some default templates for the frontend framework. The default template is that part of the generated frontend that would be generated no matter if the user selects any pages. A general convention would be to store the default templates under templates/Web/Project/{FrameworkName}Default Folder. Typically, it would contain the folder structure of the frontend application, including navigation component and footer component.

The second step is to create pages templates for the frontend framework. There 4 pages (including Blank, Grid, Master Detail, List) for each frontend framework. Based on what pages a user selects, each selected page templates gets inserted into the generated project.

**Composition Templates**

This portion of templates are depending on users’ pages selection, some code snippet will be needed to insert into the default templates, like items on the navigation bar, routings, etc. [How to do composition](https://github.com/microsoft/WindowsTemplateStudio/blob/dev/docs/templates.md)

**Examples: Angular**

Angular gets verified by experts and experienced users, we implemented the feedbacks from them. More details and merged related PRs can be found in [GitHub Issue #681](https://github.com/microsoft/WebTemplateStudio/issues/681)