# Introduction
Nile's architecture was shaped by the ethical vision of the platform:
* Privacy based: P2P Encrypted communication. Nile cannot gather any information about users and orders.
* Free: Nile allow the sellers to set up their own payment methods, the users pay them directly, no middle-man means no commissions. Also, the sellers join the platform for free.
* Pragmatic: blockchains live in a reality far away from the one of the average shop owner, the architecture is based on standard web technologies and IPFS: users and sellers don't need to know what is a cryptowallet to get started.

# Entities
Nile has the following entities:

## 1. Client
The client is the app that the final user uses to browse Nile. The client parse shops information into a user friendly graphical user interface.


## 2. Shop
The shop is the app that the seller uses to create and manage her shop. It is composed by a set of properties (for example products) published on the [decentralized storage](./Decentralized-Storage). There are three ways to join nile as a shop.

### Shop-As-A-WebApp
The in-browser shop allow the seller to create the shop in minutes. The communication between the user and the seller takes places via third-party services; checkout the section ["SaaW"](./SaaW).

### Shop-As-A-Service
The SAAS needs to be hosted on a server. It allows the seller to communicate with the user through the Nile application enabling advanced features; checkout the section ["SaaS"](./Saas).

### Cross-Shops
Cross-Shops are shops from existing ecommerce platforms, read the section ["Federation"](./Federation) to learn more about them.

## 3. City instance
The city instance is the server (one in each city) that the Nile administrator of the city use to manage the enrolled shops. Nile is composed by multiple city instances creating a federation. Each time a new shop joins the network the information is propagated by the city instance.
Nile can run even if city instances are offline because the information about shops and city instances is stored on a decentralized storage.