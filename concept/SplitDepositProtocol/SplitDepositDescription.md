# Split Deposit Protocol

This is a change to the  `SingleTransactionProtocol`.

## Problem

When the `SingleTransactionProtocol` was developed we were facing an environment of high miner fees. Making the
reduction
from 4 to 1 transaction was a real value proposition. The environment has changed in multiple ways. For more than a year
we
are seeing neglectable low miner fees for transactions. And with uprise of AI security has become paramount.

The `SingleTransactionProtocol` has challenges to make it safe, which come with complexities. The Watchtower problem has
no
easy solution, and it was proposed already to secure the trade funds after the trade is over, into the HD wallet. Not
only
to end the watchtower problematic, but also to get it under the HD wallet, so the funds are recoverable with the seed
phrases. This would bring the `SingleTransactionProtocol` practically already to 3 transactions per trade.
Then constructing the DepositTx needs to be done cooperatively, which means that the funds from the wallet need to be
moved automatically. The protocol code needs to access the wallet funds. To reduce this risk it was already proposed, to
have a wallet transaction which creates an UTXO that has exactly the value needed for the trade (for the trade-maker).
That would bring it to 4 transactions right there and the advantages of that protocol are gone.

So if we drop the requirement to have as few transactions as possible and optimize for security, we could slightly
change
the protocol to make it inherently much safer and easier.

The proposed changes brings the happy path of the protocol to 4 transactions, but does not need an
internal wallet in Bisq. And at the end of the trade the funds are again under control of the traders HD wallet. In
fact, both traders could use even a Hardware wallet.
Both traders can fund the trade by simply making a (normal) transaction to an address. On most Operating systems the
external wallet could be invoked directly from the Bisq app, so the user doesn't need to copy&paste the address nor the
value. The new protocol change needs (for privacy reasons) a receiving address. That would need to be copied and pasted.

![SplitDepositProtocol.svg](SplitDepositProtocol.svg)
## Happy path

Alice is the seller and the maker of the offer, Bob is the buyer and the taker. All three paths start with the two
deposit transactions.

