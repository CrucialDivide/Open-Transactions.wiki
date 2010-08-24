
**Load Wallet**
Allow the user to select a file on the filesystem, 
Then load it as a wallet file by passing it to the OT API.

**Generate New Nym** (new pseudonym) SKIP FOR NOW
	public native void createUserAccount(String SERVER_ID, String USER_ID);
There should probably be a drop-down with a list of the different pseudonyms that the user has, most likely with a 'ADD' button.
When user clicks this add button, call a function on the JNI interface to generate a new Pseudonym and add it to the list.
Collect the passphrase during this process.
(ALSO: an option to add an existing one without generating a new one.)

**Add Server Contract**  SKIP FOR NOW
User wants to add a new server to the list stored in his wallet.
The user inputs a text file containing a signed XML server contract.
The GUI calls an OTAPI method to add this new server contract to the internal list of servers.

**Add Asset Contract** SKIP FOR NOW
Identical to the above, except it's an asset contract instead of a server contract.

SKIP FOR NOW == already set up with test data. Moving on...

.

public native void **checkServerID**(String SERVER_ID, String USER_ID);
IN ALL CASES, the Server ID is a hash of the server contract, and the User ID is a hash of the User's public key.
All this message does (checkServerID) is 'ping' the server and see if the server responds. Since the message is
encrypted to the public key in the server contract, only the legitimate signer of that contract could possibly receive
and answer the ping. Usually this will be the first message that the wallet sends, as a way of handshaking with the
server.
THIS MESSAGE IS ALSO USEFUL because of the SSL pipe: sometimes you have to write a little more data before
the other side is able to process their reads (unlike a normal telnet connection -- probably because it's processed in
blocks as SSL streams it over the Internet.) So if you sent a message to the server and never got a response, send
it one of these checkServerID messages to give it a kick-start, and watch the reply come back that you had been 
waiting for.

	public native void **checkUser**(String SERVER_ID, String USER_ID,	String USER_ID_CHECK);
Notice again that the Server ID and the User ID are basically sent with every message. In this message, I'm sending
a second user ID because I want to look up his public key (perhaps so I can encrypt some cash to him.)
Server replies by sending me the public key of the user in question. (Which is basically all the server's got anyway!)


	public native void **getRequest**(String SERVER_ID, String USER_ID);
Most real messages must be accompanied by a Request number, which is a security feature that must always be 
higher than the last request number that was passed in the last request. (Preventing messages from being intercepted
and then sent multiple times by attackers, since each new time it is sent, it must have a higher request number, and
therefore a new signature.)
Usually the client and server keep their own (internal) copy of the request number, and they each increment it as the
requests are sent and processed.
SOMETIMES THEY GO OUT OF SYNC! When this happens, the server will start refusing your requests. Any time
a requests are refused by the server, send this message in order to re-synchronize them.

	public native void **issueAssetType**(String SERVER_ID, String USER_ID,
	  String THE_CONTRACT);  // Contains the new currency contract (already signed) that is being uploaded.
User wants to issue a new currency. (THIS IS DONE on a specific server by a specific user.)
User selects the right Nym from the list of pseudonyms. (Only the Nym who signed the currency contract can actually
issue the currency. Server verifies this.)
User selects the server where he wants to issue the currency (from his list of server contracts.)
User sends message -- server replies with success and BUNDLES A NEW ISSUER ACCOUNT WITH THE REPLY.
The server also hashes the currency contract in order to produce the ASSET TYPE ID, which it also returns to the client.
User saves the Issuer account on his local side. Issuer accounts are allowed to go negative.

	public native void **getContract**(String SERVER_ID, String USER_ID,
	   String ASSET_ID);
Now ANY user can download a copy of that same contract, looking it up by the ASSET TYPE ID.
	
	public native void **getMint**(String SERVER_ID, String USER_ID,
	   String ASSET_ID);
Similarly, any user can also download a copy of the public Mint file for that ASSET TYPE ID.
USE CASE FOR THIS:
User wants to withdraw cash.
Wallet software is unable to generate prototokens for withdrawal because there is no Mint file (with public keys.)
Wallet software then sends a getMint message. When server replies, the mint file is saved to disk and then
the withdrawal transaction can be put together.
(If Mint file is already there, just skip straight to the withdrawal transaction.)

	public native void **createAssetAccount**(String SERVER_ID, String USER_ID,
	  String ASSET_TYPE);
Alice has a friend who trades in Anon-E-Gold. Alice wants to trade in Anon-E-Gold, too.
Alice sends this message to the server with any asset type ID she chooses.
Server replies with a copy of the new asset account, which wallet saves to disk.
The new asset account appears in a list with the others.

EVERY WALLET HAS A FEW BASIC LISTS:
--- A list of pseudonyms (user IDs, aka PGP key pairs)
--- A list of asset accounts.
--- A list of issuer accounts (if any.)
--- A list of server contracts...
--- A list of mints (one for each asset account theoretically.)
	
	public native void **getAccount**(String SERVER_ID, String USER_ID,
	  String ACCT_ID);
User has just performed a transaction which may have altered the account balance.
But the user will not actually see the change in balance unless he downloads the latest account
file from the server.
THEREFORE, any action by the wallet where a balance change is expected, should be followed
by sending this message (getAccount) so that the change can be confirmed.
EXAMPLE:
Alice has an account containing 10.
Alice withdraws 10.
(Wallet sends a withdrawal message.)
(Server sends a reply acknowledging the withdrawal and including some digital cash notes.)
(Wallet sends a getAccount message.)
(Server sends an updated copy of the account.)
Wallet displays the updated balance on the screen for Alice.

NOTE: Soon transactions will have built-in balance agreement, so getAccount won't actually be
used THAT often, but there will always be cases where the user wants to see the server's copy
of the account file.


	public native void **getTransactionNumber**(String SERVER_ID,
		String USER_ID);
Every transaction request must be accompanied by a transaction number. Unlike the request number which
merely has to increment with each message, the transaction numbers are unique even across ALL USERS.
And the user cannot use any transaction number unless it has been issued to him by the server. With each
transaction request that comes in, the server looks up the user ID to insure that the number was assigned to
that user and has not already been burned up in a previous transaction.
USE CASE? ANY TRANSACTION must be accompanied by one of these numbers. If you are out of
these numbers, your requests to process certain transactions will fail before even sending the message
to the server (because it is unable to even form the message.)  This means that some of these voids are
actually going to become bools or ints.

	public native void **notarizeWithdrawal**(String SERVER_ID, String USER_ID, String ACCT_ID,
	  String AMOUNT);
User wants to withdraw cash. He selects the account (which could be specific to a server or which could be
distributed across multiple servers, depending on how you want to write the client.)
He enters the amount, and the message is sent.
(If he was out of transaction numbers, this is where the software would have to go and grab one of those
first, before processing the withdrawal request.)
The server replies with the success of the withdrawal. The server reply contains the cash.
OTLib will automatically save the cash into a purse on the client side.
Wallet application should load that cash immediately, as well as put it through a standard backup process.
Then the cash APPEARS ON THE SCREEN IN THE WALLET!  You can have cash for any asset type.
Cash is specific to server.

	public native void **notarizeDeposit**(String SERVER_ID, String USER_ID,
	   String ACCT_ID,
	   String THE_PURSE);
This is just like withdrawal, except you're sending cash instead of receiving it in the server reply.

	public native void **depositCheque**(String SERVER_ID, String USER_ID,
	   String ACCT_ID,
	   String THE_CHEQUE);
This is just like deposit, above, except you are depositing a cheque instead of a purse full of cash.

	public native void **withdrawVoucher**(String SERVER_ID, String USER_ID,
		String ACCT_ID,
		String RECIPIENT_USER_ID,
		String CHEQUE_MEMO,
		String AMOUNT);
This is just like withdrawing cash, except the money goes into a server account, and the server issues you
a "cashier's cheque" instead of cash. This needs to be saved on disk and in the wallet. The user can choose, 
at his leisure in the future, to DEPOSIT the cheque into one of his asset accounts. (See above.)

NOTE: Because cheques and vouchers can be "made out to" a specific User ID, likely, the wallet should
include a list of your friends User IDs in addition to your own Nyms. That way the Alice can click on the
person she wants the cheque made out to, selecting him from that list.

	public native void **notarizeTransfer**(String SERVER_ID, String USER_ID,
		String ACCT_FROM,
		String ACCT_TO,
		String AMOUNT,
		String NOTE);
User wants to initiate a direct account-to-account transfer of funds. (They must have the same ASSET TYPE.)
Unlike a cheque, which is made out to a User ID (or left blank), a transfer is "made out to" an Asset Account ID,
which cannot be blank.
When user initiates the transfer, the server will remove the digital funds from his asset account and move them
into the recipient's inbox (and the sender's outbox.) Only when the recipient accepts the transfer does it finish
the circuit into his account, after which point the sender no longer has the option to cancel the transfer.
User will see the funds disappear IMMEDIATELY from his account (software may want to call getAccount after
doing a transfer in order to show the balance change.)

