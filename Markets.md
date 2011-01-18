Right now I've got the markets coded and trading. You can put an offer on a market. (There may be a hundred other offers already there... each with their own terms and limits.)

You'll always get the lowest price on the market if you're buying, or the highest price if you're selling. (As long as there are offers within your range.)

Your offer may trade many times before it is done, and against *multiple other offers* on the market. After each trade, OTCron will drop a receipt into the respective inboxes for the 4 asset accounts involved. (A trade involves, say, a buyer and seller *bitcoin* acct, and a buyer and seller *WoW gold* account. That's 4 asset accounts total, with each Nym controlling two accounts.)

When your offer has completed its terms, OTCron then removes it from the market.

You can configure your offer as a "day order" (date range) and/or as a "stop order" (only activate onto the market when price reaches X level) and/or as a "limit order" (only allow trades at a certain price point) and/or as a "fill-or-kill order" (each trade against a given offer must occur in minimum increments.)

OT Markets also support market granularity, meaning that the price of wheat on the 5000 bushel market might be cheaper, per bushel, than the price of the same wheat on the 10 bushel market. This means that traders would be able to profit by purchasing in bulk and then breaking up the wheat to be sold in smaller chunks (on smaller granularity markets.)

You could also use the markets for trading currency baskets (since OT supports baskets).

Since each asset type on OT is based on a currency contract, you could even issue futures contracts and other options, and use OT for trading futures on markets, or baskets of futures, etc etc.

Current drawbacks: (1) OT is very new and has not been tested with users in the real world. The version is v0.44 as I write this. I'm very proud of it, but it is brand spanking new, so you have to take that into account.  (2), the keysize is still restricted to 1024. Since the software is still experimental, I haven't added any other keysizes yet, but that will be necessary if you are using it for real trades, FYI. and (3) the markets are the newest instrument, and so the API basically only lets you add an offer to a market. There's like one function in the API for markets. I will have to add a couple more functions I think, for the markets to be used for real.  But it won't be hard, and I am very supportive of any developers using the OT [[API]].

Here's the issue market offer API call:

```

// --------------------------------------------------
/// ISSUE MARKET OFFER
///
void 
// Notice the return value is void. Use OT_API_PopMessageBuffer() to check for server replies.
OT_API_issueMarketOffer  
	(const char * SERVER_ID,// The OT API uses the server ID to look up the connect info from the server contract.
	const char * USER_ID,	// UserID (NymID) is a hash of the public key. ServerID (above) is a hash of server contract. 
	// -------------------------------------------
	const char * ASSET_TYPE_ID, // Perhaps this is the wheat market.
	const char * ASSET_ACCT_ID, // This is my wheat account.
	// -------------------------------------------
	const char * CURRENCY_TYPE_ID, // Perhaps I'm buying the wheat with rubles.
	const char * CURRENCY_ACCT_ID, // This is my ruble account.
	// -------------------------------------------
	const char * MARKET_SCALE,		// Defaults to minimum of 1. Market granularity.
	const char * MINIMUM_INCREMENT,		// This will be multiplied by the Scale. Min 1.
	const char * TOTAL_ASSETS_ON_OFFER,	// Total assets available for sale or purchase. Will be multiplied by minimum increment.
	const char * PRICE_LIMIT,		// Per Minimum Increment...
	int	bBuyingOrSelling); // Actually OT_BOOL. SELLING == OT_TRUE (1), BUYING == OT_FALSE (0).
```

For all you web guys, the "const char *" means that parameter is passed as a string.
