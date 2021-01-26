Nile's core idea is to publish a repository of shops in a [decentralized starge](./Decentralized-storage), including the contact and payment information of the sellers. The communication between users and sellers starts in the Nile app (the order is created by the app locally) but ends in a third-party messaging application (the order is sent e.g. via Telegram). In this way it becomes impossible for Nile to read orders or put fees on them.

## Communication

### Third-party communication
Nile doesn't offer a messaging service, so the communication between users and sellers needs to happens outside of the Nile ecosystem. Contact information about the seller is in the shop file; the Nile Application creates a smart link for each of the contact information: for example if the seller has set up a Whatsapp account, Nile creates a "Send Order on Whatsapp" button that uses Whatsapp's link https://wa.me/SELLER_NUMBER?text=ORDER. Same thing happens for each contact information.

### SaaS
Nile offers an advanced application for the sellers called Shop-As-A-Service or "SaaS". While traditional Nile shops don't have a communication protocol (because they live in the browser and Nile itself doesn't have one) SaaS are hosted application (that the seller has to host) so can receive messages directly from the user. Using a SaaS enables advanced features, you can read more about it in the ["services"](./Services) section.

## Payments
All payment transactions in the Nile Application are between the user and the seller. The seller needs to set up her payment button on the supported payment gateways and then save the the necessary information in the shop file. The user will be able to choose between al the available payment options for that shop.