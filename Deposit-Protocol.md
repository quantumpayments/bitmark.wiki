## High Level Decentralized Deposit Concept

> A user deposits from a webid into a deposit account.

> The derivation of the deposit account is using asymmetric PKI.  

> A triple associating the crypto address with webid is added to the db for convenience, tho it could be derived each time, this will just speed up lookup.

> The wallet software is (optionally) notified when a deposit is made so that it can update balances.

> An insert (non marking) is made of type deposit between the crypto address and the webid balance.  The balance is now available to mark with.

> In theory the funds could then to pooled into the wallet crypto address, but in practice the source addresses do this anyway in the address pool on a typical crypto wallet.

> Withdrawals are made periodically off site, by agreement, and will eventually be decentralized.  It is of course possible for OTC withdrawals to happen e.g. Alice pays bob 100k marks and bob verifies that the tx seems legit, and if satisfied, fires up his client and pays alice.  This should be encouraged.  The see the [withdrawals](https://github.com/quantumpayments/bitmark/wiki/Withdrawals) wiki page will have more details.

> **All funds are kept in cold storage off site**

## Deposit Reference Protocol

1. Every user has a unique [WebID](http://webid.info/) U.  This can be a looser form than the official spec, any URI that directly or indirectly denotes a user, to maximize network economics.

2. Given a ledger L, Alice would like to deposit crypto currency into the ledger.

3. The ledger L must derive a unique deposit address from U, address(U, L) = D.

4. The Ledger L has an RSA key pair and uses the private key to encrypt the WebID, encrypt(U).  A SHA256 can then be taken to normalize the value, SHA256(encrypt(U)).  Finally this can be converted to a crypto currency public key using typical ECC.  ECCPubKey(SHA256(encrypt(U))) = D.  The private key is kept in cold storage.

5. The typical workflow is that Alice requests an address from a Ledger L.  The Ledger replies with deposit address D.  Alice then deposits N coins in the deposit address.  The ledger sees the deposit and now has a proof of funds, and owns the coins and increments the balance in the ledger by adding a deposit transaction.  The new coins are ready to spend.

This ties in to the decentralized withdrawal protocol.