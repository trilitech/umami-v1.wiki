Umami requires a stable connection to a publicly available Tezos node. It may happen that such nodes may be experiencing downtime--to avoid downtime in Umami, we designed Umami to be flexible in its dependence on nodes.

If you want Umami to connect only to a specific node, you can specify you own network configuration.

There are two settings you need to specify:
- Mezos URL: our specialized back-end servers; a way to access data not easily accessible from a node. We recommend that you keep this setting as-is.
- Node URL: the Tezos public node; this is where you may specify a specific node for Umami to use.

## Change network configuration by adding a custom network

1. Go to Settings > CHAIN/NETWORK > Add custom network
2. Input the following configuration.

    - Mezos URL: `https://api.umamiwallet.com/mainnet`
    - Node URL: `<the node of you choice>`

    As an example, here are a few public nodes Umami usually connects to on mainnet:`https://mainnet.smartpy.io/`
<br />
`https://mainnet-tezos.giganode.io`
<br />
`https://api.tez.ie/rpc/mainnet/`
<br />
`https://rpc.tzbeta.net/`
<br />
`https://teznode.letzbake.com`
<br />
`https://mainnet.tezrpc.me/`

3. Then be sure to have this network selected by checking it.

Here's an example:

![Capture_d_écran_2023-01-03_à_11.31.34](uploads/7f0004a163f4b24133aa2ccebb1e41da/Capture_d_écran_2023-01-03_à_11.31.34.png)