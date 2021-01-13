The Ariel Protocol is a Proof of Stake v4 consensus, improving upon problems found in current PoS implementations. Like Bitcoin, our PoS consensus provides probabilistic finality. There are no checkpoints - the chain with the most cumulative difficulty is the canonical chain. Miners can join and leave at any time, there is no minimum balance required, and staked balances can be spent without restrictions. By providing rewards to full-node operators and using a fixed reward schedule, Petrachor establishes a platform with exceptional scalability and long-term security.
The consensus itself is very simple, and works like Bitcoin's Nakamoto consensus. Each miner creates a hash that includes a combination of:

1. a timestamp that comes after the parent block timestamp, but not in the future
2. the public key of the miner, and
3. the stake modifier

Once a miner finds a hash meeting the required difficulty, they can sign the block with their BLS private key, and add transactions to the blockchain. Anyone running a full-node can easily verify that the block is valid by reproducing a hash of the 3 items listed above.
Unlike Proof of Work, which depends solely on computational power, our miners are rate limited to one hash per second, so that virtually any device can be utilized to mine and earn block rewards.


Reference: [A Scalable Proof-of-Stake Blockchain in the Open Setting](https://eprint.iacr.org/2017/656.pdf)