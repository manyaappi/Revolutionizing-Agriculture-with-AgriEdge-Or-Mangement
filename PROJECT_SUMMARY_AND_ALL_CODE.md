# AgriEdge Or-Mange Ltd – Salesforce OMS: Summary + All Components

## 1. Project Summary
AgriEdge Or-Mange Ltd (agriculture and food production) had manual order errors, no real-time inventory view, and disconnected customer service. This project builds a Salesforce Order Management System that:
- Automates order processing (tasks, status updates, notifications)
- Tracks inventory in real time and triggers reorders
- Gives service reps one view of order and inventory data
- Secures data with roles, profiles, permission sets and sharing rules
- Provides reports and dashboards on orders, stock and supply chain

**Skills used:** Data modelling, formula fields, validation rules, data security, user management, Process Builder/Flow, Apex classes, triggers, test classes, batch and scheduled Apex.

---
## 2. Data Model (assumed API names – change to yours)
| Object | Key Fields |
|---|---|
| Account (Customer) | Standard |
| Product__c | Name, Stock_Quantity__c (Number), Reorder_Level__c (Number), Unit_Price__c (Currency), Category__c (Picklist: Seeds, Fertilizers, Crops, Processed Food) |
| Order__c | Account__c (Lookup), Product__c (Lookup), Quantity__c (Number), Order_Date__c (Date), Status__c (Picklist: New, Processing, Shipped, Delivered, Cancelled), Total_Amount__c (Formula), Delivery_Date__c (Date) |

Relationships: Account 1—N Order__c; Product__c 1—N Order__c.

---
## 3. Formula Fields
**Order__c.Total_Amount__c** (Currency)
```
Quantity__c * Product__r.Unit_Price__c
```
**Product__c.Stock_Status__c** (Text)
```
IF(Stock_Quantity__c <= 0, "Out of Stock",
 IF(Stock_Quantity__c <= Reorder_Level__c, "Low Stock", "In Stock"))
```
**Order__c.Days_To_Delivery__c** (Number)
```
Delivery_Date__c - TODAY()
```

---
## 4. Validation Rules
**Quantity must be positive** (Order__c)
```
Quantity__c <= 0
```
Error: Quantity must be greater than zero.

**Delivery date cannot be before order date**
```
Delivery_Date__c < Order_Date__c
```
**Cannot ship without a delivery date**
```
AND(ISPICKVAL(Status__c, "Shipped"), ISBLANK(Delivery_Date__c))
```
**Stock cannot be negative** (Product__c)
```
Stock_Quantity__c < 0
```

---
## 5. Security and User Management
- **Roles:** CEO → Sales Manager → Sales Rep; Inventory Manager; Customer Service
- **Profiles:** Sales Rep, Inventory Manager, Customer Service (clone Standard User)
- **OWD:** Order__c = Private, Product__c = Public Read Only
- **Sharing rule:** share Order__c with Customer Service role (Read Only)
- **Permission sets:** `Manage_Orders` (Create/Edit Order__c), `Manage_Inventory` (Edit Product__c stock fields)
- **Field-level security:** hide Unit_Price__c from Customer Service
- **Users:** create one user per role and test with Login As

---
## 6. Automation (Process Builder / Flow)
1. **New Order Task**: when Order__c is created, create Task "Process new order" for the owner.
2. **Status Update Notification**: when Status__c changes to Shipped/Delivered, send email alert to the Account owner.
3. **Low Stock Alert**: when Product__c Stock_Quantity__c <= Reorder_Level__c, create Task for Inventory Manager and send email alert.
4. **Cancelled Order**: when Status__c = Cancelled, add stock back (Flow: Update Records on Product__c).

