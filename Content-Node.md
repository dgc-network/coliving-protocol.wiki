Content Node
A Coliving Content Node maintains the availability of content on Coliving's decentralized network. The information stored includes Coliving user metadata, and files content. The content is backed by either aws S3 or a local directory.

To blacklist content on an already running node:

Export the keys delegatePrivateKey, contentNodeEndpoint, and discoveryNodeEndpoint in your terminal
$ export delegatePrivateKey='your_private_key'
$ export contentNodeEndpoint='http://content_node_endpoint'
$ export discoveryNodeEndpoint='http://discovery_node_endpoint'
Run the script scripts/updateContentBlacklist.sh. Refer to the script for usage!
