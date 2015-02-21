This page provides weekly reports about time spent and goals
accomplished by the current Bitcoin.org maintainer.
New reports are normally add at end of day Friday.  Old reports may be
edited to add PR/issue numbers when they become available.

### 2014-02-14 to 2014-02-20

*By interim maintainer Dave Harding, <dave@dtrt.org>*

This week's goals: continue to try to make volunteering easier by
improving site docs, review remaining pending wallets, review [pending
full node docs](https://github.com/bitcoin/bitcoin.org/pull/711) once 0.10.0 is released so that they can be
published.

Time this week was spent:

| Hours | PR/Issue | Description |
|-------|----------|-------------|
| 13.4  | [751](https://github.com/bitcoin/bitcoin.org/pull/751)      | (Closed) Releases: Variablize Code For Bitcoin Core Releases
| 4.5   | [758](https://github.com/bitcoin/bitcoin.org/pull/758)      | (Pending) Dev Docs: Add Inline Template Plugin And Use It For RPC/REST
| 4.3   | [757](https://github.com/bitcoin/bitcoin.org/pull/757)      | (Closed) Dev Docs: Reformat RPC/REST Tables To 2 Lines Per Entry
| 4.2   | [753](https://github.com/bitcoin/bitcoin.org/pull/753)      | (Pending) DON'T MERGE: Adding Psuedo-Type Info To RPC/REST JSON
| 3.6   | None Yet | Unfinished project to convert README.md into /en/site-documentation.md
| 0.7   | None     | Translation coordination on Transifex
| 0.5   | [711](https://github.com/bitcoin/bitcoin.org/pull/711)      | (Pending) Add Basic "How To Run A Full Node" Page
| 0.4   | None     | Emails re Bitcoin-Development mailing list
| 0.4   | [664](https://github.com/bitcoin/bitcoin.org/pull/664)      | (Merged) Merge Bitcoin Core 0.10 Release
| **32.0** | **Total** | **Total maintainer time spent this week**

Some accomplishments:

* Helped release 0.10.0 without any problems (special thanks to Saïvann
  Carignan for fixing the torrent file at 03:00 EDT).

* RPC docs were described as useful on Bitcoin-Development mailing list
  by the OCaml-Bitcoin author, Dario Teixeira.

* A section about headers-first block downloading was added to the
  Developer Guide

* Wallet selection criteria was discussed among several key
  contributors, leading to a firm decision not to display
  poor-performing wallets on the Choose Your Wallet page.

Next week's goals: finish up README move/rewrite to help make
volunteering easier, extract and PR the agreed-upon parts of #751,
submit quarterly sponsorship report, review pending wallets.




### 2014-02-07 To 2014-02-13

*By interim maintainer Dave Harding, <dave@dtrt.org>*

This week's goals: make volunteering easier by improving site docs,
review pending wallets, and keep Bitcoin Core 0.10 release notes ready
for merge.

Time this week was spent:

| Hours | PR/Issue | Description |
|-------|----------|-------------|
| 5.3   | [730](https://github.com/bitcoin/bitcoin.org/pull/730) | Wallets/Celery: review celery wallet for possible inclusion
| 2.7   | [742](https://github.com/bitcoin/bitcoin.org/pull/742) | Site Docs: edit README.md to appeal for more volunteers
| 2.6   | [664](https://github.com/bitcoin/bitcoin.org/pull/664) | Downloads: Update (several times) PR adding Bitcoin Core 0.10.0 to website
| 2.0   | None | Email with contributors, both private and on [mailing list](https://groups.google.com/forum/#!topic/bitcoin-documentation/tqTMuvEQanY)
| 1.5   | None Yet | Unfinished project to convert README.md into /en/site-documentation.md
| 1.1   | None | Aborted project to split README into sections
| 0.5   | None | Write this report
| 0.2   | Several | Events: merge or close 7 event requests (issues)
| 0.2   | [737](https://github.com/bitcoin/bitcoin.org/pull/737) | Wallets/CoinJar: quick review; stopped when blocking issue discovered
| **16.1** | **Total** | **Total maintainer time spent this week**

Some accomplishments:

* During review of GreenBits wallet, discovered it would [accidentally download](https://github.com/bitcoin/bitcoin.org/pull/725#issuecomment-73322654) potentially gigabytes of extra information, allowing the wallet maintainer to fix the problem.
* During review of Celery wallet, [suggested several security improvements](https://github.com/bitcoin/bitcoin.org/pull/730#issuecomment-74216629) such as rejecting weak passphrases (implemented now), additional authentication for spending (under discussion), and reminding the user to activate two-factor authentication (under discussion).
* During review of CoinJar wallet, [discovered it does not support HTTP Strict Transport Security (HSTS)](https://github.com/bitcoin/bitcoin.org/pull/737), preventing us from adding a wallet that may allow man-in-the-middle attacks against users that don't constantly monitor whether they have an HTTPS connection.
* [Added 70 new lines](https://github.com/bitcoin/bitcoin.org/pull/742/files) of text to README.md helping new volunteers get started with Bitcoin.org.

Next weeks goals: continue to try to make volunteering easier by
improving site docs, review remaining pending wallets, review [pending
full node docs](https://github.com/bitcoin/bitcoin.org/pull/711) once 0.10.0 is released so that they can be
published.



