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
* image

#### Relation
* Owner -> User

## Offer
* id
* price
* startDate
* endDate
* note

#### Relation
* Provider -> User
* Item -> Tool

## Order(Lease)
* id
* dateCreated 
* note

#### Relation
* Creator -> User (borrower)
* Origin -> Offer