---
## 7. Apex Triggers
### OrderTrigger
```apex
trigger OrderTrigger on Order__c (before insert, before update, after insert, after update) {
    if (Trigger.isBefore && Trigger.isInsert) OrderTriggerHandler.beforeInsert(Trigger.new);
    if (Trigger.isAfter  && Trigger.isInsert) OrderTriggerHandler.afterInsert(Trigger.new);
    if (Trigger.isAfter  && Trigger.isUpdate) OrderTriggerHandler.afterUpdate(Trigger.new, Trigger.oldMap);
}
```
### ProductTrigger (low-stock task)
```apex
trigger ProductTrigger on Product__c (after update) {
    ProductTriggerHandler.afterUpdate(Trigger.new);
}
```

---
## 8. Handler Classes
### OrderTriggerHandler
```apex
public with sharing class OrderTriggerHandler {

    public static void beforeInsert(List<Order__c> newOrders) {
        for (Order__c o : newOrders) {
            if (String.isBlank(o.Status__c)) o.Status__c = 'New';
            if (o.Order_Date__c == null) o.Order_Date__c = Date.today();
        }
    }

    public static void afterInsert(List<Order__c> newOrders) {
        List<Task> tasks = new List<Task>();
        Map<Id, Decimal> qtyByProduct = new Map<Id, Decimal>();
        for (Order__c o : newOrders) {
            tasks.add(new Task(Subject='Process new order', WhatId=o.Id, OwnerId=o.OwnerId,
                ActivityDate=Date.today().addDays(1), Priority='High', Status='Not Started'));
            if (o.Product__c != null && o.Quantity__c != null) {
                Decimal cur = qtyByProduct.containsKey(o.Product__c) ? qtyByProduct.get(o.Product__c) : 0;
                qtyByProduct.put(o.Product__c, cur + o.Quantity__c);
            }
        }
        insert tasks;
        adjustStock(qtyByProduct, -1);
    }

    public static void afterUpdate(List<Order__c> newOrders, Map<Id, Order__c> oldMap) {
        Map<Id, Decimal> restock = new Map<Id, Decimal>();
        for (Order__c o : newOrders) {
            Order__c old = oldMap.get(o.Id);
            if (o.Status__c == 'Cancelled' && old.Status__c != 'Cancelled' && o.Product__c != null) {
                Decimal cur = restock.containsKey(o.Product__c) ? restock.get(o.Product__c) : 0;
                restock.put(o.Product__c, cur + o.Quantity__c);
            }
        }
        adjustStock(restock, 1);
    }

    // direction: -1 deduct, +1 add back
    private static void adjustStock(Map<Id, Decimal> qtyByProduct, Integer direction) {
        if (qtyByProduct.isEmpty()) return;
        List<Product__c> products = [SELECT Id, Stock_Quantity__c FROM Product__c
                                     WHERE Id IN :qtyByProduct.keySet()];
        for (Product__c p : products) {
            Decimal updated = p.Stock_Quantity__c + (direction * qtyByProduct.get(p.Id));
            p.Stock_Quantity__c = updated < 0 ? 0 : updated;
        }
        update products;
    }
}
```
### ProductTriggerHandler
```apex
public with sharing class ProductTriggerHandler {
    public static void afterUpdate(List<Product__c> products) {
        List<Task> tasks = new List<Task>();
        for (Product__c p : products) {
            if (p.Stock_Quantity__c <= p.Reorder_Level__c) {
                tasks.add(new Task(Subject='Low stock: ' + p.Name, WhatId=p.Id, OwnerId=p.OwnerId,
                    ActivityDate=Date.today().addDays(2), Priority='High', Status='Not Started'));
            }
        }
        if (!tasks.isEmpty()) insert tasks;
    }
}
```