User should also have visibility over his inbox and outbox for each account. If I click on my account, I should 
also see that I have a outgoing transfer in my outbox, and I should see that Bob sent me some money which
is waiting in my inbox.  I should be able to click on the outgoing transfer and cancel it. I should be able to click
on the incoming money and accept it. ETC.

	public native void **getInbox**(String SERVER_ID, String USER_ID,
		String ACCT_ID);
Let's say someone sent you a transfer. That money is sitting in your inbox. I bet you'd like to receive it into
your account, no?
How do you even know what is sitting in your inbox?
IMO, the wallet software should display the inbox when the user clicks on the account, as well as the outbox
whenever relevant. The wallet should have a "send and receive" type button where it grabs the latest version
of the inbox to see what's there. This is the message for doing that.

	public native void **processInbox**(String SERVER_ID,
		String USER_ID,
		String ACCT_ID,
		String ACCT_LEDGER);
Once you've received a copy of your inbox from the server, you have to click on the items within and decide 
whether to accept or reject them.  You accept the payment from Bob for $50. You reject the $600 invoice from
some creditor. Then the wallet ties all of these choices up into a message ledger and sends it over to the server
using this command.
I WILL HAVE TO PROVIDE ANOTHER FUNCTION(s) for you to construct this ledger in the first place, since
it may require several function calls in a loop to construct the ledger. Then you use this function to send it to
the server and process the user's inbox according to his wishes.	

GET TO THESE LATER:

	public native void **issueBasket**(String SERVER_ID,
	   String USER_ID,
	   String BASKET_INFO);
Basically for creating new basket currencies, or getting the ID if it already exists.

	public native void **exchangeBasket**(String SERVER_ID,
	  String USER_ID,
	  String BASKET_ASSET_ID,
	  String BASKET_INFO);
Basically for exchanging from your normal asset accounts into a basket account.

Both of the above functions will require separate preparation calls to construct the BASKET_INFO data. (Similar
to the message ledger, described above.) I will work with the client side developer to get him the functions as he
needs them to construct this BASKET INFO string.

