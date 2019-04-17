### Create a Virtual Machine Instance:

There are many providers to choose from. <a href="https://m.do.co/c/962820352efd" target="_blank">Digital Ocean</a> is has an easy to use interface if you are inexperienced with virtual machines.

If you are using Digital Ocean, create a Droplet.
* Image: Debian
* Choose a Plan: Standard, 2GB/1CPU
* Choose a datacenter region: Your Choice
* Add your SSH key or skip to use a password
* Create the Droplet and and then connect to the console

### Install Dependencies:

`sudo apt update && sudo apt install -y git curl build-essential libleveldb-dev libmicrohttpd-dev cargo`

### Install Cmake:

`wget https://github.com/Kitware/CMake/releases/download/v3.13.3/cmake-3.13.3-Linux-x86_64.tar.gz`

`tar xfvz cmake-3.13.3-Linux-x86_64.tar.gz`

`sudo cp -r cmake-3.13.3-Linux-x86_64/bin /usr/ && sudo cp -r cmake-3.13.3-Linux-x86_64/share /usr/ && sudo cp -r cmake-3.13.3-Linux-x86_64/doc /usr/share/ && sudo cp -r cmake-3.13.3-Linux-x86_64/man /usr/share/`

### Download and Compile the Source Code:

`git clone --recursive https://github.com/petrichor-dev/petrichor.git`

`cd petrichor && mkdir build && cd build && cmake ..`

`cmake --build .` or `make -j2` replace 2 with the number of cpu cores you would like to use.

### Create a new Petrichor wallet:

`~/petrichor/build/petrichor-key/./petrichor-key createwallet`

Use a strong master passphrase. If your wallet is ever compromised, this passphrase will be its only security.

### Create a new Petrichor account:

`~/petrichor/build/petrichor-key/./petrichor-key new <account_name>`

Your master passphrase will secure all accounts inside your wallet. If you do not want a key passphrase, you can safely skip the key passphrase by leaving it blank.

Create additional accounts, by repeating this step.

### Networking - Only required for mining coins. Sending/Receiving/Syncing do not require open ports.
* Firewall - allow inbound connections from port 30303 UDP and TCP
* Skip if you are using a cloud instance. If you are on a home or office network; on the router, forward port 30303 UDP and TCP to the LAN IP address of your mining device.

### Start the Petrichor node:

Run the Petrichor node without mining: `~/petrichor/build/petrichor/./petrichor -j --listen 30303 -v 8`

OR

Run the Petrichor node with mining. 

Replace the Petrichor Address with the address you would like your staking rewards deposited. It does not need to be an address in your mining wallet: `~/petrichor/build/petrichor/./petrichor -j --mining on -a f1abcdefcbe72d0d8052b9e3d4b6324d95941df0 --listen 30303 -v 8`

Enter your Master Passphrase and or Key Passphrase to begin mining with each account in the wallet. You will need to repeat the Master Passphrase and or Key Passphrase for each account that you want to stake with.