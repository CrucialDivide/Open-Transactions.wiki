
First, make sure the server is running:

>
>
>  cd Open-Transactions
Open-Transactions> 
Open-Transactions> 
Open-Transactions>  cd transaction
Open-Transactions/transaction> 
Open-Transactions/transaction> 
Open-Transactions/transaction>  ./transaction.exe

That is: 
cd Open-Transactions
cd transaction
./transaction.exe

-------------

The server requires a password and a path to start up. (It will tell you what to do.)
 
Also, read the instructions that came with the software, since they are very easy.

Once the server is running, then run the client. There is a command-line test client, which you can use in a separate terminal window for communicating with the server. The instructions for using that client are here:  [[Test Wallet commands]]

If you prefer to write your own client software using the OT [[API]], below are the Use Cases you will probably want to start out with.

--------------


(To look up the instructions for each function, see the [[API]] page.)

*Initialize the library*  
(The user starts up the wallet software.)
Call @OT_API_Init()@
Then call @OT_API_LoadWallet()@

*Display the current list of server contracts on the screen*
Call @OT_API_GetServerCount()@, which returns the number of server contracts in your wallet.
For each one, call @OT_API_GetServer_ID()@ to get the Server ID (which is a hash of the contract.)
Also for each, call @OT_API_GetServer_Name()@ to get the Display Name from the contract.
In your GUI, display the name on the screen, but use the ID behind the scenes for your messages to the server.

There are a whole slew of these functions, for Nyms, Accounts, Asset Types, Servers. 
You can read about them on the API page, but here are the basic function definitions:

<code>
int OT_API_GetServerCount(void);
int OT_API_GetAssetTypeCount(void);
int OT_API_GetAccountCount(void);
int OT_API_GetNymCount(void);

const char * OT_API_GetServer_ID(int nIndex); // based on Index (above 4 functions) this returns the Server's ID
const char * OT_API_GetServer_Name(const char * SERVER_ID); // Return's Server's name (based on server ID)

const char * OT_API_GetAssetType_ID(int nIndex); // returns Asset Type ID (based on index from GetAssetTypeCount)
const char * OT_API_GetAssetType_Name(const char * ASSET_TYPE_ID); // Returns asset type name based on Asset Type ID

const char * OT_API_GetAccountWallet_ID(int nIndex);	 // returns a string containing the account ID, based on index.
const char * OT_API_GetAccountWallet_Name(const char * ACCOUNT_ID);	 // returns the account name, based on account ID.
const char * OT_API_GetAccountWallet_Balance(const char * ACCOUNT_ID);	 // returns the account balance, based on account ID.
const char * OT_API_GetAccountWallet_Type(const char * ACCOUNT_ID);	 // returns the account type (simple, issuer, etc)
const char * OT_API_GetAccountWallet_AssetTypeID(const char * ACCOUNT_ID);	 // returns asset type of the account

const char * OT_API_GetNym_ID(int nIndex); // based on Index (above 4 functions) this returns the Nym's ID
const char * OT_API_GetNym_Name(const char * NYM_ID); // Returns Nym Name (based on NymID)
</code>


*Add a new server contract (or asset contract) to the wallet*
Call @OT_API_AddServerContract()@ 
or @OT_API_AddAssetContract()@.

*Create a new Pseudonym (key pair)*
Call @OT_API_CreateNym()@
This creates a new public and private key in your wallet, which you can use for talking to various OT servers (for opening asset accounts and performing various transactions.)
(You can create as many of these pseudonyms as you want.)
(You can register the same nyms at multiple servers.)
(The same Nym will have the same Nym ID and public key on every server.)

*Register a public key (aka "Nym") at an OT server*
Call @OT_API_createUserAccount()@.

*Change the wallet's label for any server/asset type/account/nym:
*(This is only a client-side label, for display purposes only.)
@OT_API_SetNym_Name()@
@OT_API_SetAccountWallet_Name()@
@OT_API_SetAssetType_Name()@
@OT_API_SetServer_Name()@

----------------------------

*SERVER MESSAGES*

*Request numbers*
When you message the server, your request number needs to be in sync. Normally it will stay in sync and everything works perfectly. But if the number goes out of sync, your messages will all fail!  Just call @OT_API_getRequest()@ to put it back into sync again.  You will probably do this once when you first connect to the server, and then never need to do it again.
Since the request number must increment for each message, it is impossible for an attacker to intercept and replay an old message, (since the request  number on the old message is no longer any good.)

