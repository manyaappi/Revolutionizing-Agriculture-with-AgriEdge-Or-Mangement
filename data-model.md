# Data Model

Assumed API names – change to match your org.

| Object | Key Fields |
|---|---|
| Account (Customer) | Standard |
| Product__c | Name, Stock_Quantity__c (Number), Reorder_Level__c (Number), Unit_Price__c (Currency), Category__c (Picklist: Seeds, Fertilizers, Crops, Processed Food) |
| Order__c | Account__c (Lookup), Product__c (Lookup), Quantity__c (Number), Order_Date__c (Date), Status__c (Picklist: New, Processing, Shipped, Delivered, Cancelled), Total_Amount__c (Formula), Delivery_Date__c (Date) |

Relationships: Account 1—N Order__c; Product__c 1—N Order__c.

> The screenshots show the objects as built: **AgriEdge Order** (`agriedge__Order__c`) and **Order Item** (`agriedge__Order_Item__c`), related to Account and Product.

![Schema Builder](screenshots/fig-5-2-schema-builder.png)
![Order object fields](screenshots/fig-5-3-order-object-fields.png)
![Sample order record](screenshots/fig-6-3-sample-order-record.png)
