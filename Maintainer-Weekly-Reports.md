This page provides weekly reports about time spent and goals
accomplished by the current Bitcoin.org maintainer.
New reports are normally add at end of day Friday.  Old reports may be
edited to add PR/issue numbers when they become available.

## 2014-03-14 to 2014-03-20

*By interim maintainer Dave Harding, <dave@dtrt.org>*

This week's goals: finish and PR the glossary/search features; finish
and PR the html proofer code; check and merge the updated Russian
translation

| Hours | PR/Issue | Description |
|-------|----------|-------------|
| 17.8  | 793      | New glossary page
| 2.9   | 789      | Merge HTML proofer commit, wrestle with build server
| 1.8   | None     | Try to figure out translations
| 1.4   | None yet | Work on producing an ebook format of devguide
| 1.1   | 787      | Review and merge Russian translation
| **25.0**  | **Total** | **Total maintainer time spent this week**

Next week's goals: finish producing rough ebook as requested on mailing
list, work on site build backend, start writing op code documentation as
outlined in recent quarterly report.

## 2014-03-06 to 2014-03-13

*By interim maintainer Dave Harding, <dave@dtrt.org>*

This week's goals: finish up README move/rewrite to help make
volunteering easier, continue searching for new wallet volunteers,
finish new dev docs glossary. Also, if possible, look into making build
system use `bundler` for all builds in a reasonably secure way.

| Hours | PR/Issue | Description |
|-------|----------|-------------|
| 14.4  | 793 | Write new glossary entries (finished; not yet edited/proofread)
| 4.9   | 793 | Add extra search capabilities to glossary search; also started creating new QA tests that encompass the glossary (see html proof below)
| 1.6   | 789 | Wrote code to use Ruby html proof to validate internal links
| 20.9  | **Total** | **Total maintainer time spent this week**

Some accomplishments:

* None this week.  However, I can't wait to show off the new glossary and search features.

Next week's goals: finish and PR the glossary/search features; finish
and PR the html proofer code; check and merge the updated Russian
translation


### 2014-02-28 to 2014-03-06

*By interim maintainer Dave Harding, <dave@dtrt.org>*

This week's goals: finish up README move/rewrite to help make
volunteering easier, submit quarterly sponsorship report, continue
searching for new wallet volunteers, create new dev docs glossary.
Also, if possible, look into making build system use bundler for all
builds in a reasonably secure way.

| Hours | PR/Issue | Description |
|-------|----------|-------------|
| 12.4  | 793 | Code YAML-based glossary and autocrossref link generator (status: coding complete, unless bugs are discovered; currently converting old autoxref links to glossary entries)
| 8.7   | 277      | (Open) Discuss removing web/cloud wallets (time includes replying to private emails)
| 5.0   | None     | Finish writing quarterly site report for Bitcoin Foundation ([completed report PDF](https://github.com/harding/meta.bitcoin.org/raw/master/reports/bco-report-decjanfeb2015/bco-report-decjanfeb2015.pdf))
| 2.0   | 778      | (Open) Find new wallet volunteers (time includes posting on Reddit [here](http://www.reddit.com/r/Bitcoin/comments/2y3xvc/bitcoinorg_volunteer_needed_for_wallet_reviews/cp62rqc) and replying to private email
| 0.5   | Various  | Reply to and merge various issues and PRs (time estimated)
| **28.6** | **Total** |  **Total maintainer time spent this week**

Some accomplishments:

* Published [quarterly
  report](https://github.com/harding/meta.bitcoin.org/raw/master/reports/bco-report-decjanfeb2015/bco-report-decjanfeb2015.pdf)
  and had some of our recent accomplishments promoted via a [blog
  post](https://blog.bitcoinfoundation.org/how-to-help-bitcoin-users-in-just-a-few-hours/)
  for the Bitcoin Foundation.

* Corresponded with a half dozen potential volunteers for the wallet
  section, and held a polite discussion about the future of the wallet
  page with several stakeholders in issue #277.

Next week's goals: finish up README move/rewrite to help make
volunteering easier, continue searching for new wallet volunteers,
finish new dev docs glossary. Also, if possible, look into making build
system use `bundler` for all builds in a reasonably secure way.

### 2014-02-21 to 2014-02-27

*By interim maintainer Dave Harding, <dave@dtrt.org>*

This week's goals: finish up README move/rewrite to help make
volunteering easier, extract and PR the agreed-upon parts of #751,
submit quarterly sponsorship report, review pending wallets.

| Hours | PR/Issue | Description |
|-------|----------|-------------|
| 5.0   | None     | Start writing quarterly site report for Bitcoin Foundation
| 3.0   | 711, 762, 763, 768, 767, 765 | (Merged) Merge new full node page and deal with related issues via GitHub and [Reddit](http://www.reddit.com/r/Bitcoin/comments/2wvdko/new_page_on_bitcoinorg_running_a_full_node/)
| 2.8   | 771      | (Merged) Backend: Test That Site Builds With Travis CI
| 2.0   | Various  | Events, various small PRs/issues (time estimate)
| 2.0   | 778      | (Open) Volunteer Needed For Wallet Reviews [email discussions related to this]
| 1.8   | 764      | (Merged) Releases: Variablize Release Notes
| 1.7   | 773      | (Open) QA: Site Build Problem Follow-Up
| 1.5   | 776      | (Merged) QA: Simplify Comparison Between Local And Remote Site Files
| 1.0   | None     | Email with potential volunteers
| 0.5   | 781      | (Pending) Add script used to build and update website
| **20.3** | **Total** | **Total maintainer time spent this week**

Some accomplishments:

* New full node page released, with 4,000 page views within four days
  and at least 200 upvotes on Reddit with a 98% upvote ratio.

* Travis CI implemented with the support of @theuni, @laanwj, and @sipa.
  Almost immediately, it caused one contributor to fix a build problem
  without anyone needing to tell him to.

* Made RPC/REST tables built via YAML rather than extended Markdown
  formatting for increased formatting flexibility, and made release
  notes controlled by variables rather than file name for easier editing
  and more flexibility.

A failure:

* Temporarily abandoned adding new wallets due to insufficient time.
  However, pleas made for additional volunteers made through the GitHub
  issue tracker, private email, and upcoming Quarterly Report.

Next week's goals: finish up README move/rewrite to help make
volunteering easier, submit quarterly sponsorship report, continue
searching for new wallet volunteers, create new dev docs glossary.
Also, if possible, look into making build system use bundler for all
builds in a reasonably secure way.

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



