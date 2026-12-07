# Security and User Management

- **Roles:** CEO → Sales Manager → Sales Rep; Inventory Manager; Customer Service
- **Profiles:** Sales Rep, Inventory Manager, Customer Service (clone Standard User)
- **OWD:** Order__c = Private, Product__c = Public Read Only
- **Sharing rule:** share Order__c with Customer Service role (Read Only)
- **Permission sets:** `Manage_Orders` (Create/Edit Order__c), `Manage_Inventory` (Edit Product__c stock fields)
- **Field-level security:** hide Unit_Price__c from Customer Service
- **Users:** one user per role; test with Login As

![Object permissions](screenshots/fig-9-1-object-permissions.png)
![Users list](screenshots/fig-9-2-users-list.png)
