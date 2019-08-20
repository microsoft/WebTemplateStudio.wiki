![architecture](https://user-images.githubusercontent.com/12874317/63375639-0672fb00-c341-11e9-8893-b79ac1c8a42b.PNG)

## Extension call CoreTS CLI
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