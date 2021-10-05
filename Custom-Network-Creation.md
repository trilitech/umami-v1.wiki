Umami connects to public nodes of the Tezos blockchain (mainnet or testnets) to exchange data. Some of the public nodes could be non-responding. I these cases Umami tries other nodes. 

If you want Umami to connect only to a specific (or private/custom) node, you can write you own network configuration.

There are two settings:
- Mezos URL: our servers. A way to access data not easily accessible from a node. Usually you don't want to change this url.
- Node URL: the node Umami sends your operations to and where it checks your balances

## Change network configuration by adding a custom network

Go to Settings > CHAIN/NETWORK > Add custom network

input the following configuration.

- Mezos URL: `https://api.umamiwallet.com/mainnet`
- Node URL: `<the node of you choice>`

As an example, here are a few public nodes Umami usually connects to on mainnet.

```
https://mainnet.smartpy.io/
https://mainnet-tezos.giganode.io
https://api.tez.ie/rpc/mainnet/
https://rpc.tzbeta.net/
https://teznode.letzbake.com
https://mainnet.tezrpc.me/
```

Then be sure to have this network selected by checking it.

see the screen below as an example

![image](/uploads/5b598932b300d22e9359dc38524bb6a6/image.png)