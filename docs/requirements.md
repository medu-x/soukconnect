# SoukConnect — General Functional Requirements

**Version 1.0** · October 11, 2026

**ELAMLIH Mouaad** · GCIAC program

## 1. Introduction

SoukConnect is an e-commerce platform for the Moroccan market. Product managers
showcase their products and manage inventory and orders. Customers browse the
catalog, place orders, and track deliveries.

This document defines the platform’s functional scope, actor responsibilities,
use cases, business rules, and acceptance criteria.

## 2. Functional scope

The first release of SoukConnect is a web application. The requirements below
follow the MoSCoW prioritization method. Each requirement has a unique ID for
use during validation.

### 2.1. Must have — Essential for the first release

| ID | Feature | Requirement |
| --- | --- | --- |
| M-01 | Accounts and access | Users can register and sign in. Each user’s role (customer, product manager, support agent, or administrator) determines their access rights. |
| M-02 | Product management | Product managers can add, edit, and remove their products and manage product photos, descriptions, and prices. |
| M-03 | Catalog | Customers can browse the catalog and view product details. |
| M-04 | Search | Customers can search for products by keyword. |
| M-05 | Filters | Customers can filter products by category, price, and attributes specific to each category, such as color or material. |
| M-06 | Shopping cart | Customers can add or remove items, change quantities, and view the cart total. |
| M-07 | Checkout | Customers enter delivery details, choose between cash on delivery (COD) and online payment, and confirm their order. |
| M-08 | Inventory | Product managers can update stock levels. The system blocks orders that exceed available stock. |
| M-09 | Order management | Product managers can view and process orders for their products. |
| M-10 | Order tracking and receipt | Customers can track their orders through delivery and confirm receipt. |
| M-11 | Support and refunds | Customers can contact a support agent, report a problem, and request a refund under the conditions in RG-10. |
| M-12 | Administration | Administrators manage the platform and resolve technical issues. Support agents handle customer issues. |

### 2.2. Should have — Important features that can wait until a later release

| ID | Feature | Requirement |
| --- | --- | --- |
| S-01 | Notifications | Notify customers whenever their order status changes. |
| S-02 | Stock alerts | Notify product managers when one of their products goes out of stock. |
| S-03 | Limited-time offers | Let product managers set the start and end dates of their promotions. |
| S-04 | AI assistant | Answer customers’ questions about products and help them find items. |
| S-05 | Order history | Let customers view their past orders. |
| S-06 | Image search | Find products similar to the one shown in a photo supplied by the customer. |
| S-07 | Smart filters | Suggest filters based on the customer’s request. |
| S-08 | Personalized storefront | For customers who sign in with Google, tailor the products shown to their purchase history on SoukConnect. |

### 2.3. Could have — Optional features

#### Features to implement if time permits

| ID | Feature | Requirement |
| --- | --- | --- |
| C-01 | Recommendations | Suggest products based on the customer’s preferences. |
| C-02 | Product description assistance | Generate a draft product description from a photo and submit it to the product manager for review. |
| C-03 | Shopping assistant | Suggest products in response to a request, such as a list of ingredients for a cake. Add the suggested items to the cart only after the customer confirms. |
| C-04 | Native mobile app | Offer a native mobile app alongside the web application. |
| C-05 | International sales | Support international sales and delivery. |
| C-06 | Delivery fleet | Manage SoukConnect’s own delivery fleet. |
| C-07 | Autonomous purchases and payments | Allow AI to make purchases or payments without customer confirmation. |

#### Additional features selected for consideration

| ID | Feature | Requirement |
| --- | --- | --- |
| C-08 | Group purchases | Combine deliveries for orders in the same area to reduce fees, subject to the delivery partner’s terms. |
| C-09 | Product comparison | Let customers compare products with the help of the AI assistant. |
| C-10 | Shared lists | Let multiple people contribute to a shared cart, for example when planning an event. |
| C-11 | Recurring orders | Let customers schedule weekly or monthly orders. Each order requires advance payment. Cash on delivery is unavailable for recurring orders. |
| C-12 | Inventory forecasting | Use the AI assistant to help product managers anticipate restocking needs. |
| C-13 | Live shopping | Showcase products and promotions during a live presentation and let customers place orders while watching. |
| C-14 | External chatbot integration | Connect SoukConnect to the customer’s preferred chatbot if it supports the integration and the necessary permissions have been granted. |
| C-15 | Voice conversations | Let customers talk to the AI assistant by voice. |
| C-16 | Virtual try-on | Use photos supplied by customers to preview how an item would look on them. |

