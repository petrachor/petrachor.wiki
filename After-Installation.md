### Backup Your Private Keys

During the installation you created a Petrachor account. A private key was also created, and that private key is what allows you to prove ownership of your account. If you lose your private key, or the password you assigned to that private key, you will no longer have access to your Petrachor account including any funds that may reside on that account. Backing up your private key is the best way to make sure you never lose access to your Petra.

If your personal computer has unix based operating system (including Mac OSX), we can use rsync. You can choose any destination for your backup, including a USB Drive or other internal/external drive. For this example we will create a backup in the home directory of your personal computer.

1. Open a terminal window on your personal computer.
2. Copy and paste the appropriate command into the terminal.
* Linux: `rsync -av vmuser@123.123.123.123:/home/source-user/.petrichor/web3/keys /home/target-user/`
3. Replace "source-user" in both locations with your virtual machine username. This is usually "root".
4. Replace the IP address with the public IP address of your virtual machine.
5. Replace "target-user" with your local machine username.

Keep your backup in a safe place. If you copied your keys to a USB drive, a fireproof safe or bank safe would be an ideal location to store the keys.

### Run Petrachor Node In The Background

The best way to run your Petrachor node is by keeping it connected to the network. To do this we will use the application "screen". Screen allows us to start the Petrachor node, move it to the background, and then close the console window, without disconnecting from the Petrachor network.

Screen comes preinstalled on some linux distributions. You can check by running `screen --version`. If it is not installed, execute one of the following commands:
* Debian: `sudo apt install screen` 
* Redhat: `sudo yum install screen`

With screen installed, start screen with the command `screen`

Now that screen is running, you can start the Petrachor node:

Run the Petrachor node with mining. 

Replace the Petrachor Address with the address you would like your staking rewards deposited. It does not need to be an address in your mining wallet: `~/petrachor/build/petrachor/./petrachor -j -m on -a f1abcdefcbe72d0d8052b9e3d4b6324d95941df0`

Enter your Master Passphrase or Key Passphrase to begin mining with each account in the wallet. You will need to repeat the Passphrase for each account that you want to stake with.

OR

Run the Petrachor node without mining: `~/petrachor/build/petrachor/./petrachor -j`

Now that your node is up and running, we can detach from the screen with `Ctrl+a` `d`. This will move the screen to the background and create a new console window. You can use this new console window to interact with your node (see below), or you can close the console window and your Petrachor node will continue running.

To resume the Petrachor node console window, login to your virtual machine and enter `screen -r`.

### Frequently Used Commands - Petrachor RPC

View a list of your accounts:

`~/petrachor/build/petrachor-key/./petrachor-key list`

Sending Petra:

Change the "from" "to" and "value" parameter. Petra has 18 decimal places, and all digits must be included. For example, if you would like to send 100.5 Petra, use the format 100500000000000000000, then [convert](https://www.rapidtables.com/convert/number/decimal-to-hex.html) to hexadecimal 0x572B7B98736C20000.

`curl -X POST --data '{"jsonrpc":"2.0","method":"eth_sendTransaction","params":[{"from": "0xf1abcdefb26ca3b56c3a6a4a698fe944827888ab", "to": "0xf1abcdef1651430f2794be72366c323205a2bf13", "value": "0x572B7B98736C20000"}],"id":1}' 127.0.0.1:8545`

Check your account balance:

`curl -X POST --data '{"jsonrpc":"2.0","method":"eth_getBalance","params":["0xf1abcdef1651430f2794be72366c323205a2bf13", "latest"],"id":1}' 127.0.0.1:8545`

Your balance will be returned in hexadecimal format, so you will probably want to [convert](https://www.rapidtables.com/convert/number/hex-to-decimal.html) it to decimal form.

Most RPC commands can be found here:

[Ethereum RPC Commands](https://github.com/ethereum/wiki/wiki/JSON-RPC)