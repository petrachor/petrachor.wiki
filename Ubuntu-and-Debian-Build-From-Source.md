### Create a Virtual Machine Instance:

There are many providers to choose from. <a href="https://m.do.co/c/962820352efd" target="_blank">Digital Ocean</a> is our recommended provider.

Once you have an account, create a Droplet.
* Image: Debian
* Choose a Plan: Standard, 2GB/1CPU
* Choose a datacenter region: Your Choice
* Add your SSH keys (linux: ~/.ssh/id_rsa.pub) or create a new one
* Create the Droplet and and then connect to the console

### Install Dependencies:

`sudo apt update`

`sudo apt install build-essential libleveldb-dev libmicrohttpd-dev cargo`

### Install Cmake:

`wget https://github.com/Kitware/CMake/releases/download/v3.13.3/cmake-3.13.3-Linux-x86_64.tar.gz`

`tar xfvz cmake-3.13.3-Linux-x86_64.tar.gz`

`sudo cp -r cmake-3.13.3-Linux-x86_64/bin /usr/`

`sudo cp -r cmake-3.13.3-Linux-x86_64/share /usr/`

`sudo cp -r cmake-3.13.3-Linux-x86_64/doc /usr/share/`

`sudo cp -r cmake-3.13.3-Linux-x86_64/man /usr/share/`

### Download and Compile the Source Code:

`git clone --recursive https://github.com/petrichor-dev/petrichor.git`

`cd petrichor`

`mkdir build`

`cd build`

`cmake ..`

`cmake --build .` or `make -j2` replace 2 with the number of cpu cores you would like to use.

### Create a new Petrichor wallet:

`cd ~/petrichor/build/petrichor-key`

`./petrichor-key createwallet`

### Create a new Petrichor account:

`./petrichor-key new <account_name>`

### Networking - Only required for mining coins. Sending/Receiving/Syncing do not require open ports.
* Firewall - allow inbound connections from port 30303 UDP and TCP
* Skip if you are using a cloud instance. If you are on a home or office network; on the router, forward port 30303 UDP and TCP to the LAN IP address of your mining device.

### Start the Petrichor node:

`cd ~/petrichor/build/petrichor`

Run the Petrichor node without mining:

`./petrichor --json-rpc-port 3302 --listen 30303 -v 8`

Run the Petrichor node with mining:

Make sure to replace the address with your newly created Petrichor address

`./petrichor --json-rpc-port 3302 --mining on -a f1abcdefcbe72d0d8052b9e3d4b6324d95941df0 --listen 30303 -v 8`

Enter your Master Passphrase and Key Passphrase (if applicable) to begin mining with all accounts in the wallet.

Send Petra to another account. Change the "from" "to" and "value" parameter. Petra has 18 decimal places, and all digits must be included. For example, if you would like to send 100.5 Petra, use the format 100500000000000000000, then convert to hex 572B7B98736C20000.

`curl -X POST --data '{"jsonrpc":"2.0","method":"eth_sendTransaction","params":[{"from": "0xf1abcdefb26ca3b56c3a6a4a698fe944827888ab", "value": "0x2540BE400", "to": "0xf1abcdef1651430f2794be72366c323205a2bf13"}],"id":1}' 127.0.0.1:3302`

Check your account balance:

`curl -X POST --data '{"jsonrpc":"2.0","method":"eth_getBalance","params":["0xf1abcdef1651430f2794be72366c323205a2bf13", "latest"],"id":1}' 127.0.0.1:3302`

All RPC commands can be found here:

[Ethereum RPC Commands](https://github.com/ethereum/wiki/wiki/JSON-RPC)