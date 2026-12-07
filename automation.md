# Automation (Process Builder / Flow)

1. **New Order Task** – when Order__c is created, create Task "Process new order" for the owner.
2. **Status Update Notification** – when Status__c changes to Shipped/Delivered, email the Account owner.
3. **Low Stock Alert** – when Stock_Quantity__c <= Reorder_Level__c, create a Task for the Inventory Manager and send an email alert.
4. **Cancelled Order** – when Status__c = Cancelled, add stock back (Flow: Update Records on Product__c).
