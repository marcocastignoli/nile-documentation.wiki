**Warning! The protocol is still in alpha phase, expect great changes**

The Shop Products file is an array of objects (each object is a product) structured like this:

* **name** String: the title of the product
* **image** String: url or base64 of the product image
* **tags** Array<String>: list of categories of the product
* **price** ?Float: optional field containing the price of the product.
* **variants** <Array\<Object\>>: the variants of the product structured like this:
  * **name** String: the title of the product variant
  * **image** String: url or base64 of the product variant
  * **price** ?Float: optional field containing the price of the product variant