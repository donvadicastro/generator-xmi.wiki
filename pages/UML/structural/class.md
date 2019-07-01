## Class diagram
### Interface generation
**Important!!!** Interface properties are not reflected in object that it implement. Only methods.

![interface generation](../../../images/interface.png)

```typescript
// A
export class A extends ABase {
}

// A.generated
export abstract class ABase extends ComponentBase implements AContract {
    ...
    
    fn1(state: any): Promise < any > {
        ...
    }
    
    fn2(state: any): Promise < any > {
        ...
    }
}

// A.contract
export interface AContract {
    fn1(state: any): Promise < any > ;
    fn2(state: any): Promise < any > ;
}

// B.contract
/**
 * This file is auto-generated. Do not update it's content!
 */
export interface BContract {
    attr1: number;
    attr2: boolean;
    
    fn1(state: any): Promise < any > ;
    fn2(state: any): Promise < any > ;
}
```

### Class generation
![class diagrams](../../../images/class.png)

```typescript
// bulding
export class Building extends BuildingBase {
    //override base actions to implement own business behaviors
    build(state: any): Promise < any > {
        return super.build(state);
    }
}

// building.generated
export abstract class BuildingBase extends ComponentBase implements BuildingContract {
    code: number = 0;

    constructor() {
        super();
    }

    build(state: any): Promise < any > {
        ...
    }
}

// building.contract
export interface BuildingContract {
    code: number;

    build(state: any): Promise < any > ;
}
```

### Class association generation
![class association diagrams](../../../images/association.png)

```typescript
// city
export abstract class CityBase extends ComponentBase implements CityContract {
    name: string = '';

    airlineRef: airlineContract | null = null;
    
    constructor() {
        super();
    }
}

// airline
export abstract class AirlineBase extends ComponentBase implements AirlineContract {
    name: string = '';

    aircraftRefList: aircraftContract[] = [];
    
    cityRef: cityContract | null = null;
    
    constructor() {
        super();
    }
}

// aircraft
export abstract class AircraftBase extends ComponentBase implements AircraftContract {
    number: string = '';

    airlineRef: airlineContract | null = null;
    
    constructor() {
        super();
    }
}
```

### Class generalization generation
![class generalization diagrams](../../../images/generalization.png)

```typescript
// person
export abstract class PersonBase extends ComponentBase implements PersonContract {
    firstName: string = '';
    lastName: string = '';

    constructor() { super(); }

    getFirstName(state: any): Promise < any > {
        ...
    }
}

// student
export abstract class StudentBase extends PersonBase implements StudentContract {
    specialization: string = '';

    constructor() { super(); }

    checkExam(state: any): Promise < any > {
        ...
    }

    getFirstName(state: any): Promise < any > {
        ...
    }
}
```

### Listen and react to class events
After project generation each class in class diagram will be presented as set of UI forms to support full set of CRUD operations
over defined entity (Create/Read/Update/Delete).

At the same time there is a possibility to listen entity events and react to it by introducing custom business behaviors
over generated code by adding specific class annotation to custom methods.

| Event         |  Listener example  |
| ------------- |------|
| Before entity creation | <pre>export class Building extends BuildingBase {<br>&nbsp;&nbsp;&nbsp;&nbsp;@BeforeInsert  <br>&nbsp;&nbsp;&nbsp;&nbsp;beforeInsertFn() { &nbsp;&nbsp;...&nbsp;&nbsp;}<br>}</pre>
| After entity creation | <pre>export class Building extends BuildingBase {<br>&nbsp;&nbsp;&nbsp;&nbsp;@AfterInsert  <br>&nbsp;&nbsp;&nbsp;&nbsp;afterInsertFn() { &nbsp;&nbsp;...&nbsp;&nbsp;}<br>}</pre>
| Before entity updating | <pre>export class Building extends BuildingBase {<br>&nbsp;&nbsp;&nbsp;&nbsp;@BeforeUpdate  <br>&nbsp;&nbsp;&nbsp;&nbsp;beforeUpdateFn() { &nbsp;&nbsp;...&nbsp;&nbsp;}<br>}</pre>
| After entity updating | <pre>export class Building extends BuildingBase {<br>&nbsp;&nbsp;&nbsp;&nbsp;@AfterUpdate  <br>&nbsp;&nbsp;&nbsp;&nbsp;afterUpdateFn() { &nbsp;&nbsp;...&nbsp;&nbsp;}<br>}</pre>
| Before entity deletion | <pre>export class Building extends BuildingBase {<br>&nbsp;&nbsp;&nbsp;&nbsp;@BeforeRemove  <br>&nbsp;&nbsp;&nbsp;&nbsp;beforeRemoveFn() { &nbsp;&nbsp;...&nbsp;&nbsp;}<br>}</pre>
| After entity deletion | <pre>export class Building extends BuildingBase {<br>&nbsp;&nbsp;&nbsp;&nbsp;@AfterRemove  <br>&nbsp;&nbsp;&nbsp;&nbsp;afterRemoveFn() { &nbsp;&nbsp;...&nbsp;&nbsp;}<br>}</pre>
