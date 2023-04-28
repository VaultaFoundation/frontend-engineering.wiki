## Requirements
Create API to create EOS Accounts. The API has 4 states
- No Account
  - transition: updates DB
  - on success --> Hold Account
  - on failure --> No Account
- Hold Account
  - transition: create EOS account on Blockchain
  - on success --> Account Created
  - on failure --> db cleanup --> No Account 
- Account Created
  - transition: post account actions
  - on success --> Completed
  - on failure --> db cleanup --> No Account 
- Completed 

## Class Design

### API
- Endpoints 
  - POST /v1/wallet/sign-up
    - returns 409 Duplicate
    - returns 201 Created
    - returns 400 client error
    - returns 500 service error
  - GET /v1/wallet/
  - GET /v1/wallet/exists 

### Classes

Want to store most common information in the blockchain. 

Optimistic assume there is an account, Finalize is called to create the account. 
- User
  - data members
    - id: autoincr 
    - eos account name 
    - user name
  - functions
    - 
- EOSAccount 
  - data members
    - transaction id : UInt64
    - eos account name   
    - status : pending | finalized
    - liquid balance 
    - createdAt
    - blockNumber? : UInt64
 - functions
    - 




