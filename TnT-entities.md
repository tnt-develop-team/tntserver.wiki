## User
* id
* userName
* password
* firstName
* lastName
* email 

#### Relation
* startNode, endNode, type?
* Own -> Tool
* Create -> Offer
* Place -> Order

## Tool
* id
* name
* description
* list<images>

#### Relation
* Owner -> User

## Offer
* id
* dateCreated  - offer created time
* expireDate - (not in version 1)
* location 

#### Relation
* Provider -> User
* Item -> Tool

## Order(Lease)
* id
* dateCreated 
* deliveryMethod: Pickup/Delivery ...

#### Relation
* Creator -> User (borrower)
* Origin -> Offer
