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
* image(url)
* visible
* categoryid 
* dateCreated
* dateUpdated

#### Relation
* Owner -> User

## Offer
* id
* offerType
* price
* startDate
* endDate
* note
* dateCreated
* dateUpdated

#### Relation
* Provider -> User
* Item -> Tool

## Order(Lease)
* id
* dateCreated 
* note
* dateCreated
* dateUpdated

#### Relation
* Creator -> User (borrower)
* Origin -> Offer