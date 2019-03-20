### Frequently Used Commands You Should Know

Sending Petra:

Change the "from" "to" and "value" parameter. Petra has 18 decimal places, and all digits must be included. For example, if you would like to send 100.5 Petra, use the format 100500000000000000000, then convert to hex 572B7B98736C20000.

`curl -X POST --data '{"jsonrpc":"2.0","method":"eth_sendTransaction","params":[{"from": "0xf1abcdefb26ca3b56c3a6a4a698fe944827888ab", "value": "0x572B7B98736C20000", "to": "0xf1abcdef1651430f2794be72366c323205a2bf13"}],"id":1}' 127.0.0.1:3302`

Check your account balance:

`curl -X POST --data '{"jsonrpc":"2.0","method":"eth_getBalance","params":["0xf1abcdef1651430f2794be72366c323205a2bf13", "latest"],"id":1}' 127.0.0.1:3302`

All RPC commands can be found here:

[Ethereum RPC Commands](https://github.com/ethereum/wiki/wiki/JSON-RPC)