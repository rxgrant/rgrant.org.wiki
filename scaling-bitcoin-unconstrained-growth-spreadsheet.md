# Unconstrained User Growth Versus Full Node Requirements, During Transition to Payment Channels #

  * [as PDF](scaling-bitcoin-hongkong/btc-blocksize-unconstrained-per-user-with-comparison-20151206.pdf)

  * [as Excel Spreadsheet](scaling-bitcoin-hongkong/btc-blocksize-unconstrained-per-user-with-comparison-20151206.xlsx)

## Explanation ##

### background ###

To keep increasing in value, Bitcoin must add users without
destroying its story for ultimate financial independence.  The
**purpose of this spreadsheet is to highlight the tension** (in
the two red columns) between:

* money that is worth more *for attracting new users* through low
  fees; and

* money that retains its worth *through easier decentralization
  which protects financial independence*.

Ultimate financial independence relies on the number of full
validating nodes much more than the number of mining pools,
because

* there should be many more validating nodes, and

* they should be in households; which are much harder to control
  than businesses.

### mining centralization can be addressed ###

Miner centralization is normal, temporary, and changeable.  It's
normal because electricity rates vary around the world, and
miners in some areas have an inherent advantage; at least until
the northern hemisphere starts using renewable electrical
heating.  It's temporary because if you look at the history of
miners and pools, they change; and also hardware developments
(like 21co's mini-miner) could change the landscape.  It's
changeable because software developments like IBLT and the fast
relay network can drastically improve propagation rates for
miners, to the point that they only need send two bytes (of
nonce) to a well-positioned hub, to announce a new block.

In proposals that allow miners to choose paramaters, a persistent
landscape of miner centralization could be created.  This
spreadsheet assumes no such mechanism is in play.

### more about household nodes ###

Rational miners should desire that validating nodes protect miners
from the full liability of choosing the rules and the transactions
they will include.

Although software improvements are needed to make running a full
node at home easy, the slowest-growing aspect of computer
architecture, that nodes depend on, is deployed bandwidth.

### the BIPs aren't offering guidance ###

BIP100, BIP105, and BIP106 buy a market solution at the cost of
abdicating full node responsibility for navigating infrastructure
limitations.  They do not offer suggestions as to how miners
should choose what is best.

BIP101 and BIP103 extrapolate technical growth through time (one
more daringly than the other), yet do not explain what the key
metric would be to measure whether their aim was correct.

BIP102 looks for temporary compromise, without asking what would
be necessary to make sound decisions.

This spreadsheet asks: (for a chosen new user rate) **What is the
explicit network bandwith cost, and implied centralizing effect
against full nodes, of blockchain growth necessary to keep fees
from driving away new users?**

### censorship resistance is critical ###

Bitcoin, by design, requires allowing financial privacy (as
explained well in BIP100 on page 2, section: "Censorship
resistance: an engineering requirement"), because all the tools to
deliver it are built on the same censorship resistance that
Bitcoin uses to prevent reversing posted transactions, and uses to
keep its supply algorithm inviolate.
