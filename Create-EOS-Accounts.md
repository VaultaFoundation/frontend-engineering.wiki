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
