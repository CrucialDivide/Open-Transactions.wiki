__The vision is not of a central server you must trust.__
__Rather, the vision is of federated servers you don’t have to trust.__

My goal with Open-Transactions is for the servers to be able to run on anonymous networks. For this to work, that means **the users must be able to trust the system, even if they do not trust the servers**. 

We must have LOW-TRUST SERVERS--and that is what I have been working towards. The combination of low-trust technology with untraceable cash is what will make it possible to run OT servers on anonymous networks, at a profit.

-------------------------------------

There are some big differences between Open-Transactions and the “typical centralized system”...

1) — A __typical centralized system__ is **fully-traceable**. You are always under the watchful gaze of the “all-seeing eye”.

But on OPEN-TRANSACTIONS, blind signatures are employed, providing **untraceable digital cash**.

-------------------------------------

2) — The __typical centralized system__ stores a simple number as your “account balance.” 
**The server could change your balance simply by changing that number**, and **you must trust the server** not to change your balance, or steal your money. (Ironically, this is the case on all the Bitcoin-related exchange sites today.)

**But an OPEN-TRANSACTIONS server cannot forge any transaction, nor can it change your balance without your signature.** Even a malicious server cannot do these things!

How is this possible? Because your “account balance” on OT is whatever appears on your last receipt. And the OT server cannot sign any receipt unless you have first signed the initial request, since a full copy of that request must appear inside the receipt. Thus the server cannot falsify any receipt because the server cannot forge your signature on the request.

Therefore the OT server can never sign any balance, or transaction, that you have not signed first!

-------------------------------------

3) — A __typical centralized system__ would have the ability to **abscond with your Bitcoins** or gold—**or freeze your account**.

**But an OPEN-TRANSACTIONS server cannot disappear with the reserves!**

Why not? Because it doesn’t have any. 

OT follows a philosophy of “separation of powers”. Meaning, the issuer and the transaction server are separate entities. If, for example, your currency is backed in gold, then it is the gold issuer you must trust, not the OT transaction server. __Even if an OT transaction server disappears into the night, you still have your account (i.e. the last receipt) and you can still redeem it at your issuer or have it re-issued onto a new transaction server.__

The same will soon be true with Bitcoin: I have been cooperating with certain Bitcoin developers on a __new mechanism__ to allow users to bail their Bitcoins in-and-out of OT servers, __without having to trust the server itself__. That is, even if the server tried to disappear with your Bitcoin, it would not be able to. The next generation of Bitcoin and OT will have this capability. (The new BTC protocol hasn’t been added to OT yet but is coming soon.) Woe to anyone building a Bitcoin site that doesn’t have this capability! …Because soon your OT-enabled competitors will eat your lunch.

More on separation of powers:
— __A single currency (such as “Pecunix gold grams” or “Liberty Reserve dollars”) might be issued on a dozen different transaction servers__ in different jurisdictions, with the same currency contract being used for all of them. One currency--many servers.
— __Transaction servers can prove which currencies have been issued there__, by producing the issuer’s last receipt. (And the currency contract.)
— __Issuers and transaction servers can both prove the total amount that has been issued__, also by producing the last receipt.
— __The same currency might be distributed across a dozen different issuers, using basket currencies.__ (Basket currencies allow users to distribute the risk of a single currency across multiple trusted issuers.)
— __The contents of a single “asset account” might be distributed across a dozen different transaction servers.__ (If this abstraction is coded into your client GUI, then what appears as a single account is actually spread across X number of servers.) 

-------------------------------------

4) — Let’s concede that while OT can’t forge receipts against individual users, a malicious server could still use a dummy account to inflate the currency itself, without having to forge any of the individual users’ receipts, and without having to forge the issuer’s receipt.

This is true, but it would not escape the upcoming __OT Audit Protocol__!

Why not? Because counterfeit funds cannot be spent without flowing from an illicit account into the other accounts of the general population, where the total amount will show up on an audit and be compared against the amount on the issuer’s last receipt. 

As long as receipts are stored between audits (which could be daily) then **the users, as above, can simply dump the untrusted server** and redeem their receipts at the issuer. (This can all be automated.) Transaction servers, of course, would have a huge incentive not to pull this, since they already can’t get away with it, and since they would instantly lose their daily revenues from transaction fees.

A similar solution is planned for Bitcoin-based accounts on OT, using the same new mechanism described in answer (3). (It also doesn’t hurt that Bitcoins are publicly-auditable, but our plans go beyond that.)

FYI, the OT Audit protocol is designed but not yet coded.

-------------------------------------

5) — __A typical centralized system is very vulnerable to hackers__, who make use of all manner of **cross-site-scripting and SQL injection** in order to **gain access to your server account** and do transactions you never authorized.

