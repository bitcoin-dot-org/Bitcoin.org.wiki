## Documentation TODO

### Additions Or Improvements Being Made Now

~~~
* [ ] @<person> <estimated completion date YYYY-MM-DD>: <description>
    * <subtask>
~~~

* [x] @harding 2014-10-26: Expand P2P Networking & Operating Modes sections. (DevRef sections expanded; work on DevGuide sections delayed until changes for Bitcoin Core 0.10 implemented.)

#### Changes For Bitcoin Core 0.10

*Expected release date: ~January 2015.*

Thread: https://www.mail-archive.com/bitcoin-development@lists.sourceforge.net/msg06395.html

* [x] Describe headers first 
* [ ] Describe autoprune if added.  See [pull #4701](https://github.com/bitcoin/bitcoin/pull/4701)
* [ ] Update `submitblock` RPC with new reject reasons.  See pull #3727
* [ ] Maybe update `getblocktemplate` with proposal support.  See pull #1816
* [ ] If pull #5077 or #5075 get merged, update `OP_RETURN` description
* [ ] **Describing floating fees. See pulls [#3959](https://github.com/bitcoin/bitcoin/pull/3959) and [#4250](https://github.com/bitcoin/bitcoin/pull/4250)**
* [ ] Describe the HTTP REST interface in the API doc.  See pull #2844
* [ ] Describe floating fees
* [ ] Mention new command `bitcoin-tx` or maybe fully document it
* [ ] Describe watch-only



### Good Content For New Writers

To help contribute to the Bitcoin.org documentation, you can write about
one of the following topics pre-vetted by the [mailing list][].  To
claim a topic, move it to the Being Made Now section above.  Make sure
you also read the contributing [readme][], and feel free to ask any
questions on the mailing list.

* [ ] Multisig wallets like GreenAddress.it
* [x] Hardware wallets like Trezor
* [ ] Assurance contracts such as those created by [Lighthouse](http://blog.vinumeris.com/2014/05/17/lighthouse/)
    * [ ] Mention that the recipients of assurance contracts can pay to their own contract to guarantee that they meet their goal and receive the funds.
* [ ] Document BIP62 changes which will be soft fork introduced at some point in the future
* [ ] Prepare documentation for floating fees currently in the main branch and scheduled for the 0.10 release.



### New Content Proposals

Please use this section to suggest content to be written for future versions of the developer guide or the developer reference.  (Or the forthcoming developer cookbook/developer examples/or whatever we name it.)  Major suggestions or proposals to make large changes to any of the documentation should be discussed on the [mailing list][].


~~~
* [ ] <proposal> @<proposer>
~~~

* [ ] Add a section about handling bitcoin values. @gmaxwell says: "you do NOT want to handle them as floats [and] you often don't want to handle them as doubles. Use of floats can produce weird results due to rounding, [so] it's best to use 64 bit integers. (The RPC has special formating that always displays the trailing zeros.) A lot of people making bitcoin software make the mistake of using whatever random floating point values they have handy and then really bad things happen.
* [x] Describe the memory pool.  May require one section for the Guide and another section for the Reference. @harding
* [ ] Either add a section or find a document to link to about the basics of public key cryptography. @harding
* [ ] Add a subsection to contracts about fidelity bonds @harding
* [ ] How to run multiple nodes in regtest mode (see examples in qa/rpc-tests/) @harding
* [ ] Examples: how to parse a rawtransaction into its part (see code in Electrum or find some MIT-licensed code) @harding
* [ ] Examples: create a micropayment channel using bitcoinj @harding
* [ ] Examples: extend BIP70 example to handle receiving a Payment message and sending a PaymentACK message.
* [ ] Describe how an organization can setup a full node as a "border router" for communication with the full network and then use SPV nodes that connect to that router for managing wallets and other tasks.



## Improvements To Existing Content

* [ ] Point out that P2SH addresses start with a "3", and point out that the bitcoind create/addmultisig creates these style of addresses.


### Someday Content

Content which participants on the mailing list have decided to avoid
writing about in depth until an implementation (preferably open source),
a BIP, or (best of all) both are available. However, a short description
linking to an off-site discussion would be fine.

* [ ] Threshold signatures (alternative multisig)
* [ ] Stealth addresses

### Recurring Todos

As long as new content is being actively added to the guide, some tasks will need to be repeated on occasion.

* [ ] Add autocrossref and manual cross-reference links from older content to recently-added content. (Last done 2014-05-01)
* [ ] Re-read documentation looking for inconsistencies in terminology, style, etc.  Be sure to also check illustrations.  (Last done 2014-05-09)


[mailing list]: https://groups.google.com/forum/#!forum/bitcoin-documentation
[readme]: https://github.com/bitcoin/bitcoin.org#how-to-participate