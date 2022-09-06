# Decentralized Cloud Provider Validator
Decentralized Cloud Provider Validator (DCPV) - is the third role on the Teneta network and is an essential component, that implements a trustless interaction mechanism between [Decentralized Cloud Consumer (DCC)](https://github.com/teneta-io/dcc/wiki) and [Decentralized Cloud Provider (DCP)](https://github.com/teneta-io/dcp/wiki). DCPV acts as a Quality of Service (QoS) checker.

## Mission - prove the appropriateness
Teneta is a decentralized marketplace for computing resources. Decentralized Cloud Consumer creates an offer to rent computing power to run Virtual Machines, and Decentralized Cloud Provider satisfies this offer. To avoid faking the computer parameters by Provider, provided computer resources should be periodically checked and proved. Proving the appropriateness of computing resources is the main mission of DCPV.

## Goal - SLA guarantor
To create a trustworthy and trustless mechanism of interaction between DCPs and DCCs. DCPV is a kind of decentralized Service-Level Agreement (SLA). The agreement is realized by the protocol and implemented with a transparency mechanism - blockchain.

## Role - blockchain writer
DCPVs are a verifier and an accountant in one role. Only the DCPV role is permitted to write blocks to the blockchain. The blocks contain information about the transactions. Transactions in its turn keep the reason for themselves: performance check events or just signed transfer transactions.

## Motivation - emission award
DCPVs are motivated by an award to make a job right (there is only one place of the coins emission) and demotivated with penalties to make the job dishonestly.

# DCPV Election Mechanism
DCPV Election Mechanism defines who will act as a Validator during the next [Epoch](https://github.com/teneta-io/dcpv/wiki#epoch-definition).
2^**V** DCPVs should exist in every epoch, where “**V**” - is the power of 2. For example **V**=10, so: 2^**10**=1024 DCPVs. The number “**V**” should be determined before the network started and can be changed in the future during the TENETA improvement proposal. This number should be enough to avoid attacks, but not too big, for making it possible to find the right amount of DCPV candidates.

### DCPV candidates
DCPV candidates - DCPs, who turned on the trigger “wanna be DCPV” and fill the requirements (synced full node). The process of DCPV election should be based on the connectivity of DCP candidates. Every last? (TODO) block of the epoch should contain information about the election: a sorted array of DCPV public keys.
Block period (**T**) - the time interval between blocks, measured in seconds, should be determined before the network started.

### Epoch definition
Epoch - a fixed amount of blocks, calculated: (2^**V**)*(2^**E**), where “**E**” - is the power of 2, for definition, how big is the coefficient of possibility to write a block for each DCPV.

### Epoch duration
An example:

**V** = 10,

**E** = 4,

**T** = 5 second

**Duration** = ((2^10) * (2^4) * 5) / 3600 ~ 22.7 (hours), - the epoch period time interval.

Before the last block of the epoch, all DCPs who wanna be DCPV (DCPV candidates) should post to the broadcasting bus info about their connections with neighbors - signed by the owner connection maps (one to many). A number of the connections posted by DCPV candidate is the rank of the candidate that should be proven.

DCPV, which is nominated to create the last block in the current epoch, should take all connection maps and define the group of DCPVs for the next epoch. 
Each connection map should be checked: If Alice writes that she has a connection with Bob and Charlie, it means that Bob and Charlie should also have Alice on their connection map. If Bob does not have Alise on his connection map, Alice's rank should be decreased. The rank of each candidate is the number of proven connections in the connection map.
DCPV group for the next epoch are the most interconnected candidates - the candidates with the highest ranks. DCPV - the group with the highest number of connections.
### The possible imperfection of the mechanism:
Election logic does not take into consideration the number of connections between DCPV candidates and DCPs, which do not want to turn on the trigger “wanna be DCPV”. But there is no simple way to be sure, how many connections to DCP has each DCPV candidate. The algorithm can prove only a crossover connection, which can be checked by a connection map of all DCPV candidates.

See an example on the scheme below:

![DCPV Election mechanism](![](https://github.com/teneta-io/dcpv/raw/main/docs/DCPV_election.png))

# DCPV consensus
Every block has a hash. The last “**V**” (see [DCPV election](https://github.com/teneta-io/dcpv/wiki#dcpv-election-mechanism)) binary digits should be converted to a single integer number - this is the index in the array of DCPV public keys (see [DCPV election](https://github.com/teneta-io/dcpv/wiki#dcpv-election-mechanism)). It provides equal opportunities for all DCPV to write a block and nature randomizes the order of DCPV who will write the next block.


# Validation process
The validation process provides Quality of Service provided by [DCP](https://github.com/teneta-io/dcp/wiki/Home/_edit#decentralized-cloud-providers-dcp) for [DCC](https://github.com/teneta-io/dcc/wiki#decentralized-cloud-consumer).
Each turn of creating a block (see [DCPV consensus](https://github.com/teneta-io/dcpv/wiki#dcpv-consensus)), DCPV outreach as many Running Tasks (from [Task broadcasting bus](https://github.com/teneta-io/dcp/wiki#task-broadcasting-bus)), as can, select health check endpoints (to [Healthchecker service](https://github.com/teneta-io/healthchecker/wiki)) from the task description and send requests to them. Receiving request, DCPV compares the requirements, defined in the task and benchmark result:

## Success case:
Receiving a Benchmark result **satisfies** the defined Requirements in the task:

```
if (the transaction with a reason_of_transaction = hash_of_task exist in the last N blocks):
  {
    calculate (Current time - (time from the last transaction that contains reason_of_transaction = hash_of_task)),
    create appropriate amount transaction DCC wallet -> DCP wallet
  }
else: {
    calculate (Current time - Timestamp when the task was moved to Running state),
    create appropriate amount transaction DCC wallet -> DCP wallet
  }
```
## Penalty case:
Receiving a Benchmark result **does not satisfy** the defined Requirements in the task:

```
if (the transaction with a reason_of_transaction = hash_of_task exist in the last N blocks):
  {
    calculate (Current time - (time from the last transaction that contains reason_of_transaction = hash_of_task)),
    create appropriate amount transaction DCP wallet -> DCC wallet
  }
else: {
    calculate (Current time - Timestamp when the task was moved to Running state),
    create appropriate amount transaction DCP wallet -> DCC wallet
  }
```

# Transactions
Transaction - is the action representation saved into the blockchain Teneta. Transactions are permanent data and prove each wallet state.

TODO
```
Transaction hash : {
  Source wallet,
  Destination wallet,
  Amount,
  Reason
}
```
## Reasons
Each transaction should have a reason. 
A reason provides Extended data, needs for Transaction to be proved, and can be archived after a while (or deleted for a light node version).

### Checking event
If a transaction is performed because DCP provide service to DCC, the reason of the transaction is a checking event, generated by DCPV.

TODO
```
Decentralized Cloud Provider Validator sign of checking event : {
  Decentralized Cloud Provider public key,
  Hash of Running Task,
  Health Check Endpoint - Public Key, generated inside the VM,
  CPU score,
  RAM score,
  Storage score,
  Network score,
  GPU score
}
```
### Raw transaction
If a transaction is performed because a wallet owner wants to transfer the assets to another wallet, then the Reason is the raw transaction, signed by the wallet owner.

TODO
```
Source Wallet sign of raw transaction : {
  Source wallet,
  Destination wallet,
  Asset id,
  Asset Amount
}
```
