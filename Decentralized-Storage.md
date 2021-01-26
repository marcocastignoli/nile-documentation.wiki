Nile saves products, shops and cities information on IPFS, in order to understand the following section we suggest you to read [this article](https://docs.ipfs.io/concepts/what-is-ipfs/) from the IPFS documentation.

## Introduction
When you publish something on IPFS you receive in exchange an hash. This hash is an unique key that given back to IPFS returns the linked file. The Nile Repository is one key-value file comprehending all the registered city instances, the key is the code of the city ("milan") and the value is the hash (QmbFMke1KXqnYyBBWxB74N4c5SBnJMVAiMNRcGu6x1AwQH) linked to the city's shops list. And again, the city's shops list is a key-value file containing as key the code of the shop (its name) and as value the hash linked to the shop information.
The client initially fetch the Nile repository and then browse cities and shops downloading each time their content from IPFS. In the following paragraph you can see how we create the Nile Repository using IPFS.

## A tree of hashes!
Every shop publishes its information (following the [Nile Product Protocol](./Nile-product-protocol)) in a decentralized storage getting back a unique identifier for that information.
```bash
$ ipfs add shop_information.json
> shop_information.json added, the unique identifier is QmZtmD2qt6fJot32nabSP3CUjicnypEBz7bHVDhPQt9aAy
```
The unique identifier is then used to register the shop in an city instance. Once the city instance receives the shop's unique identifier it saves it in a list containing all the shops and their corresponding unique identifier
```json
{
  "shop1": "QmZtmD2qt6fJot32nabSP3CUjicnypEBz7bHVDhPQt9aAy",
  "shop2": "Ah88HnGyguyGG670U444EBuhhfGY690Ngff54fGhBv864V",
  "shop3": "neuIUH75FhghguygUG8780HBkpoij53ggGYIV7876fF6th"
}
```
This list is then, again, published in a decentralized storage getting back a another unique identifier that points to this list.
```bash
$ ipfs add instance_shopslist.json
> instance_shopslist.json added, the unique identifier is jhGYG7hc78y234y2n42HYGD89n9nyHgg67BBFF7687gG63
```
Finally we, as **Nile foundation**, will create a repository of all the _certified_ city instances. So, again, each city instance will be listed in a file and the published in a decentralized storage.

So, to recap. Lets start from the end, the repository of city instances:
 ```json
{
  "city_instance1": "jhGYG7hc78y234y2n42HYGD89n9nyHgg67BBFF7687gG63",
  "city_instance2": "mtwirsqawjuoloq2gvtyug2tc3jbf5htm2zeo4rsknfiv3",
  "city_instance3": "7hc78y234y2oloqn42ioH3jbf5htm2zeo4rsknfivdp46a"
}
```
If we ask to decentralized storage to get the file related to "city_instance1" we should receive:
```json
{
  "shop1": "QmZtmD2qt6fJot32nabSP3CUjicnypEBz7bHVDhPQt9aAy",
  "shop2": "Ah88HnGyguyGG670U444EBuhhfGY690Ngff54fGhBv864V",
  "shop3": "neuIUH75FhghguygUG8780HBkpoij53ggGYIV7876fF6th"
}
```
Finally, following the unique identifier of "shop1" we should get the shop_information.json that we published at the beginning!