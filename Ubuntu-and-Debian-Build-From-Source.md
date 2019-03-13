Install Dependencies:

`sudo apt update`

`sudo apt install build-essential libleveldb-dev libmicrohttpd-dev g++ cargo`

Install Cmake:

`wget https://github.com/Kitware/CMake/releases/download/v3.13.3/cmake-3.13.3-Linux-x86_64.tar.gz`

`tar xfvz cmake-3.13.3-Linux-x86_64.tar.gz`

`cd cmake-3.13.3-Linux-x86_64`

`sudo cp -r bin /usr/`

`sudo cp -r share /usr/`

`sudo cp -r doc /usr/share/`

`sudo cp -r man /usr/share/`

Download the Source Code:

`git clone --recursive https://github.com/petrichor-dev/petrichor.git`

`cd petrichor-dev`

`mkdir build`

`cd build`

`cmake ..`

`cmake --build .` or `make -j2` replace 2 with the number of cpu cores you would like to use.

To begin syncing and using Petrichor:

`cd ~/petrichor/build/petrichor-key`

Create a new Petrichor wallet:

`./petrichor-key createwallet`

Create a new Petrichor account:

`./petrichor-key new <account_name>`

Networking
* Router - forward port 30303 to the LAN IP of your mining device
* Firewall - allow inbound connections from port 30303

You can now begin syncing the blockchain, and mining:

`cd ~/petrichor/build/petrichor`

Make sure to replace the address with your newly created Petrichor address:

`./petrichor --json-rpc-port 3302 --mining on --rpccorsdomain "*" -a f1abcdefcbe72d0d8052b9e3d4b6324d95941df0 --listen 30303 -v 8`

Send Petra to another account:

`curl -X POST --data '{"jsonrpc":"2.0","method":"eth_sendTransaction","params":[{"from": "0xf1eb6297b26ca3b56c3a6a4a698fe944827888ab", "value": "0x2540BE400", "to": "0xf1cc4c2d1651430f2794be72366c323205a2bf13"}],"id":1}' 127.0.0.1:3302`

Check your account balance:

`curl -X POST --data '{"jsonrpc":"2.0","method":"eth_getBalance","params":["0xf1cc4c2d1651430f2794be72366c323205a2bf13", "latest"],"id":1}' 127.0.0.1:3302`

All RPC commands can be found here:

[Ethereum RPC Commands](https://github.com/ethereum/wiki/wiki/JSON-RPC)