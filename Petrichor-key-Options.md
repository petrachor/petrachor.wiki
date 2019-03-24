Secret-store ("bare") operation modes:

    listbare  List all secret available in secret-store.

    newbare  Generate and output a key without interacting with wallet and dump the JSON.

    importbare [ <file>|<secret-hex> , ... ] Import keys from given sources.

    recodebare [ <uuid>|<file> , ... ]  Decrypt and re-encrypt given keys.

    inspectbare [ <uuid>|<file> , ... ]  Output information on given keys.

    killbare [ <uuid> , ... ]  Delete given keys.

Secret-store configuration:

    --secrets-path <path>  Specify Web3 secret-store path (default: "/home/chicken/.petrichor/web3/keys")

Wallet operating modes:

    createwallet  Create an Ethereum master wallet.

    list  List all keys available in wallet.

    new <name>  Create a new key with given name and add it in the wallet.

    import [<uuid>|<file>|<secret-hex>] <name>  Import keys from given source and place in wallet.

    importwithaddress [<uuid>|<file>|<secret-hex>] <address> <name>  Import keys from given source with given address and place in wallet.

    export [ <address>|<uuid> , ... ]  Export given keys.

    inspect [ <address>|<name>|<uuid>|<brainwallet> ] ...  Print information on the given keys.

    kill [ <address>|<uuid>, ... ]  Delete given keys.

Brain wallet operating modes:

WARNING: Brain wallets with human-generated passphrasses are highly susceptible to attack. Don't use such a thing for
anything important.

    newbrain [ <name>|-- ]  Create a new 13-word brain wallet; argument is the name or if --, do not add to wallet.

    importbrain <name>  Import your own brain wallet.

Brainwallets are specified as: brain((#<HD-index>):<brain-phrase>), e.g. brain:PASSWORD.
Wallet configuration:

    --wallet-path <path>  Specify Ethereum wallet path (default: "/home/chicken/.petrichor/keys.info")

    -m, --master <passphrase>  Specify wallet (master) passphrase.

Transaction operating modes:

    decode ( [ <hex>|<file> ] )  Decode given transaction.

    sign [ <address>|<uuid>|<file>|<brainwallet> ] ( [ <hex>|<file> , ... ] )  (Re-)Sign given transaction.

Transaction specification options (to be used when no transaction hex or file is given):

    --tx-dest <address>  Specify the destination address for the transaction to be signed.

    --tx-data <hex>  Specify the hex data for the transaction to be signed.

    --tx-nonce <n>  Specify the nonce for the transaction to be signed.

    --tx-gas <n>  Specify the gas for the transaction to be signed.

    --tx-gasprice <wei>  Specify the gas price for the transaction to be signed.

    --tx-value <wei>  Specify the value for the transaction to be signed.

Transaction signing options:

    --force-nonce <n>  Override the nonce for any transactions to be signed.

Encryption configuration:

    --kdf <kdfname>  Specify KDF to use when encrypting (default: scrypt)

    --kdf-param <name> <value>  Specify a parameter for the KDF.

    --lock <passphrase>  Specify passphrase for when encrypting a (the) key.

    --hint <hint>  Specify hint for the --lock passphrase.

Decryption configuration:

    --unlock <passphrase>  Specify passphrase for a (the) key.

Key generation configuration:

    --no-icap  Don't bother to make a direct-ICAP capable key.

General Options:

    -v,--verbosity <0 - 9>  Set the log verbosity from 0 to 9 (default: 8).

    -V,--version  Show the version and exit.

    -h,--help  Show this help message and exit.
