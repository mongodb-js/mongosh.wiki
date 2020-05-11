## Sharding Commands
[Sharding commands](https://docs.mongodb.com/manual/reference/command/nav-sharding/) are currently not available.
## Replica Set Commands
[Replication Commands](https://docs.mongodb.com/manual/reference/command/nav-replication/) are currently not available.

## `this` keyword
`this` is not currently available outside of method definitions and class declarations. You may use `this` in the following way:
```shell
class Collection {
  constructor() {
    this.db = ‘db’
  }
}
```
The following will not work and will throw a MongoshUnimplementedError:
```shell
function getCollection () {
  this.name = ‘coll’
}
```