A user deposits from a webid into a deposit account.

The derivation of the deposit account is using asymmetric PKI.  

A triple associating the crypto address with webid is added to the db for convenience, tho it could be derived each time, this will just speed up lookup.

The wallet software is (optionally) notified when a deposit is made so that it can update balances.

An insert (non marking) is made of type deposit between the crypto address and the webid balance.  The balance is now available to mark with.

* All funds are kept in cold storage off site *