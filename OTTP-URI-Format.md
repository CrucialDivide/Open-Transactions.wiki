[[http://en.wikipedia.org/wiki/URI_scheme]]

OTTP is a URI format that can be used in hyperlinks in web pages.  This allows users to easily perform OT commands simply by embedding an OTTP link in the web page.  The main advantage is that OTTP apps can be developed with regular web scripting, without much skills required such as Javascript, etc.  All that is required is a knowledge of the system and the OTTP URI format.

USE CASES:

a link should be able to perform the following:

1 Send a Nym a Message.  ex.  `OTTP://nym=123fae34sdfsd3rsfsd;msg="hello world!"`

2 Transfer funds. ex.  `OTTP://src=234jjk234kj234jk23l423;dst=34nnskfsdui923jkwekrjfsd;amt=234.344`.  also supports 'default' accounts which are set in the GUI, so the web app does not have to specify what the src account is.  This most likely is the most common usage.  Web developers will want an easy way to trigger a payment from one account to another.  In addition to initiating simple transfer functions, it can also pass in a message to the GUI to allow for more friendly CONTEXT SPECIFIC messaging to the GUI so the user feels more comfortable with the transfer.  For instance the link will have another field, htmlmsg that has HTML data that displays nice graphics and confirms with the user to whom they are about to pay and for what reason.  This HTML will appear IN THE OT GUI, and that is key for user confidence.  There may also be other, simpler ways of performing messaging that do not require such verbose links.  Similar formats can be developed for untraceable transfers and can easily be supported in the GUI.

ex. `OTTP://src=SRCACCOUNT;dst=DSTACCOUNT;amt=123.44;msg=<div><h1>You are about to pay FellowTraveller E-Banking Services</h1><p>please confirm</p><img src="fellowtraveller-logo.gif"></div>`

this gives application programmers a lot of power in how the payment process looks to the user.  Better features here can be developed.


FILETYPES

also, some file types in hyperlinks will trigger the gui.  for instance, checks, cash, vouchers can be embedded as files in web pages and be picked up automatically when clicked.  ie. The voucher will be downloaded as a file, the GUI will pick it up, prompt the user, and inform the user the voucher has been processed.  This also suggests another important usage: Web Servers will be generating vouchers, checks, cash and other instruments so these functions need to be available to web scripting languages such as PHP.

this means we need a special file type suffix and that suffix needs to be associated with the GUI application.