### 2.4. Won’t have — Exclusions from the first release

There are no additional exclusions at this stage. The Must, Should, and Could
priorities determine the order of implementation.

## 3. Glossary and operating conditions

### 3.1. Glossary

| Term | Definition |
| --- | --- |
| Product manager | A person responsible for their products, inventory, and related orders. |
| Customer | A person who browses the catalog and places orders. |
| SKU | A stock keeping unit, a unique code for a product variant, such as a garment in a particular size and color. |
| Shopping cart | The list of items a customer selects before confirming an order. |
| Order | A confirmed purchase with a reference number, amount, and status. |
| COD | Cash on delivery. The customer pays when the order arrives. |
| Back office | The area of the platform where authorized users manage operations. |
| Refund | The return of all or part of a payment after approval of a refund request. |

### 3.2. Confirmed operating conditions

- Customers must have an account to place an order.
- An external delivery partner delivers orders and updates delivery statuses.
- An external payment provider processes online payments.

### 3.3. Refunds for items not received

A customer can request a refund when all three conditions are met.

- The customer has already paid some or all of the order amount.
- The customer has not received the product.
- The delivery partner confirms that the customer did not receive the product.

Responsibility for approving requests and issuing refunds remains undecided
(see section 8.2).

## 4. Actors and use case diagram

### 4.1. Actors and responsibilities

| Actor | Responsibilities |
| --- | --- |
| Customer | Browses products, places orders, tracks deliveries, confirms receipt, and contacts support when needed. |
| Product manager | Manages products and inventory, processes orders for their products, and hands prepared orders to the delivery partner. |
| Support agent | Investigates reported issues and helps customers resolve them. |
| Administrator | Manages the platform and access rights and resolves technical issues. |
| Delivery partner | Collects prepared orders, updates delivery statuses, and confirms when a customer has not received a product. |
| Bank or payment provider | Processes online payments and reports transaction results to SoukConnect. |

### 4.2. UML diagram

This version of the document does not include the UML use case diagram.
Section 5 describes the use cases and their relationships.

## 5. Use cases

The tables below describe the use cases represented in the diagram. Section 2
also covers additional features.

### 5.1. Account, shopping cart, and checkout

| ID | Use case | Actor or system | Description |
| --- | --- | --- | --- |
| UC-01 | Register | Customer | Create an account by providing the required information. |
| UC-02 | Sign in | Customer | Access the account with valid credentials. |
| UC-03 | Browse the catalog | Customer | Browse products and view product details. |
| UC-04 | Add an item to the cart | Customer | Select an item and a quantity available in stock. |
| UC-05 | Check stock | System | Check whether the requested quantity is available when the customer adds an item to the cart. |
| UC-06 | Report insufficient stock | System | Notify the customer if the requested quantity exceeds available stock. |
| UC-07 | Remove an item from the cart | Customer | Remove an item from the cart. The system recalculates the total. |
| UC-08 | Confirm the order | Customer | Confirm the cart contents, delivery details, and payment method. |
| UC-09 | Enter delivery details | Customer | Provide the information required for delivery. |
| UC-10 | Choose a payment method | Customer | Choose between cash on delivery and online payment. |
| UC-11 | Process an online payment | Customer and payment provider | The customer initiates the payment. The provider processes the transaction and reports the result to SoukConnect. |

**Relationships between use cases**

- Adding an item to the cart (UC-04) includes a stock check (UC-05). The system
  reports insufficient stock (UC-06) only if the requested quantity is unavailable.
- Confirming an order (UC-08) includes entering delivery details (UC-09) and
  choosing a payment method (UC-10). Online payment processing (UC-11) applies
  only when the customer selects that method.

### 5.2. Back office and delivery

