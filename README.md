# Halftime Café POS

I built and deployed the point-of-sale system used at Halftime Café in Cape Town. Since November 2026, roughly four to five staff have used it daily to take orders, coordinate food and drink preparation, print receipts and hand completed orders to customers. I continue to maintain the system and support the café as its needs change.

**Built with C#, .NET 10, Blazor Server and PostgreSQL 18.** The till runs on a local PC, with Android tablets at the kitchen and barista stations.

![Cashier till with a searchable menu, category filters and an order panel](Halftime-Screenshots/screenshots/01-cashier-till.png)

## How an order moves through the café

**Order #109** in the screenshots is a dine-in order for a Smash Burger and a short hot chocolate. It shows why the system tracks food, drinks and payment separately.

1. **At the till**, the cashier enters both items on one order. The burger goes to the kitchen queue and the hot chocolate goes to the barista queue. Both stations see the same order number.
2. **In the kitchen**, the burger has been marked ready. Kitchen staff can see that the drink is still outstanding. On another ticket, order #108, the chef can see the customer’s steak instructions directly beside the item: *medium rare, creamy mushroom sauce*.
3. **At the barista station**, the hot chocolate is still in the drinks queue. The full-order view shows that the kitchen has already finished the burger.
4. **Back at the till**, the cashier sees `Food 1/1`, `Drinks 0/1` and `Unpaid`. Order #109 stays under **Coming up**. On the same screen, takeaway order #107 is paid and ready, so the cashier can hand it over.

![Cashier order board showing order 109 waiting for a drink and order 107 ready for collection](Halftime-Screenshots/screenshots/02-cashier-orders.png)

<details>
<summary>View the kitchen and barista screens for the same order</summary>

### Kitchen

The food queue shows quantities, preparation notes and time since the order was placed. Staff can mark items ready, mark their part of a ticket ready together, print a ticket or undo a ready action.

![Kitchen queue with steak preparation notes and the completed burger on order 109](Halftime-Screenshots/screenshots/03-kitchen.png)

### Barista

The drinks queue shows the item and size the barista needs to prepare. The full-order panel keeps the rest of the ticket visible so both stations can coordinate handover.

![Barista queue showing the outstanding short hot chocolate on order 109](Halftime-Screenshots/screenshots/04-barista.png)

</details>

## Role-based access

The application uses role checks to control access to its pages. Each staff member’s role determines which screens they can open and which part of an order they handle.

| Role | Screens and responsibilities |
| --- | --- |
| **Cashier** | Uses **Till** and **Orders** to search the menu, enter dine-in, takeaway and Uber Eats orders, record payment, track preparation and hand over completed orders. Takeaway orders are paid before they go to the preparation stations. |
| **Kitchen** | Uses the **Kitchen** screen to prepare food, read item-specific instructions, print tickets and update food readiness. The full-order panel provides context for mixed food and drink orders. |
| **Barista** | Uses the **Barista** screen to prepare drinks by item and size, print tickets and update drink readiness. Food progress remains visible alongside the drinks queue. |
| **Supervisor** | Can open **Till**, **Orders**, **Kitchen**, **Barista** and the **Manager** hub. The hub provides access to reporting, menu configuration and inventory management. |

## Management and reporting

The manager hub brings sales, service and stock information into one place. Supervisors can select a trading period and review takings, revenue excluding VAT, order count, average order value and estimated gross profit. The dashboard also breaks down payments, tips, discounts, voids and recorded waste. Automated email reports give the owners another way to review trading activity.

![Manager overview with date filters, takings, payment breakdown and estimated gross profit](Halftime-Screenshots/screenshots/05-manager-overview.png)

<details>
<summary>Peak times and late-night trading</summary>

The hourly chart and weekday heatmap show when orders come in. The café can configure when its trading day ends. With a 04:00 cutoff, for example, a sale at 00:30 still counts toward the trading day that began the previous morning. This keeps one late shift together in the reports.

![Hourly order volume and heatmap grouped by trading day](Halftime-Screenshots/screenshots/06-peak-times.png)

</details>

<details>
<summary>Menu, pricing and recipes</summary>

Supervisors manage categories, items, prices, sizes, preparation stations and add-ons. A burger side can be a free choice, while oat milk can carry an extra charge and use its own stock. Items can be hidden from the till while preserving their sales history. The menu screen also flags items without recipes so supervisors can see where stock tracking is incomplete.

![Menu management showing item prices, kitchen routing, visibility and add-on options](Halftime-Screenshots/screenshots/07-menu.png)

</details>

<details>
<summary>Ingredient inventory</summary>

The inventory screen tracks ingredients in the units the café uses, including grams, millilitres and individual units. Staff with supervisor access can receive deliveries, adjust quantities, review stock history and filter for ingredients that need attention. Each ingredient has its own low-stock threshold.

![Ingredient inventory showing current quantities, units, low-stock thresholds and adjustment controls](Halftime-Screenshots/screenshots/08-inventory.png)

</details>

## Deployment and engineering decisions

| Component | How it is used |
| --- | --- |
| **Application and database** | The café’s Windows till PC hosts the Blazor Server application and PostgreSQL database. The till and both preparation stations work against the same order records. |
| **Station tablets** | Android tablets run the kitchen and barista views in Fully Kiosk Browser. Each station has its own queue while retaining a view of the complete order. |
| **Receipt printing** | A network receipt printer connects to the café LAN and supports printing from the POS workflow. |
| **Remote management** | Owners can access the application from authorised devices through a private NetBird connection to review figures and update menu items. The station tablets stay on the café LAN. |

I chose local hosting because the café needs to keep taking and preparing orders when its internet connection drops. The till, tablets and printer can continue communicating while the local network is available. A full LAN outage is a separate operational limit: the tablets and network printer need that connection to reach the till.

## My contribution

I designed the order workflow, built the cashier and station interfaces, implemented role-based access, and developed the reporting, menu and inventory features. I also deployed the system on the café’s hardware, integrated receipt printing, set up private remote access for the owners, and continue to deliver updates and support the live installation.

This repository documents the deployed system. The production source code is maintained privately.
