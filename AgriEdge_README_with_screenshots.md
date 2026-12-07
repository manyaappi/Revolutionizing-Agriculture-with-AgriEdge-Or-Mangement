# AgriEdge Or-Mange Ltd – Salesforce Order Management System

A Salesforce-driven OMS for an agriculture and food-production company. It automates order processing, tracks inventory in real time, and gives management reports on orders and stock.

## Problem
Manual order errors, no real-time inventory visibility, and disjointed customer service channels caused delays, stockouts, and unhappy customers.

## Features
- **Data model:** Order, Product/Inventory, Account (customer) objects with relationships
- **Formula fields and validation rules:** e.g. order total, stock checks
- **Automation:** order tasks, status updates, notifications (Process Builder/Flow)
- **Apex:** triggers, handler classes, test classes
- **Batch and scheduled jobs:** nightly low-stock check and reorder tasks
- **Security:** profiles, permission sets, roles, sharing rules
- **Reports and dashboards:** order trends, inventory levels

## Tech Stack
Salesforce (Developer Edition), Apex, SOQL, Flow/Process Builder, Lightning, VS Code, Salesforce CLI, Git

## Project Structure
```
force-app/main/default/
  classes/    Apex classes and tests
  triggers/   Apex triggers
  objects/    Product__c, Order__c: fields, formulas, validation rules
  flows/      Automation
  permissionsets/  Security
docs/         Screenshots, ER diagram, report
```

## Deploy
```
sf org login web --alias agriedge
sf project deploy start --source-dir force-app --target-org agriedge
```

## Schedule the batch job (Anonymous Apex)
```
System.schedule('Nightly Inventory Check', '0 0 1 * * ?', new InventoryReorderScheduler());
```

## Screenshots

The following screenshot collage shows the AgriEdge Salesforce implementation including Schema Builder, object fields, Salesforce setup, Apex classes and triggers, validation rules, permissions, test results, reports, and dashboard.

![AgriEdge Salesforce project screenshots](docs/AgriEdge-Salesforce-Screenshots.png)

## Author
Manya G P

