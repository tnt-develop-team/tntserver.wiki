![ER Diagram](https://docs.google.com/uc?id=0B30rTy6MoHEBSkVuYnExWlpYNW8)
## User
* id
* userName
* password
* firstName
* lastName
* email 
* StormPathHref 
* valid
* dateCreated
* dateUpdated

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
* dateCreated
* dateUpdated

#### Relation
* Owner -> User

## Offer
* id
* offerType
* toolid
* price
* startDate
* endDate
* note
* ProviderUserID
* ConsumerUserID
* Status
* dateCreated
* dateUpdated

#### Relation
* Provider -> User
* Item -> Tool

## Order(Lease)
* id
* offerid 
* note
* valid
* dateCreated
* dateUpdated

#### Relation
* Creator -> User (borrower)
* Origin -> Offer