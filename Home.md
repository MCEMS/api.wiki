# JSON Specs for MCEMS

use HTTP response codes
use HTTP requests on endpoints to communicate intent
e.g. GET, POST, PUT, DELETE, etc

```javascript
{
  errors: [<String>, <String>, etc] //array, empty if no errors
  data: [
    {object1}, {object2}... etc
  ]
}
```

*********************************************************************************************************

## SQL SCHEME

    Person 
      <--- Member
      <--- Application
      <--- User

Junction tables (first column is unique)

    MemberPerson <-- member_id          person_id 
    Applicant    <-- application_id     person_id
    Account      <-- user_id            person_id

### Sample query

```sql
SELECT Member.unit, Person.first_name
FROM MemberPerson
JOIN Member ON Member.id = MemberPerson.member_id
JOIN Person ON Person.id = Member.person_id
```

### Another sample query (login)

```sql
SELECT Person.first_name
FROM Usr
JOIN Account ON Usr.account_id = Account.id
JOIN Person  ON Usr.person_id = Person.id
WHERE
  Account.username = 'ben'
  AND Account.password = 'secret'
``

### Another sample query (display all users)

```sql
SELECT Person.first_name
FROM Usr
JOIN Person ON Person.id = Usr.person_id
```

*********************************************************************************************************

## OAUTH SCHEME


    Account          <-- id, username, password, resetKey, resetExpires
    Person           <-- id, firstName, lastName
    User             <-- person_id, account_id
    Scope            <-- id, key
    AccountScope     <-- account_id, scope_id
    Client           <-- id, name, description, bypass, redirect_url
    ClientAuth	     <-- id, client_id, account_id
    ClientAuthScopes <-- clientAuth_id, scope_id

    JWS              <-- scopes[], expiration