*Issue a new digital Asset Type*
User uploads a new currency contract to the server: @OT_API_issueAssetType()@.
Server replies with a new issuer account ID (The new Issuer account appears inside your wallet's account list, so go ahead and iterate the list again, in order to display the updated list of accounts on the screen.)

*Retrieve Currency Contract (by ID)*
Call @OT_API_getContract()@
User wants to verify his copy of a currency contract against the server's copy (for the same asset type ID.)
(The asset type ID is a hash of the contract, so the ID itself is an even stronger verification.)

*Create a new Asset Account*
User sends message: @OT_API_createAssetAccount()@
Server replies with failure or success with new asset account ID.
(Use @OT_API_PopMessageBuffer()@ and assorted functions if you want to peer inside the server replies.)

--------------------------

*TRANSACTIONS*

*Transaction Numbers*
Make sure your wallet always has a supply of transaction numbers.
Call @OT_API_GetNym_TransactionNumCount()@ to see how many transaction numbers are currently in your wallet.
Call @OT_API_getTransactionNumber()@ to get more numbers when you are running low.
(All transactions require a transaction number.)
(You may only use transaction numbers that you have requested from the server.)
(Your transactions numbers remain outstanding to you until you close out their related transactions.)

*Write a Cheque*
User writes cheque:  Call @OT_API_WriteCheque()@
Alice gives cheque to Bob offline, or via @OT_API_sendUserMessage()@ function.
(If you have Bob's UserID but not his public key, use @OT_API_checkUser()@ to retrieve his public key from the server.)

NOTE: All transactions, in addition to requiring a transaction number, also require a _balance agreement_. (The wallet performs this behind the scenes when you request any transaction.) Balance agreement, combined with transaction numbers, is what makes it possible for the server and all other parties to *eliminate account history, instead storing only the last signed receipt.*  

In order to do any transaction, the wallet's *balance agreement* process requires that you have the latest copy of your account, inbox, and outbox files. Really, only the account and inbox will change "behind your back" (that is, on the server side), but you still need to grab the outbox at least once: when you first create an account, before the first transaction. Your balance agreements will succeed as long as you have the latest copies of these files. To retrieve them from the server, call these functions:
@OT_API_getAccount()@
@OT_API_getInbox()@
@OT_API_getOutbox()@

*You might ask: _"But what if I download my account, or my outbox, and the server has maliciously inserted data into them?"_*
_Never fear_ -- Open Transactions stores the last signed receipt from the server, and is able to verify the new intermediary files against that last receipt. You can see this working if you run the command-line test client, and soon there will also be an API function for checking this.  

The [[Triple Signed Receipts]] on Open Transactions ensure that this sort of protection is available to all parties, *without having to store any transaction history!*

*Deposit a cheque*
(A voucher is also a cheque, so you may deposit a voucher here the same as any other cheque.)
Bob sends message to server requesting deposit: @OT_API_depositCheque()@
Server replies success or failure.

*Withdraw cash*
Alice's wallet first makes sure she has the latest public mint file, by calling @OT_API_getMint()@.
Alice then withdraws from her asset account, by messaging server:  @OT_API_notarizeWithdrawal()@
Server replies with untraceable cash, which is stored in the purse folder in local storage.

*Deposit cash*
Alice sends message to server requesting deposit: @OT_API_notarizeDeposit()@
Server replies success or failure.

*Withdraw Voucher*
Call @OT_API_withdrawVoucher()@
A voucher is like a "money order" or "cashier's cheque".  It's a cheque, but drawn on a server account, instead of your own account.
Withdrawing in voucher form is similar to withdrawing in cash: the server debits your asset account, and then gives you an official cheque.

*Account-to-Account Transfer*
Call @OT_API_notarizeTransfer()@ to send a transfer from one asset account to another.
(The transfer is pending acceptance of the recipient. A note will go into your outbox, and the recipient's inbox.)
(FYI, every asset account has its own inbox and outbox for handling pending transactions and receipts.)
(FYI, every Nym (every user) similarly has its own Nymbox, used for receiving messages from other users, and for receiving new transaction numbers from the server.)


*Create a new Basket Currency*
First, invent the basket in your head. Give it name: "Clams."
Next, give it a ratio in terms of other existing currencies:  "10 Clams equals a basket of 5 dollars, 3 Euro, and 20 Bitcoin"
Call @OT_API_GenerateBasketCreation()@ to begin creating the basket. The "10 Clams" from above is set here.
Next, call @OT_API_AddBasketCreationItem()@ for EACH currency in the basket. In the above example, I would call this function 3 times, in order to set the "5 dollars", the "3 Euro", and the "20 Bitcoin" from above.
Now that the basket has been defined, call @OT_API_issueBasket()@ to actually create the basket currency on the server.
(Now you have created a new asset type--a basket--which the server will control. Any user may now create accounts using this type!  And from there, they can write cheques, withdraw cash, trade on markets, etc. the same as with any other asset type.)



*Exchange Digital Assets in/out of a Basket Currency (from your Asset Accounts)*
First, call @OT_API_GenerateBasketExchange()@ to setup the exchange. You'll need to know the basket's asset type, and you'll need to have an existing asset account of that type. You will also set the "transfer multiple" in that call. 
What's the transfer multiple? Remember the ratio above: "10 Clams equals a basket of 5 dollars, 3 Euro, and 20 Bitcoin" 

Here are examples of the transfer multiple:
"10 Clams ==    5 USD,   3 EUR,   20 BIT" (Transfer multiple: 1)
"20 Clams ==  10 USD,   6 EUR,   40 BIT" (Transfer multiple: 2)
"30 Clams ==  15 USD,   9 EUR,   60 BIT" (Transfer multiple: 3)
"40 Clams ==  20 USD, 12 EUR,   80 BIT" (Transfer multiple: 4)
"50 Clams ==  25 USD, 15 EUR, 100 BIT" (Transfer multiple: 5)

Next, call @OT_API_AddBasketExchangeItem()@ for each currency type in the basket. You will need to to enter an existing asset account for each currency type (since you are converting in or out, from your basket account, to your asset accounts.)
Therefore you will call this function once for USD, once for EUR, and once for BIT, in that example.

Now that it's all set up, call @OT_API_exchangeBasket()@ to actually message the server and perform the exchange.

**Interesting**: *basket currencies themselves require no more additional system resources than normal currencies!* The magic happens during the exchange process. The server simply stores internal asset accounts for the dollars, euros, and bitcoins (say), and it manages the issuer account for the basket, and it also manages the exchanging in and out, by moving digital assets in or out of the internal backing accounts.  After that point, a basket is just another Asset Type ID, and requires no additional resources.  You can even have baskets made up of other baskets, nested 10 times, and it won't affect the speed of operation of the server!


*Process the Receipts and Pending Transfers in my Inbox*
First, call @OT_API_getInbox()@ to grab the latest inbox from the server. 
Then call @OT_API_LoadInbox()@ to load it from local storage.
 
 (During this time, your user has the opportunity to peruse the
 inbox, and to decide which transactions therein he wishes to 
 accept or reject.)
 
Then call @OT_API_Ledger_CreateResponse()@ in order to create a 'response' ledger for that inbox, which will be sent to the server to signal your responses to the various inbox transactions.
Then call @OT_API_Ledger_GetCount()@ (pass it the inbox) to find out how many transactions are inside of it.  Use that count to LOOP through them...
Use @OT_API_Ledger_GetTransactionByIndex()@ to grab each transaction as you iterate through the inbox. (There are various introspection functions you can use in the API here if you wish to display the inbox items on the screen for the user...) 
Next call @OT_API_Transaction_CreateResponse()@ for each transaction in the inbox, to create a response to it, accepting or rejecting it. This function creates the response and adds it to the response ledger.
Next, call @OT_API_Ledger_FinalizeResponse()@ which will create a *Balance Agreement* for the ledger.
Finally, call @OT_API_processInbox()@ to send your message to the server and process the various items.
 

*Setup a Payment Plan*
First call @OT_API_WritePaymentPlan()@ to create the payment plan itself. The payer MUST do this, since one of HIS transaction numbers must be inside the payment plan. His wallet can create this automatically based on an approved request from the payee.
Next, the resulting payment plan (an instrument, similar to a cheque) is sent to the payee's wallet and signed by the payee. (Both parties must sign the contract.)
If you wish to experiment with you, there is a signcontract utility that comes with Open Transactions, and the test wallet also has a signing feature. There will soon be an API call for this.
Next, the payment plan contract, now signed by both parties, is sent back to the payer's wallet.
The payer's wallet activates the payment plan, sending it to the server with this function: @OT_API_depositPaymentPlan()@
(Receipts will process into the respective parties' inboxes.)
(An API function is coming soon for checking status of plans and also for canceling them.)


*Issue a Market Offer*
Calls this function: @OT_API_issueMarketOffer()@
(Receipts will process into the respective parties' inboxes.)
(An API function is coming soon for checking status of markets, offers, and trades, and also for canceling them.)
