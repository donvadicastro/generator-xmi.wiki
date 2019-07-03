Bootstrap complete solution from your UML diagram created in "Enterprise Architect". 

Once bootstrapped - implement required business behaviors for defined actions and that's it. As an results - you will receive complete web application with attached REST API server and Postgres DB storage with created scheme.

The fastest solution to prototype architecture design. Build with TypeScript, NodeJs and Express.

## Usage
Install yo and generator-xmi:

```
npm install -g yo generator-xmi
```

**Please note**: If you run into trouble compiling native add-ons during the installation, follow [node-gyp's short guide](https://github.com/nodejs/node-gyp) on required compilation tools.

## Generate project
#### Call generator with default options
```
yo xmi <file-path>
```

* "**file-path**" is the path to XMI file and is required option. An error will be thrown when file path not specified.

Next options will be applied by default:
* "**type**" (default is "monolith") - type of project hat will be generated
* "**destination**" (default is "dist") - path, relative to current dir, where project will be generated

#### Call generator with additional options
```
yo xmi <file-path> --destination=<destination> --type=<type>
```

where "type" can be next:

- **monolith** - default when not specified and generates project as monolith "node"-based application
- (not supported) **microservices** - generates set of individual actors

## Generated project
### File and directory structure
* "**api**" - contains all necessary files to start project as local web service
* "**cmd**" - contains set of executable commands to execute repetative actions
* "**design**" - contains all EA-related generated files and artifacts: classes, components, diagrams implementation, etc
* "**utils**" - project specific utilities

### Build-in commands
Each generated sequence diagrams can be represented as individual API endpoint so can be triggered by any REST client or from bound Swagger client. Swagger is also added as part of generated project.

Next command will be available after project generation:
* "**api:start**" - start local web server
* "**app:start**" - run local application


### Start local web server
Navigate to "[http://localhost:3000/api-explorer](http://localhost:3000/api-explorer)" to run local Swagger.

### "Design to API" mapping explanation
#### Sequence diagram as REST API endpoint implementation
Each sequence diagram presented in model will be translated into individual REST API endpoint that can interact with system through POST method.

##### Example
Diagram

![Sequence diagram](images/sequence.png)

REST API contract

![REST API](images/api.png)

REST API call
```CMD
curl -X POST "http://localhost:3000/api/v1/sequence" -H "accept: application/json"

--> initialize local state storage
--> c1::fn1: 1 ms
--> c2::fn2: 0 ms
--> c1::ret1: 0 ms
```

#### Class diagram as REST API endpoint implementation
Each class in model will be covered with set of API to implement full CRUD support.

##### Example
Diagram

![Class diagram](images/class.png)

Generated REST API

![REST CRUD API](images/crud.png)

### "Design to App" mapping explanation
#### Class diagram to CRUD UI
Each class in class diagram is represented as set of user forms to perform all set of CRUD operations.

##### Example
Class in class diagram

![Class diagram](images/class-ui.png)

Generated forms:
1) List all entities with support to add new
![List diagram](images/class-ui-list.png)
When list is populated - first row represents link to navigate to edit form.

2) Create/Edit entity
![List diagram](images/class-ui-edit.png)
sented as separated screen in application.

##### Example
User interface diagram 
![User interface diagram](images/ui-diagram.png)

Generated screen
![User interface diagram](images/ui-diagram-generated.png)

#### "User interface" diagram supported controls
| Conrol | Description |  Example |
|----------|-------------|------|
| Text | Represents simple editbox | ![Text](images/ui-diagram-text.png) |
| Text<br/>Stereotype="<b>date</b>" | Represents simple editbox | ![Text](images/ui-diagram-date.png) |
| Button | Action control represented as clickable button | ![Button](images/ui-diagram-button.png) |
| Checkbox | Allows to confirm user intention | ![Button](images/ui-diagram-checkbox.png) |
| Combobox | Allows to select single value from list of proposals | ![Button](images/ui-diagram-select.png) |
| Panel | Allows to group controls into single container |  |
| Table with selection | Allows to represent list data | ![Button](images/ui-diagram-table.png) |

#### Bind data to controls from business process models
To be able to populate data into specific controls - this controls need to be linked with diagrams that defines business process to collect data.
This linkage can be implemented with using "Information flow" link connector.

As data comes from business process to controls - flow should be properly directed: from process to control.

##### Example
In this example grid control is linked with diagram, defined some business process. Diagram can be dragged to UI form.
![Bind data](images/ui-diagram-bind.png)

After generation - grid will trigger process execution to bind data. As process is represented with separate API endpoint - 
result of API call will be used as grid data.

Similar implementation with binding combo list
![Bind data](images/ui-diagram-bind-combo.png)

#### Bind data to controls from domain entities
As each class in class diagrams will be represented with own form to manage data - it's expected that user custom forms also need access to this data.
The most common example - allow to select single item from all available items for particular domain entity type.

To add this sort of component into user interface form to get automatic data linkage to domain entity values - class element need to be added to user interface form.
How to do:
1) Drop any class into user interface model and specify "drop as" parameter to "instance"
![Drop class](images/ui-diagram-bind-class-1.png)
2) In property window change type of this control to "GUIElement"
![Change type](images/ui-diagram-bind-class-2.png)
3) Specify all required attributes (name and alias) and set stereotype to "combobox"
![Set attributes](images/ui-diagram-bind-class-3.png)

After this actions class element will be represented as native "combobox" and will be linked to defined class entity.
After form generation - control will be bound to data for this class entity.
![Diaplay](images/ui-diagram-bind-class-4.png)

#### How to display references?
Referenced entities are displayed in dropdowns to simplify linking. 
Example: `UserExchange` entity has reference to `Exchange` entity, so while creating new `UserExchange`
entity user will be able to select linked `Exchange` from dropdown on edit form.
 
![Class reference edit](images/ref.png)

Reference control (`ExchangeRef`) by default uses "`name`" property to display in popup window. If "`name`"
property not exists in entity - uses `displayName` tag to properly map to property that need to be shown in popup.

![Class displayName](images/displayname.png)

In this example `User` entity don't have "`name`" field, so "`username`" field will be displayed when
will be mapped to user controls.
