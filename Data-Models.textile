This page is about clarifying the Data Model

WALLETS HAVE:
  any number of NYMS (Pseudonyms)
  any number of SERVER CONTRACTS (transaction servers)
  any number of ASSET CONTRACTS (asset types)
  any number of ASSET ACCOUNTS (where funds go)

A NYM may be registered at any SERVER, and will have the same Nym ID (and public key) on every server.

A NYM may create many ASSET ACCOUNTS on any SERVER. An Asset Account lives on a single server.

Each ASSET ACCOUNT has 1 ASSET TYPE (the currency contract), 1 SERVER (the server contract), and 1 Nym (the owner/signer).
