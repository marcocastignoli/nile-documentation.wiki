Nile offers advanced features for the sellers that choose to use the Shop-As-A-Service, to learn more about SaaS read [this section](./Saas).

## Live communication
The basic idea behind Nile Services is live communication between the user and the seller, the Nile App connects to the websocket server of the SaaS.

## Live Components
The seller can use multiple Live Components to establish an interactive communication channel with the user. Each component has two views: one for the seller called _backend_, and one for the user called _frontend_. Both views allows the entities to send and receive information through the WebSocket connection. Here are the main components:

### Interactive Notification
Allows the seller to send an interactive notification to the user, it can contain text and multimedia items. The user can choose different options or enter a custom text as a response. Useful for fast feedback.

### Chat
Allows the seller and the user to chat.

### Timer
Allows the seller to set and update a timer that the user can see and add to the her calendar.

### GPS
Allows the seller to select a device from which streaming the live position to the user.