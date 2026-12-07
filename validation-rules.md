# Validation Rules

| Object | Rule | Error Condition Formula | Message |
|---|---|---|---|
| Order__c | Quantity must be positive | `Quantity__c <= 0` | Quantity must be greater than zero. |
| Order__c | Delivery date cannot be before order date | `Delivery_Date__c < Order_Date__c` | Delivery date cannot be before order date. |
| Order__c | Cannot ship without a delivery date | `AND(ISPICKVAL(Status__c, "Shipped"), ISBLANK(Delivery_Date__c))` | Delivery date is required to ship. |
| Product__c | Stock cannot be negative | `Stock_Quantity__c < 0` | Stock cannot be negative. |

### As built (standard Order)
| Rule | Error Condition Formula | Message |
|---|---|---|
| Order_Status_Required | `ISBLANK(Status)` | Status is required. |
| Order_Qty_Check | `Quantity <= 0` | Order quantity must be greater than 0. |

![Validation rules](screenshots/fig-8-1-validation-rules.png)
![Validation error](screenshots/fig-10-3-validation-error.png)
