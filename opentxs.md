Open-Transactions comes with a server, [otserver](OT-Server), and a _low-level, command-line interface (CLI),_ called [ot](Test-Wallet-commands). (Which you probably do _not_ want to use directly.)

There is also a **high-level command-line client,** called **opentxs**, which is actually an OT Script, which is loaded up and executed by the **ot** low-level CLI. (And which is the subject of this page.) You can, of course, write your own client-side scripts using the OT scripting language, and the high-level opentxs script was originally written to provide sample code for users and developers.

_QUESTION: Can you please sum up, the primary difference between the low-level **[ot](Test-Wallet-commands)** CLI and the high-level **opentxs** CLI?_

**ANSWER:** If you type "ot -w" (withdraw) then the _low-level ot client_ will send a "withdraw" request to the OT server--and that's all it will do. It's extremely low-level, and utilizes the low-level API exclusively.

**In contrast to that,** the _opentxs high-level CLI_ (this page) uses the [high-level API](Use-Cases). If you type "opentxs withdraw" then the _high-level opentxs client_ will send a "withdraw" request to the OT server, checking first to make sure it has enough transaction numbers to perform the withdrawal, and downloading more if it does not. Then it will listen for the server reply. If there is any error, it will time-out and then retry several times. It will handle failures (re-trying) and it will harvest back any unused transaction numbers from failed messages. It will automatically download the inbox, outbox, etc as necessary, as well as any new receipts, using hashes to avoid downloading any file that has, for example, already been downloaded. Then it returns success, failure, or error. (The low-level CLI and API would expect you to do all that by hand...)

_As you can see, the high-level CLI, like the [high-level API](Use-Cases) is much more easy to use, and basically automates all of the complexity of OT. Whereas the low-level CLI, similar to the [low-level API](API), is "experts only" and you probably don't even want to mess with it at all._

Here is the output from running "opentxs help" using the high-level CLI:

```

> opentxs help


Welcome to Open Transactions -- version 0.82.h

PLEASE SIGN YOUR PASSPHRASE:

Commands: 

acceptall	accept all receipts in myacct's inbox.
activate	activate a smart contract or payment plan.
addasset	paste an existing asset contract, import it into your wallet.
addserver	paste an existing server contract, import it into your wallet.
addsignature	add a signature to a contract without releasing others.
balance		display balance for a specific account.
canceloffer	cancel a still-running, recurring market offer.
cancelplan	cancel a still-running, recurring payment plan.
checknym	download a nym's public key based on his ID.
cheque		write a cheque.
confirm		confirm your agreement to a smart contract or payment plan.
decode		OT-base64-decode out of armor.
decrypt		decrypt ciphertext using nym's private key.
delmail		delete an in-mail item.
deloutmail	delete an out-mail item.
deposit		deposit cash, cheque, voucher, or tokens.
discard		discard/cancel a not-yet-cashed, outgoing instrument.
editacct	edit an asset account's label, as it appears in your wallet.
editasset	edit a currency contract's label, as it appears in your wallet.
editnym		edit the nym's label, as it appears in your wallet.
editserver	edit a server contract's label, as it appears in your wallet.
encode		OT-base64-encode into armor.
encrypt		encrypt plaintext to a nym's public key.
exchange	exchange in/out of a basket currency.
getcontract	download an asset or server contract by its ID.
getmarkets	download the list of markets.
getmyoffers	download mynym's list of market offers.
getoffers	download the list of market offers.
inbox		display inbox of a particular account.
issueasset	issue a currency contract onto an OT server.
mail		display in-mail for a particular nym.
newacct		create a new asset account.
newasset	create a new asset contract.
newbasket	create a new basket currency.
newkey		create a new symmetric key.
newnym		create a new nym.
newoffer	create a new market offer.
newserver	create a new server contract.
outbox		display outbox of a particular account.
outmail		display out-mail for a particular nym.
outpayments	display contents of outgoing payments box.
pass_decrypt	password-decrypt a ciphertext using a symmetric key.
pass_encrypt	password-encrypt a plaintext using a symmetric key.
paydividend	dividend payout, sent to all shareholders (in voucher form.)
payments	display contents of incoming payments box.
records		display contents of record box.
refresh		download latest intermediary files for myacct.
refreshnym	download latest intermediary files for mynym.
register	register a nym onto an OT server.
sendmsg		send a message to another nym's in-mail.
showaccounts	show the asset accounts in the wallet.
showacct	show account stats for a single account.
showassets	show the currency contracts in the wallet.
showbaskets	show basket currencies issued on a particular server.
showmarkets	display the list of markets.
showmint	show a mint file for specific asset ID. Download if necessary.
showmyoffers	show mynym's offers on a particular server and market.
shownym		show the statistics for a specific nym.
shownyms	show the nyms in the wallet.
showoffers	show all offers on a particular server and market.
showpurse	show contents of cash purse.
showservers	show the server contracts in the wallet.
sign		sign a contract, releasing all other signatures first.
stat		display wallet contents.
transfer	send a transfer from myacct to hisacct.
trigger		trigger a clause on a running smart contract.
verifyreceipt	verify your intermediary files against the last signed receipt.
verifysig	verify a signature on a contract.
voucher		withdraw a voucher (cashier's cheque).
withdraw	withdraw cash. (From acct on server into local purse.)

```