| ID | Use case | Actors | Description |
| --- | --- | --- | --- |
| UC-12 | Sign in to the back office | Product manager or administrator | Access the management tools available to the user’s role. |
| UC-13 | View inventory | Product manager | Check stock levels for their products. |
| UC-14 | Update inventory | Product manager | Update the quantities available for sale. |
| UC-15 | Manage products | Product manager | Add, edit, or remove their products. |
| UC-16 | Hand over an order for delivery | Product manager and delivery partner | The product manager hands the prepared order to the delivery partner. |
| UC-17 | Manage the back office | Administrator | Manage platform operations and access rights. |
| UC-18 | Access the database | Administrator | View the data needed to administer the platform, subject to the administrator’s access rights. |
| UC-19 | Resolve a technical issue | Administrator | Investigate and resolve a technical problem. |
| UC-20 | Update delivery status | Delivery partner | Update the status as the delivery progresses. |
| UC-21 | Confirm non-receipt | Delivery partner | Confirm that the customer did not receive the product. |

Managing the back office (UC-17) includes accessing the necessary data (UC-18).

### 5.3. Order tracking, receipt, and support

| ID | Use case | Actors | Description |
| --- | --- | --- | --- |
| UC-22 | Track an order | Customer | Check the order’s progress through delivery. |
| UC-23 | Confirm receipt | Customer | Confirm that the product has arrived. |
| UC-24 | Request a refund | Customer | Request a refund of an amount already paid once the delivery partner confirms non-receipt. |
| UC-25 | Contact support | Customer and support agent | Discuss a problem the customer has encountered. |
| UC-26 | Handle a customer issue | Support agent | Investigate the reported issue and help the customer resolve it. |

## 6. Business rules

### 6.1. Accounts and access rights

- **RG-01** — Customers must have an account to place an order. They can access
  only their own data and orders.
- **RG-02** — Each user’s role determines which data they can access and which
  actions they can perform.

### 6.2. Shopping cart, inventory, and checkout

- **RG-03** — The quantity ordered must be greater than zero and cannot exceed
  available stock. The system checks stock before order confirmation.
- **RG-04** — The system recalculates the cart total whenever a customer adds
  or removes an item or changes a quantity.
- **RG-05** — To confirm an order, the customer must have at least one item
  in the cart, provide valid delivery details, and select a payment method.

### 6.3. Payment

- **RG-06** — The system marks an online payment as successful only after
  the payment provider confirms it.
- **RG-07** — Customers who choose COD pay when the order arrives.

### 6.4. Delivery, refunds, and support

- **RG-08** — The product manager hands the prepared order to the delivery
  partner, who updates the delivery status.
- **RG-09** — Customers can confirm receipt only after receiving the product.
- **RG-10** — A refund can cover only an amount already paid. The delivery
  partner must have confirmed that the customer did not receive the product.
- **RG-11** — Support agents handle customer issues. Administrators handle
  technical issues.

## 7. Data and regulatory compliance

SoukConnect must comply with applicable Moroccan regulations, including
Law No. 09-08 on the processing of personal data [2] and the applicable
provisions of Law No. 05-20 on cybersecurity [1].

For each processing activity, document what data is collected, why it is
processed, who receives it, and how long it is retained. This review must cover
data processing related to Google accounts, purchase history, photos, and
interactions with assistants.

## 8. Acceptance criteria and open decisions

### 8.1. Acceptance criteria

A feature can be accepted only when it meets all four conditions.

- It meets the specifications and follows the business rules.
- It complies with applicable standards and regulatory requirements.
- All tests in the validation procedure have been run and have passed.
- The results have been documented and approved by the person responsible for validation.

Any feature that fails to meet these criteria must be corrected and retested
before acceptance.

### 8.2. Open decisions

| Topic | Decision needed |
| --- | --- |
| Refunds (RG-10) | Determine who approves refund requests and who issues refunds. |
| External chatbots (C-14) | During design, identify compatible services and the features available through each one. ChatGPT and Claude are under consideration [3, 4]. |

## References

- [1] Law No. 05-20 on cybersecurity, published in Morocco’s Official Gazette.
- [2] CNDP — Guidelines for website compliance with Law No. 09-08.
- [3] OpenAI — Connecting an MCP server to ChatGPT.
- [4] Claude — Custom connectors using MCP.