But on OPEN-TRANSACTIONS, hacking a user would entail gaining access to his private key, which is not stored on the server, as well as installing a keylogger on the user’s machine in order to get his passphrase. Furthermore, the hacker would have to do this for __each individual user__. (The ultimate solution will be to store your private key on a crypto-card. People will start doing this once enough of them have been hacked.)

**By comparison, MtGox recently had hackers sell-off all of the users’ balances for pennies. This also had the effect of crashing the Bitcoin market and damaging the “bulletproof” reputation of Bitcoin.**

-------------------------------------

6) — A __typical centralized system__ is vulnerable to hackers obtaining a copy of their database, and subsequently distributing the users’ email addresses, salted passwords, account balances, and usernames all over the Internet. 

These same users are then subjected to an aftermath consisting of hacks on their Tradehill and Facebook accounts, as well as the imposition of frustrating account-validation and password-changing procedures at all of those sites.

**But on OPEN-TRANSACTIONS, no passwords are stored on the server OR client side**. Instead, public-key cryptography is used, and the server only responds to signed requests. Users will never have to go and change their Gmail password when using OT-based systems.

-------------------------------------

7) — A __typical centralized system__ must store all of its receipts, forever. This is because it cannot prove which instruments are authorized, or which transactions have cleared, without storing them all (in an ever-growing database.) That’s the only way it can prove its case in the event of any dispute. (If parties cannot "prove their case" in a dispute, then the system breaks down.)

**But OPEN-TRANSACTIONS uses Triple-Signed-Receipts: Parties can prove which __transactions have cleared__, and __which instruments are authorized__, simply by keeping their __last signed receipt__.**

-------------------------------------

8) — A __typical centralized server__ (such as e-gold) can be pressured to produce transaction data, and made legally responsible to report it. Such data is also vulnerable to hackers (such as happened to MtGox.)

**But on OPEN-TRANSACTIONS, users and transaction servers both have the choice to operate in “cash-only” mode, which is completely anonymous. The server cannot be pressured or hacked to reveal your account, if you don’t have one!**

The issuer is similarly safe, due to OT’s philosophy of “separation of powers.” Since he has outsourced the transaction processing to the transaction server, the issuer cannot be forced to produce any transaction data--he doesn’t have any!

-------------------------------------

9) — A _typical centralized server_ requires a bailment process to exchange funds onto the server, and back off again.

This is true of Open-Transactions as well, though bailment happens through the issuer, not the transaction server. Additional options are coming soon:

A user will soon be able to transfer to another user in return for a similar reciprocal transfer on an entirely different system (via Ripple), and even into a completely different currency, with the exchange being negotiated p2p by Ripple. 

In effect, this allows users to bail out of specific servers without having to “bail out” at all — instead merely sending an internal transfer to another user, who then pays them in a separate account via Ripple.

Ripple client capabilities are being built into Moneychanger (OT Java client.) Since Moneychanger users will likely list different currency types in their wallets, it only makes sense to connect them all via Ripple. Especially since OT clients will be P2P anyway (they need to compare notes on public mint files for various OT servers.)

**This is where we see the true value of Ripple: Eliminating any need for server-to-server transfer, by allowing currency flows directly through the users.**

Open-Transactions also allows for users to transfer from one server to another through the issuer, since he already exists at both ends. (Therefore the user doesn’t have to “bail out” in-between.)

**Open-Transactions will also make use of Bitcoin as a “glue”, or “universal medium”, between OT servers.** OT will always use a crypto-currency in this regard (whether Bitcoin or whatever else) since it is a unique solution to this problem.

-------------------------------------

10) — A __typical centralized server__ only supports two financial instruments: __account transfer__, and sometimes __market trades__.

**But OPEN-TRANSACTIONS currently supports cheques, invoices, vouchers, account transfer, receipts, market trades, payment plans, and untraceable digital cash.**

Many more instruments are coming soon to OT, including those with scriptable custom behaviors. (Imagine having access to all of these instruments on the same server, with instant finality of settlement, and with convertibility into different asset types, on OT Markets.)

-------------------------------------

11) — A __typical centralized system__ does not have **contracts.**

**OPEN-TRANSACTIONS allows users to create Ricardian-style contracts**. These can be used to __issue currencies__, or to __make agreements__ between other users—and **these contracts can be enforced by the server**. 

OT also uses server contracts, meaning that each OT transaction server is identified by a contract, which contains its connection details for various networks, as well as its public key.

**In OT, contracts have become the building block of the entire library.** These contracts are self-verifying, and if applied to the domain name problem, they have the potential to entirely decentralize the DNS system.

Coming soon: “Smart contracts” (scriptable clauses.)
The Bitcoin economy, as well as the DGCs (digital gold currencies) will need more financial instruments in order to grow. Instruments such as Escrow, Real Bills, Stocks, Bonds, etc. There will always be the need for a system that enables that next financial instrument, I propose to make those available through scripts, so that new custom code is not necessary inside OT itself for most new contract types.

