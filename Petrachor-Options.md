Wallet usage:

    account list  List all keys available in wallet.

    account new	Create a new key and add it to the wallet.

    account update [<uuid>|<address> , ... ]  Decrypt and re-encrypt given keys.

    account import [<uuid>|<file>|<secret-hex>]	Import keys from given source and place in wallet.

Client mode (default):

    -j,--json-rpc  Enable JSON-RPC server (default: off).

    --ipc  Enable IPC server (default: on).

    --no-ws  Disable Websocket API (default: on).

    --wsport Set Websocket API port (default: 8546).

    --pruning Enable State pruning (default: off).
    
    --pruning-range Set the blocks range when the states are pruned (default: 1024 blocks).

    --ipcpath Set .ipc socket path (default: data directory)

    --admin-via-http  Expose admin interface via http - UNSAFE! (default: off).

    --no-ipc  Disable IPC server.

    --json-rpc-port <n>  Specify JSON-RPC server port (implies '-j', default: 8545).

    --rpccorsdomain <domain>  Domain on which to send Access-Control-Allow-Origin header.

    --admin <password>  Specify admin session key for JSON-RPC (default: auto-generated and printed at start-up).

    -K,--kill  Kill the blockchain first.

    -R,--rebuild  Rebuild the blockchain from the existing database.

    --rescue  Attempt to rescue a corrupt database.

    -s,--import-secret <secret>  Import a secret key into the key store.

    --master <password>  Give the master password for the key store. Use --master "" to show a prompt.

    --password <password>  Give a password for a private key.

Client transacting:

    --ask <wei>  Set the minimum ask gas price under which no transaction will be mined (default 20000000000 ).

    --bid <wei>  Set the bid gas price to pay for transactions (default 20000000000 ).

    --unsafe-transactions  Allow all transactions to proceed without verification. EXTREMELY UNSAFE.

Client mining:

    -a,--address <addr>  Set the author (mining payout) address to given address (default: auto).

    -m,--mining <on/off/number>  Enable mining, optionally for a specified number of blocks (default: off).

Client networking:

    --client-name <name>  Add a name to your client's version string (default: blank).

    --bootstrap  Connect to the default Petrachor peer servers (default unless --no-discovery used).

    --no-bootstrap  Do not connect to the default Petrachor peer servers (default only when --no-discovery is used).

    -x,--peers <number>  Attempt to connect to a given number of peers (default: 11).

    --peer-stretch <number>  Give the accepted connection multiplier (default: 7).

    --public-ip <ip>  Force advertised public IP to the given IP (default: auto).

    --listen-ip <ip>(:<port>)  Listen on the given IP for incoming connections (default: 0.0.0.0).

    --listen <port>  Listen on the given port for incoming connections (default: 30303).

    -r,--remote <host>(:<port>)  Connect to the given remote host (default: none).

    --port <port>  Connect to the given remote port (default: 30303).

    --network-id <n>  Only connect to other hosts with this network id.

    --upnp <on/off>  Use UPnP for NAT (default: on).

    --peerset <list>  Space delimited list of peers; element format: type:publickey@ipAddress[:port].
        Types: default		Attempt connection when no other peers are available and pinning is disabled.

               required		Keep connected at all times.

    --no-discovery  Disable node discovery, implies --no-bootstrap.

    --pin  Only accept or connect to trusted peers.

    --hermit  Equivalent to --no-discovery --pin.

    --sociable  Force discovery and no pinning.

General Options:

    -d,--db-path,--datadir <path>  Load database from path (default: "/home/user/.petrichor").

    -v,--verbosity <0 - 9>  Set the log verbosity from 0 to 9 (default: 8).

    -V,--version  Show the version and exit.

    -h,--help  Show this help message and exit.