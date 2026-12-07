# Formula Fields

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
