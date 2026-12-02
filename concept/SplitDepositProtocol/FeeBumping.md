# How to bump fee, if there is no internal Wallet?

just some thoughts right now...

### multiple presigned transactions

Each has with different miner fess. Increases the number of presigned transaction significantly if WarningTx and
RedirectTx both use this.

### anchor output with substantial funds

the must be controllable by the protocol. so the protocol makes another transaction,
but the rest goes straight to the trader not to the warning or DAO.
so the protocol will generate a new key, the pubkey is an extra output of (lets say WarningTx),which contains the max
miner fee we are prepared for. When actually WarningTx is being used, then a second transaction as CPFP will spend this
extra output. Since that transaction is created at demand, the miner fee can be calculated for that time. This extra
transaction may even be subject to RBF if fees change quickly. The amount is taken from the deposit and the rest of the
miner fee transaction will be send to the traders wallet. So this needs to be taken into account when the process lands
as an arbitrator case.

### alternative sig-hash-types

signatures with alternative sig-hash-types byte.
For WarningTx: First input has SIGHASH_SINGLE and the second SIGHASH_NONE.
That fixes all input and the first output. The second output of the WarningTx would need again have substantial funds,
similar to 2, but its not an anchor output with CPFP. The 2nd oputput can change its amount and therefor set the miner
fee without a second transaction.
This probably only work with WarningTx, as RedirectTx has many outputs. And even for warningTx, it needs a script with 2
signatures. 