1. **DepositTx Bob.** After taking the offer, Bob sends his security deposit to an address that the protocol created
   for this trade. This is a normal payment to a P2TR address, which can be done by every wallet. The key spend of
   the output is a MuSig2 multisig of Alice and Bob. The output also has a script path with a time delay: when the
   output is older than `max happy trade time`, Bob can spend it alone (see [Return path](#return-path)).
2. **DepositTx Alice.** Alice sends the trade amount plus her security deposit to a second address of the trade. Again
   this is a normal P2TR payment which can be performed by any wallet. The output has the same structure: a MuSig2
   key spend, and a script path which lets Alice spend it alone after `max happy trade time`.
3. **Fiat payment.** When both DepositTxes are confirmed, Bob pays the fiat amount. Then, like in the old protocol, he
   sends an adaptor (partial) signature for SwapTx Alice to Alice.
4. **SwapTx Alice.** When Alice has received the fiat payment, she uses that signature, adds an adaptor and publishes
   SwapTx Alice. It
   moves the output of DepositTx Bob to Alice's wallet. Alice receives Bob's security deposit in place of her own.
   This is why both security deposits need to have the same amount.
5. **PayoutTx Bob.** The signature of SwapTx Alice reveals a secret key of Alice. Bob reads it from the blockchain,
   and it is the key which he needs to unlock the multisig of DepositTx Alice. So he can create PayoutTx Bob, which
   sends the trade amount and Alice's security deposit to his wallet.

Those are the main 4 transactions: 2 transactions move the funds from the wallets into the multisigs and 2
transactions move them from the multisigs to the respective wallets again. This schema is classic and widely used.
At the end of the trade no funds are left under the control of the protocol.

The major change to the old protocol is the deposit. Before, the DepositTx was one transaction with inputs from Alice
and Bob, so it had to be constructed cooperatively. Now there are 2 transactions, and each can be made by any wallet.
By broadcasting the DepositTxes Alice and Bob lock their funds into the multisigs (like in
`SingleTransactionProtocol`). The multisig is not visible onchain.

Alice can also send the key directly to Bob. Then Bob does not need to wait until SwapTx Alice appears on the
blockchain.

The happy path must be finished within `max happy trade time`: SwapTx Alice must be confirmed before ReturnTx Bob
becomes valid, and PayoutTx Bob must be confirmed before ReturnTx Alice becomes valid.
![SplitDepositTree.svg](SplitDepositTree.svg)
## Warning path

The warning path is used when both DepositTxes are confirmed, but the trade does not finish normally. For example: Bob
has paid, but Alice does not publish SwapTx Alice. Or Alice does not receive the fiat payment. It is also the only way
to a custom payout: if the traders want another distribution of the funds, one of them first needs to send his
WarningTx.

The WarningTx is almost the same as in the old protocol:

- Each trader has his own WarningTx. It spends both DepositTx outputs and moves all funds of the trade into one
  output.
- The WarningTx and the RedirectTx are presigned with MuSig2. They spend the DepositTx outputs, so they can only be
  signed when both deposit transactions are known. Bob starts the fiat payment only when the presigned transactions
  exist.
- When a WarningTx is confirmed, SwapTx Alice, PayoutTx Bob and both ReturnTxes are not possible anymore, because they
  spend the same outputs.
- There is no PenaltyTx anymore. In the old protocol it was the answer to a WarningTx that was published after the
  trade was over. Now the DepositTx outputs do not live long: at the end of the trade they are sent to the wallets
  (with SwapTx Alice and PayoutTx Bob), and after that a WarningTx is not valid anymore.

When a WarningTx is confirmed, its output can be spent in three ways:

- **CustomPayoutTx.** If both traders agree on a distribution of the funds, for example after a mediation, they sign a
  CustomPayoutTx with MuSig2. It spends the output and pays the agreed amounts to the two wallets. There is a
  CustomPayoutTx Alice for the output of WarningTx Alice and a CustomPayoutTx Bob for the output of WarningTx Bob.
  Only one WarningTx can be confirmed, so only one of them is used.
- **RedirectTx.** The peer of the trader who published the WarningTx can publish his RedirectTx. It sends the output
  to the burning men, and the arbitrator decides the case. This works as before: the RedirectTx can be sent 1 block
  after the WarningTx is confirmed.
- **ClaimTx.** If the peer does not answer within the claim lock time, the trader who published the WarningTx takes
  the whole output with his ClaimTx. This works as before.

In the old protocol the CustomPayoutTx spent the DepositTx outputs directly. Now the traders first need to send a
WarningTx. The purpose is that the time which the traders need to think and talk until they agree does not add to
`max happy trade time`. So `max happy trade time` only has to cover the happy path and can be kept low.

Nobody is forced to talk about a custom payout. The peer is free to send his RedirectTx at any time, from 1 block after
the WarningTx on. The traders can talk as long as the output is not spent, at the longest until the claim lock
time ends.

If neither a CustomPayoutTx nor the RedirectTx is confirmed when the claim lock time ends, the trader who published the
WarningTx can take the whole output with his ClaimTx. So the engine needs a rule: when the claim lock time approaches
and the output is still not spent, the engine of the peer issues the RedirectTx by itself.

The WarningTx has a deadline. After `max happy trade time` the peer can take his deposit back with his ReturnTx, and
then the WarningTx is not valid anymore. So a trader who waits for his peer must publish his WarningTx early enough
that it is confirmed before the ReturnTx of the peer becomes valid:

- Alice, if she did not receive the fiat payment, before ReturnTx Bob becomes valid. Otherwise Bob gets his security
  deposit back without a penalty.
- Bob, if he has paid and SwapTx Alice does not appear, before ReturnTx Alice becomes valid. Otherwise Alice could take
  her funds back with ReturnTx Alice and still take Bob's security deposit with SwapTx Alice.

The inputs of the WarningTx have no lock time. This is different from the old protocol, where a WarningTx could only
be published after the warning lock time. So a WarningTx can be published at any time after both DepositTxes are
confirmed, and `max happy trade time` does not depend on another lock time. It is also independent of the claim lock
time, which only starts when a WarningTx is confirmed.

## Return path

The ReturnTxes are the exit for a trade which did not start or was never finished. Each DepositTx output has a script
path with a time delay: when the output is older than `max happy trade time`, the trader who made the deposit can spend
it alone, without his peer.

- ReturnTx Bob sends the security deposit back to Bob's wallet.
- ReturnTx Alice sends the trade amount and the security deposit back to Alice's wallet.

We need this path because we cannot ensure that both DepositTxes will appear onchain:

- Alice never sends DepositTx Alice. Then Bob takes his security deposit back with ReturnTx Bob. In that case Alice
  has no advantage (but no disadvantage either).
- One trader has used his ReturnTx. Then the WarningTx is not valid anymore, because it needs both DepositTx outputs.
  The other trader takes his funds back with his own ReturnTx. Without ReturnTx Alice, the funds of Alice could stay
  locked in the multisig forever.

The time delay starts when the DepositTx is confirmed, so the two ReturnTxes become valid at different times. Bob
deposits first, so normally ReturnTx Bob becomes valid first.

The ReturnTxes make `max happy trade time` a hard limit. The happy path of the trade must have finished, either by
SwapTx / PayoutTx or with the WarningTx within that time.
After that there is no penalty anymore: each trader can unilaterally get his own funds back. A ReturnTx is not meant to
end a running trade. For that the traders have the warning path. In normal execution the ReturnTx should never happen.

Close to the limit there is a risk for Alice. If SwapTx Alice is still unconfirmed when ReturnTx Bob becomes valid,
Bob could read the key from the unconfirmed SwapTx Alice, send PayoutTx Bob and also take his security deposit back
with ReturnTx Bob. For this to happen, the SwapTx would need to be in the mempool and Bob would need to keep it off
the chain. Pinning SwapTx Alice by Bob is probably not feasible, he has no outputs to connect to. Alice avoids the risk
by publishing SwapTx Alice early enough.

## benefits / disadvantages

### security boundaries

In an effort to make system more secure Bisq is creating more and more security boundaries around the system, so that if
a system is compromised, that the damage is contained within that sub-system. This is a major architectural shift since
with AI we currently see so many exploits that several levels of security walls are needed to prevent the whole system
from failing because one sub-system failed.

As for the security, since a standard HD Wallet can be used with this protocol, the boundaries of the wallet and the
protocol are much more precise, that means the funds are not so long under the control of the protocol and the protocol
also does not need to instruct the wallet to do anything non-standard. When using an external Wallet (as proposed here)
we eliminated the chance of vulnerabilities for our wallet code. Also, the protocol code gets easier and therefore more

### complexity

Complexity is reduced, by

- no need for a custom wallet. Use a for internal Wallet with not extra features or for an external wallet.
- no need for watchtowers.
- no collaborative DepositTx Transaction
- no penaltyTx because at the end of the trade, funds are moved out of the multisigs.

### disadvantages

- 4 transactions
- Since we cannot ensure that both DepositTx will appear onchain, we need the ReturnTxes. So there is a
  `max happy trade time` as a hard limit. (see [Return path](#return-path)).
- If used with external wallets (as proposed), then even the maker needs to do the DepositTx manually (which was
  automatically before). So if the taker is the buyer as it is for Bob, then when Bob takes the offer, he needs to send
  his `DepositTxBob`, then wait until Alice has send her `DepositTx Alice` and then he can start the fiat transaction.
  In case the client is running on a mobile, Alice could be informed immediately about the taken offer.

### privacy

On the happy path there is no joint transaction: each deposit is a normal payment from the trader's own wallet, and
SwapTx Alice and PayoutTx Bob are plain key spends with one input and one output, so nothing onchain shows a multisig
or a contract. An observer can still guess that the four transactions belong together from their amounts and their
timing. On the warning path this benefit is lost, because the WarningTx spends both deposits in one transaction; since
a custom payout needs a WarningTx, this is true for every mediated trade. As before, the trade fee payment can mark a
transaction as a Bisq trade, so the overall gain is smaller than the happy path alone suggests.