---
## 9. Batch Apex (nightly reorder check)
```apex
public with sharing class InventoryReorderBatch implements Database.Batchable<SObject> {
    public Database.QueryLocator start(Database.BatchableContext bc) {
        return Database.getQueryLocator('SELECT Id, Name, Stock_Quantity__c, Reorder_Level__c, OwnerId FROM Product__c');
    }
    public void execute(Database.BatchableContext bc, List<Product__c> scope) {
        List<Task> tasks = new List<Task>();
        for (Product__c p : scope) {
            if (p.Stock_Quantity__c != null && p.Reorder_Level__c != null
                && p.Stock_Quantity__c <= p.Reorder_Level__c) {
                tasks.add(new Task(Subject='Reorder stock: ' + p.Name, WhatId=p.Id, OwnerId=p.OwnerId,
                    ActivityDate=Date.today().addDays(2), Priority='High', Status='Not Started'));
            }
        }
        if (!tasks.isEmpty()) insert tasks;
    }
    public void finish(Database.BatchableContext bc) { System.debug('Batch done'); }
}
```
## 10. Scheduled Apex
```apex
public with sharing class InventoryReorderScheduler implements Schedulable {
    public void execute(SchedulableContext sc) {
        Database.executeBatch(new InventoryReorderBatch(), 200);
    }
}
```
Schedule it (Developer Console → Execute Anonymous):
```apex
System.schedule('Nightly Inventory Check', '0 0 1 * * ?', new InventoryReorderScheduler());
```

---
## 11. Test Classes
```apex
@isTest
private class OrderTriggerTest {
    @TestSetup
    static void setup() {
        insert new Product__c(Name='Wheat Seeds', Stock_Quantity__c=100, Reorder_Level__c=20, Unit_Price__c=50);
    }

    @isTest static void insertOrder_createsTask_andDeductsStock() {
        Product__c p = [SELECT Id FROM Product__c LIMIT 1];
        Test.startTest();
        insert new Order__c(Product__c=p.Id, Quantity__c=30);
        Test.stopTest();
        Order__c o = [SELECT Id, Status__c FROM Order__c LIMIT 1];
        System.assertEquals('New', o.Status__c);
        System.assertEquals(1, [SELECT COUNT() FROM Task WHERE WhatId = :o.Id]);
        System.assertEquals(70, [SELECT Stock_Quantity__c FROM Product__c WHERE Id = :p.Id].Stock_Quantity__c);
    }

    @isTest static void cancelOrder_restoresStock() {
        Product__c p = [SELECT Id FROM Product__c LIMIT 1];
        Order__c o = new Order__c(Product__c=p.Id, Quantity__c=30);
        insert o;
        Test.startTest();
        o.Status__c = 'Cancelled';
        update o;
        Test.stopTest();
        System.assertEquals(100, [SELECT Stock_Quantity__c FROM Product__c WHERE Id = :p.Id].Stock_Quantity__c);
    }

    @isTest static void bulkInsert_200() {
        Product__c p = [SELECT Id FROM Product__c LIMIT 1];
        List<Order__c> orders = new List<Order__c>();
        for (Integer i = 0; i < 200; i++) orders.add(new Order__c(Product__c=p.Id, Quantity__c=0.1));
        Test.startTest(); insert orders; Test.stopTest();
        System.assertEquals(200, [SELECT COUNT() FROM Task WHERE Subject = 'Process new order']);
    }

    @isTest static void lowStock_triggerAndBatch() {
        Product__c p = [SELECT Id FROM Product__c LIMIT 1];
        Test.startTest();
        p.Stock_Quantity__c = 5;
        update p;                                   // ProductTrigger task
        Database.executeBatch(new InventoryReorderBatch());
        System.schedule('Test Inv Check', '0 0 1 * * ?', new InventoryReorderScheduler());
        Test.stopTest();
        System.assert([SELECT COUNT() FROM Task WHERE Subject LIKE 'Low stock%'] >= 1);
        System.assert([SELECT COUNT() FROM Task WHERE Subject LIKE 'Reorder stock%'] >= 1);
    }
}
```

---
## 12. Reports and Dashboards
- **Reports:** Orders by Status (summary), Orders by Product (matrix), Low Stock Products (filter: Stock_Status__c = Low Stock), Monthly Order Trend (by Order_Date__c)
- **Dashboard "OMS Overview":** donut (orders by status), bar (top products), table (low stock), line (monthly orders)

---
## 13. Deployment Order
Objects/fields → formulas & validation rules → security → flows → Apex classes → triggers → tests → schedule batch → reports/dashboards.
