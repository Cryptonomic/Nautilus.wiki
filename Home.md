# Nautilus

Nautilus provides a set of resilient and globally-distributed blockchain deployments.

We will soon provide full stack deployments of Tezos and other platforms on demand.

## Tezos Alpha

We have launched a Nautilus deployment of a set of Tezos alphanet nodes for the community's use. Our intention is to provide stable, monitored nodes to foster active development as Tezos gets closer to being live. The standard Tezos alphanet RPC interface is deployed at http://nautilus.cryptonomic.tech:8732/tezos/alphanet/. 

The deployment supports load balancing over our nodes as well as rate limiting. Any sufficiently motivated attacker should be able to DDoS the nodes so we ask people to refrain from attacking the network until we hit our beta stage. At the moment, we support twenty RPC calls per second. 

We expect a fair amount of turbulence as both our infrastructure and the Tezos codebase are under active development. If you find yourself using Nautilus substantially and encounter issues, please join our Riot channel by contacting us on Riot or over email at api@cryptonomic.tech.

Coming soon
- HTTPS support
- Interface for Cryptonomic's stable internal Tezos network.
- Integration with other Cryptonomic tools, i.e. Conseil and Aronax.

Longer term plans
- Spawning up custom Tezos networks on demand
- Dynamic resizing of Nautilus deployments.