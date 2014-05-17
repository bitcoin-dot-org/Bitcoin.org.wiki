## General notes

For all style matters not explicitly covered in this guide, the authority is the Chicago Manual of Style, 16th Edition.

## Audience Description

Readers will primarily use this guide to build applications that use Bitcoin transactions. Therefore, the reader knows at least one full-featured programming language fairly well, including standard programming jargon, and will have received and sent at least one Bitcoin transaction using a common wallet application.

Readers will have read programming books before, so they will be prepared to skim over sections of examples and technical data during their first read, and will return to those sections of the guide when they need those details for implementation.

Readers are not expected to be an expert in any system used by Bitcoin, such as cryptographic hashing, cryptographic signing, peer-to-peer networking, stack programming, remote procedure calls, or [other things I haven't thought of yet]. However, readers will get bored if they do know about these things and must read a lengthy description of them, so brief descriptions or easy skimming should be emphasized.

Finally, readers are expected to be motivated to learn, so they do not need to be entertained or otherwise motivated to keep reading; it is enough to give them the facts as quickly as possible.

## Code formatting

To make this document easier to read, text inside code blocks should be modified as follows:

**Shortening strings**: Inside a string, bracket-elipse-bracket indicates a range of consecutive non-whitespace characters were omitted. For example, the hash of an empty string is e3b0[...]b855.

**Shortening lists**: On a line by itself, bracket-elipse-bracket indicates a range of consecutive lines were omitted. For example:

~~~
$ seq 1 5
1
2
[...]
5
~~~

**Splitting large strings**: When long strings are shown in their entirety, backslash-newline indicates a single string has been printed across multiple lines. For example, this is the full version of the first standard transaction ever made:

~~~
0100000001c997a5e56e104102fa209c6a852dd90660a20b2d9c352423edce25\
857fcd3704000000004847304402204e45e16932b8af514961a1d3a1a25fdf3f\
4f7732e9d624c6c61548ab5fb8cd410220181522ec8eca07de4860a4acdd1290\
9d831cc56cbbac4622082221a8768d1d0901ffffffff0200ca9a3b0000000043\
4104ae1a62fe09c5f51b13905f07f06b99a2f7159b2225f374cd378d71302fa2\
8414e7aab37397f554a7df5f142c21c1b7303b8a0626f1baded5c72a704f7e6c\
d84cac00286bee0000000043410411db93e1dcdb8a016b49840f8c53bc1eb68a\
382e97b1482ecad7b148a6909a5cb2e0eaddfb84ccf9744464f82e160bfa9b8b\
64f9d4c03f999b8643f656b412a3ac00000000
~~~

## Style

### References

**Internal Figures**: Figures included within the text shall be referred to by their relative position.  This is so the inclusion of a new figure, or the deletion of an old figure, does not force the re-numbering of all other figures and figure references.

* *The figure above shows the block chain*.
* *~~Figure 1 shows the block chain~~*.

### Punctuation

**Compound adjectives (hyphenation)**: Hyphenate them, unless the first part is an adverb (ending in "-ly", for example).

* *A UTXO used in multiple unconfirmed transactions is a likely sign of a double-spend attempt*.
* *Double-spend risk decreases with each confirmation*.
* *~~Successful miners receive a block reward of newly-created bitcoins~~*.

In these cases, "double-spend" is an adjective that modifies the word that follows it. However:

* *Criminals may attempt to double spend bitcoins to avoid payment*.
* *The Bitcoin protocol provides a confidence score as a guide to protect against double spends*. 

**Dashes**: Em dashes should be written as three hyphens --- as in this example --- with a space on either side.  En dashes (which show ranges of values, such as 1--10) should be written as two hyphens with no surrounding spaces.  Intra-word or connective hyphens should, of course, be written without any surrounding spaces.

**Periods**: One space after periods at the end of a sentence in pre-formatted text.  (This does not apply in Markdown or HTML text files.)

* "Every major style guide -- including the Modern Language Association Style Manual and the Chicago Manual of Style -- prescribes a single space after a period." -- Farhad Manjoo, Slate, http://www.slate.com/articles/technology/technology/2011/01/space_invaders.html

## Glossary

### Bitcoin 

1. Not capitalized when referring to value or currency. Follow the same rules as for "dollar" and "yen".
   * *I spent 0.05 bitcoins at the restaurant*.
   * *I love the feeling of bitcoins in my pocket*.
2. Capitalized when referring to something related to bitcoin that's *not* value. In these cases, treat it as if it's a proper name.
   * *I was 28 when I became involved in the Bitcoin community*.
   * *The Bitcoin white paper was a wake-up call*.
   * *The blockchain provides Bitcoin's ledger*.
3. Pluralized in normal fashion.
   * *I spent 0.05 bitcoins at the restaurant*.
   * *I have 3 bitcoins in my wallet*.
   * *You can buy my car for 4.5 bitcoins*.
4. Refers only to a specific cryptocurrency. Never use it to refer to other cryptocurrencies, e.g. Litecoin, Dogecoin, etc..
   * *~~My favorite bitcoin is Primecoin~~*.

### Block chain

Two words. Ordinary capitalization.

* *The block chain provides bitcoin’s ledger*.
* *His actions corrupted the block chain*.

### Change [output|transaction]

When referring to the part of a transaction input which is returned to the spender, “change”, try to use it with a clarifying modifier (as seen in the examples below) so the word doesn’t get confused with the regular English verb and noun words, change.

* *I spent the change transaction*.
* *Always use a new public key for your change output*.
* *You can resent change back to the same address*.

### Key pair

Two words.  Ordinary capitalization.

* *A private key and a public are the two parts of a key pair*.

### Money

Avoid using “money” when referring to bitcoin.  Use “bitcoin,” “millibit,” “satoshi,” or some other sub-bitcoin unit instead. 

* *Bitcoin transactions send ~~money~~ bitcoins*.

### ScriptSig/RedeemScript (scriptSig/redeemScript)

The scriptSig part of a transaction input or the redeemScript part of a scriptSig.  First letter follows common-noun capitalization rules; second S is always capitalized.  (This looks ugly and I (Harding) don’t like it, but I like the alternatives less.  I’m open to suggestions for improvement.)

* *In a pay-to-pubkey-hash input, the scriptSig contains the signature and full public key*.
* *In a pay-to-script-hash input, the scriptSig also contains the redeemScript*.

### Standard Transaction

A transaction which passes the bitcoind isStandard() test, indicating that it will be relayed or mined by default peers and miners.  Mainly Pay-To-PubkeyHash (P2PH) and Pay-To-ScriptHash (P2SH) transaction types.  Does not include genesis transactions.

* *The first standard transaction appeared in block 170*.

### Timestamp

One word. Ordinary capitalization. Noun, but can be turned into a verb (timestamp, timestamped, timestamping...).

* *The timestamp showed that Gupta's transaction occurred before Smith's*.
* *The block chain provides a timestamped record of all confirmed transactions*.