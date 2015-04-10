This is a specification of GQL, the query language that graphene uses.

## Identifiers

* All types must start with a capital letter, i.e. all types are in camel case.
 * Valid types: `A`, `B`, `Person`, `ManagerPerson`
 * Invalid types: `person`
* All relations must be completely uppercase, with `_` or `-` allowed after the first character.
 * Valid relations: `R`, `RELATION`, `FRIENDS_WITH`
 * Invalid relations: `a`, `FriendsWith`
* All temporary names for nodes or relations are lowercase. The first letter must be lowercase, but any character after that can be a lowercase character, digit, `_` or `-`.

## Commands

* `MATCH`
 * Takes a node chain, in the form `node (relation node)*`.
 * A node has the form: `(name:Type)` where the name and colon are optional.
 * A relation has the form: `-[name:RELATION]->`, where the name and colon are optional.
 * Example: `MATCH (a:A)-[r:R]->(B)-[S]->(C);`