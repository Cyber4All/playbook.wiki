# Clean Architecture in our Stack

At Cyber4All, we try to build our applications so that they adhere to Robert C. Martin's [Clean Architecture](https://8thlight.com/blog/uncle-bob/2012/08/13/the-clean-architecture.html). We do this by separating modules into four main categories: _Drivers_, _Interactors_, _Interfaces_, and _Entities_. The use of interfaces is made possible through the use of [TypeScript](https://www.typescriptlang.org/) in our projects.

## Module Purpose
Each module category fits a core need.

### Drivers
- These modules contain core implementation logic
- These modules implement the interfaces of the application

A class, titled _MongoDriver_, would implement an interface, _DataStore_, and contain all code for connecting to MongoDB:  
```ts
export public class MongoDriver implements DataStore {
   /* a whole bunch of MongoDB logic... */
}
```
### Interactors
- These modules contain all business logic, and no implementation logic
- These modules use interfaces as their variable types

An example function for a _ToDoInteractor_ might look like:
```ts
export public createToDo(dataStore: DataStore, text: string) {
   dataStore.createToDo(text);
}
```
### Interfaces
- These modules define a shared type for drivers and interactors to use in communication

An example interface for the DataStore mentioned above might be:
```ts
export interface DataStore {
   createToDo(text: string);
}
```
### Entities
- These modules define our data models
- These modules do not reference or utilize drivers or interactors

An example entity might be:
```ts
export public class ToDo {
   constructor(text: string) { /* ... */ }
}
```