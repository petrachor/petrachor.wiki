### Backup Your Private Keys

During the installation you created a Petrichor account. A private key was also created, and that private key is what allows you to prove ownership of your account. If you lose your private key, or the password you assigned to that private key, you will no longer have access to your Petrichor account including any funds that may reside on that account. Backing up your private key is the best way to make sure you never lose access to your Petra.

If your personal computer has unix based operating system (including Mac OSX), we can use rsync. You can choose any destination for your backup, including a USB Drive or other internal/external drive. For this example we will create a backup in the home directory of your personal computer.

1. Open a terminal window on your personal computer.
2. Copy and paste the appropriate command into the terminal.
* Linux: `rsync -av vmuser@123.123.123.123:/home/vmuser/.petrichor/web3/keys /home/localuser/`
* Mac: `rsync -av vmuser@123.123.123.123:/home/vmuser/.petrichor/web3/keys /User/localuser/`
3. Replace "vmuser" in both locations with your virtual machine username. This is usually "root".
4. Replace the IP address with the public IP address of your virtual machine.
5. Replace "localuser" with your local machine username.

Keep your backup in a safe place. If you copied your keys to a USB drive, a fireproof safe or bank safe would be an ideal location to store the keys.

### Run Petrichor Node In The Background

The best way to run your Petrichor node is by keeping it connected to the network. To do this we will use the application "screen". Screen allows us to start the Petrichor node, move it to the background, and then close the console window, without disconnecting from the Petrichor network.

Screen comes preinstalled on some linux distributions. You can check by running `screen --version`. If it is not installed, execute one of the following commands:
* Debian: `sudo apt install screen` 
* Redhat: `sudo yum install screen`

With screen installed, start screen with the command `screen`

Now that screen is running, you can start the Petrichor node:

Run the Petrichor node without mining: `~/petrichor/build/petrichor./petrichor --json-rpc-port 3302 --listen 30303 -v 8`

OR

Run the Petrichor node with mining. Make sure to replace the address with your Petrichor address: `~/petrichor/build/petrichor./petrichor --json-rpc-port 3302 --mining on -a f1abcdefcbe72d0d8052b9e3d4b6324d95941df0 --listen 30303 -v 8`

Enter your Master Passphrase and Key Passphrase (if applicable) to begin mining with all accounts in the wallet.

Now that your node is up and running, we can detach from the screen with `Ctrl+a` `d`. This will move the screen to the background and create a new console window. You can use this new console window to interact with your node (see below), or you can close the console window and your Petrichor node will continue running.

To resume the Petrichor node console window, login to your virtual machine and enter `screen -r`.

### Frequently Used Commands - Petrichor RPC

View a list of your accounts:

`~/petrichor/build/petrichor-key/./petrichor-key list`

Sending Petra:

Change the "from" "to" and "value" parameter. Petra has 18 decimal places, and all digits must be included. For example, if you would like to send 100.5 Petra, use the format 100500000000000000000, then [convert](https://www.rapidtables.com/convert/number/decimal-to-hex.html) to hexadecimal 572B7B98736C20000.

`curl -X POST --data '{"jsonrpc":"2.0","method":"eth_sendTransaction","params":[{"from": "0xf1abcdefb26ca3b56c3a6a4a698fe944827888ab", "value": "0x572B7B98736C20000", "to": "0xf1abcdef1651430f2794be72366c323205a2bf13"}],"id":1}' 127.0.0.1:8545`

Check your account balance:

`curl -X POST --data '{"jsonrpc":"2.0","method":"eth_getBalance","params":["0xf1abcdef1651430f2794be72366c323205a2bf13", "latest"],"id":1}' 127.0.0.1:8545`

Your balance will be returned in hexadecimal format, so you will probably want to [convert](https://www.rapidtables.com/convert/number/hex-to-decimal.html) it to decimal form.

Most RPC commands can be found here:

[Ethereum RPC Commands](https://github.com/ethereum/wiki/wiki/JSON-RPC)