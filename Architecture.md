Nile has the following entities:
* Client: is the app that the final user uses to browse Nile. The client parse shops information into a user friendly graphical user interface.
* Shop: is the app that the seller uses to create and manage her shop. It is composed by a set of properties (for example products). There are two ways to create a shop.
  * In-browser: the in-browser shop allow the seller to create the shop in minutes. The communication between the user and the seller takes places via third-party services.
* Instance: is the server that the Nile administrator use to manage the enrolled shops. Nile is composed by multiple instances creating a federation. Each time a new shop joins the network the information is propagated by the instance.