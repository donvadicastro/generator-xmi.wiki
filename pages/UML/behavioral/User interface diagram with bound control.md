## User interface with bonded control generation
User interface diagram can contains control bounded with remote data source, as example table with data. 

Sequence diagram, connected to bounded control, will be source of data loaded on form initialization.

![UI generation with bounded control](images/ui-diagram-bound.png)

## Generated user form
UI diagram will be generated as separate screen page in resulting SPA solution and available by separate url.
Following the concept of atomicity and isolation - screen will be represented as separate component, that can
be injected into any other user pages.

![UI generated screen](images/ui-generated-bound.png)

After navigating to page during component initialization data load be loaded and linked as data source.

```cmd
GET http://localhost:3000/api/v1/ui-diagrams/load-users
```

"loadAll" action need to be implemented inside "UsersManager" component to cover business requirements.
As an example:
```typescript
export class UsersManager extends UsersManagerBase {
    async loadAll(state: FlowStateType & {}, returns?: any): Promise<FlowStateType & { returns: User[] | null }> {
        return super.loadAll(state, [
            new User({firstName: 'Adam', lastName: 'Smith', email: 'adam.smith@mail.com'}),
            new User({firstName: 'Brad', lastName: 'Pitt', email: 'brad.pitt@mail.com'}),
        ]);
    }
}
```
