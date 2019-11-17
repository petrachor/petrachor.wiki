The Ariel Protocol is a Proof of Stake v4 consensus, improving on problems found in current PoS implementations. Like Bitcoin, our PoS consensus provides probabilistic finality. There are no checkpoints - the chain with the most cumulative difficulty is the canonical chain. Miners can join and leave at anytime, there is no minimum balance required, and staked balances can be spent without restrictions.  By providing rewards to full-node operators and using a predefined, and permanently inflationary issuance schedule, Petrachor establishes a platform with exceptional scalability and long-term security.

The consensus itself is very simple, and works a little bit like Bitcoin's Nakamoto consensus. Each miner creates a hash, and this hash must exceed a certain minimum difficulty. The difficulty constantly adjusts in order to target our 30 minute block time. Unlike Proof of Work, which depends solely on computational power, our miners are rate limited to one hash per second, so that virtually any device can participate in mining and earn block rewards. Petrachor miners must create a hash based on a combination of:
a) the parent block hash
b) the stake modifier
c) the public key of the miner
d) a timestamp that comes after the parent timestamp, but not in the future and
e) a multiplier, which is your staking balance

This hash is generated using the BLS signature scheme and the BLS12-381 elliptic curve, in order to provide a secure random beacon. Once a miner finds a hash meeting the required difficulty, they can sign the block with their BLS private key, and add transactions to the blockchain. Anyone running a full node can easily verify that the block is valid by reproducing a hash of the 5 items listed above.

Speed...
Petrachor is one of the first blockchains to use the BLS signature scheme. One great advantage of BLS is the ability to aggregate signatures. This means that we can implement Layer 2 solutions that handle instant finality, dApp interactions (smart contracts), and scale to billions of transactions per second. This off-chain network can then compress the data and batch a single transaction back to the core chain, keeping the on-chain state size as small as possible.

More detailed information can be found here:
* [A Scalable Proof-of-Stake Blockchain in the Open Setting](https://eprint.iacr.org/2017/656.pdf)