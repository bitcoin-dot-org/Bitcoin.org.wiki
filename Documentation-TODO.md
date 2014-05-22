## Documentation TODO

### Additions Or Improvements Being Made Now

~~~
* [ ] @<person> <estimated completion date YYYY-MM-DD>: <description>
    * <subtask>
~~~

* [ ] @harding 2014-06-01: Generating transactions with RPCs walkthrough.
    * [ ] Describe regtest mode



### New Content Proposals

Please use this section to suggest content to be written for future versions of the developer guide or the developer reference.  (Or the forthcoming developer cookbook/developer examples/or whatever we name it.)  Major suggestions or proposals to make large changes to any of the documentation should be discussed on the [mailing list](https://groups.google.com/forum/#!forum/bitcoin-documentation).

~~~
* [ ] <proposal> @<proposer>
~~~

* [ ] Multisig wallets (hardware like Trezor or Software like GreenAddress.it) @harding
* [ ] Threshold signatures (alternative multisig) @harding
* [ ] Stealth addresses @harding
* [ ] Assurance contracts @harding
* [ ] Generating transactions with RPCs walkthrough @harding 
* [ ] Add a section about handling bitcoin values. @gmaxwell says: "you do NOT want to handle them as floats [and] you often don't want to handle them as doubles. Use of floats can produce weird results due to rounding, [so] it's best to use 64 bit integers. (The RPC has special formating that always displays the trailing zeros.) A lot of people making bitcoin software make the mistake of using whatever random floating point values they have handy and then really bad things happen.


## Improvements To Existing Content

* [ ] Point out that P2SH addresses start with a "3", and point out that the bitcoind create/addmultisig creates these style of addresses.
* [ ] Provide [anchor link affordance](https://github.com/saivann/bitcoin.org/issues/62) @saivann
