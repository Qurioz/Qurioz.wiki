# Whitepaper of Quiroz

# Abstract 
# Background
 Since the creation of Bitcoin [Nakamoto 2008], hashcash [Back 2002] type of proof-of- work has been the only type of proof-of-work design for peer-to-peer cryptocurrency. Bitcoin’s proof-of-work is a hashcash type based on SHA-256 hash function.And it uses a lot of computing resources.
 On the other hands, around DeepLearning(DL) technology evolve so rapidly.But it still requires a lot of computing resource like GPU(Cuda) calculating.

# Problems
 Hashcash is a proof-of-work algorithm, which has been used as a denial-of-service counter measure technique in a number of systems(^1).BitCoin uses HashCash concept as keeping data Integrity.But HashCash concept has weak point that it wastes a lot of computing resources. 

# Non Hash Cash Proof of Works
 Then new concept is born to solve this problem. It is called __Non Hash Cash Proof of Work__(NHCPW).
It means not using HashCash concept for Proofing their works.
 One of block-chain service uses NHCPW is [PrimeCoin](http://primecoin.io/bin/primecoin-paper.pdf)which finds prime number for mining.

# Proof of Model
 Proof of Model is a new type of proof-of-work for making consensus in decentralized block-chain network.Proof of model is that Proofing improvement of DeepLearn(DL) model using computing.
# How to use.
See [this page](https://github.com/Qurioz/Qurioz/wiki/Usage)

# Computing resource exchanging
 Good example, [Golem](https://github.com/golemfactory/golem) is an one of sharing computing resource using block-chain systems. they say

> The aim of the Golem project is to create a global prosumer market for computing power, in which producers may sell spare CPU time of their personal computers and consumers may acquire resources for computation-intensive tasks.


# How to get Oz?
(# TBD)

# What is Oz price unit?
 ```math
 1 Oz = 10^3 mOz = 10^4 q = 10^8 hiroshi
 ```
 hiroshi is currently the smallest unit of the Quiroz currency recorded on Qurioz block-chain.
The source code also uses hiroshi when specifying an amount of Oz in Qurioz.

# Appendix
(^1):[HashCash.org](http://www.hashcash.org)