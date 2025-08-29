
<img width="8000" height="3000" alt="History of Mechanism Design for Public Goods" src="https://github.com/user-attachments/assets/63cb346a-d892-48d1-a6b6-c861594534a6" />

Source: [Recerts Journal](https://recerts.org/history)

# Awesome Public Goods Funding

> In the last decade, decentralized finance and blockchain technology sparked a renaissance in public goods mechanism design (“crypto mechanism design”). This is a curated guide to the field of public goods funding — spanning **digital commons** and **global public goods**, with a focus on **mechanism design and novel experimentation**.

---

## Contents

* [Key Organisations](#key-organisations)
  * [Web3 Public Goods Funding](#web3-public-goods-funding)
  * [Philanthropy](#philanthropy)
  * [Research Organisations](#research-organisations)
* [Funding Categories](#funding-categories)
* [Evaluation Metrics & Benchmarks](#evaluation-metrics--benchmarks)
* [Benchmark Mechanisms](#benchmark-mechanisms)
  * [Mechanism Comparison Table](#mechanism-comparison-table)
* [Notable Research & Papers](#notable-research--papers)
* [Events & Conferences](#events--conferences)
* [Tools & Platforms](#tools--platforms)
* [Case Studies](#case-studies)
* [Repositories & Datasets](#repositories--datasets)
* [Other Resources](#other-resources)

---

## Key Organisations

### Web3 Public Goods Funding

* [Gitcoin](https://gitcoin.co) — Quadratic Funding rounds for open-source and community public goods.
* [Protocol Labs](https://protocol.ai) — Research & infrastructure; funds mechanisms like Hypercerts.
* [Optimism Foundation](https://www.optimism.io/) — L2 blockchain pioneering RetroPGF.
* [Ethereum Foundation](https://ethereum.foundation) — Supports Ethereum ecosystem and public goods R\&D.
* [Drips](https://drips.network) — Streaming and programmable funding for open-source contributors.
* [Stellar](https://stellar.org/) — L1 blockchain focused on inclusive finance.

### Philanthropy

* [Skoll Foundation](https://skoll.org) — Social entrepreneurship and systems change.
* [Botnar Foundation](https://www.botnarfoundation.org/) — Youth well-being and cities.
* [Rockefeller Foundation](https://www.rockefellerfoundation.org/) — Sustainability and opportunity worldwide.
* [McGovern Foundation](https://mcgovern.org/) — Data-driven social good.
* [Bill & Melinda Gates Foundation](https://www.gatesfoundation.org/) — Global health, education, and poverty.
* [Swiss Foundations](https://www.swissfoundations.ch/) — Network of Swiss philanthropic foundations.

### Research Organisations

* [CEPS Basel](https://ceps.unibas.ch/en/) — Center for Philanthropy Studies.
* [VU Amsterdam Philanthropy](https://www.giving.nl/) — Trends in giving and volunteering.
* [ERNOP](https://ernop.eu/conference2025/) — European Research Network on Philanthropy.

---

## Funding Categories

* **Grants** — Traditional public/philanthropic R\&D funding.
* **Crowdfunding & Donations** — Community-backed support (e.g. [Wikimedia](https://en.wikipedia.org/wiki/Wikimedia_Foundation)).
* **Matching & Quadratic Funding** — Amplifies small donors ([WTF is QF](https://www.wtfisqf.com/)).
* **Prizes & Challenges** — Outcome-driven innovation ([XPRIZE](https://www.xprize.org)).
* **Impact Bonds** — Pay-for-success models ([Social Impact Bond](https://en.wikipedia.org/wiki/Social_impact_bond)).
* **Retroactive Funding** — Rewards for past impact ([RetroPGF](https://www.retropgf.com/)).
* **Market-Based** — Carbon markets, AMCs, PPPs.

---

## Evaluation Metrics & Benchmarks

* **Efficiency** — Pareto/allocative efficiency; cost-effectiveness in climate policy.
* **Equity & Fairness** — Lindahl pricing, no-envy, polluter-pays, proportional fairness.
* **Incentive Compatibility** — Strategy-proofness, collusion-resistance, truth-telling.
* **Budget Balance** — No deficit/surplus; strong vs. weak budget balance.
* **Core Stability** — Coalition-proof, voluntary participation, individual rationality.
* **Simplicity & Robustness** — Low complexity, convergence, Sybil-resistance.
* **Empirical Metrics** — Welfare achieved, distributional outcomes, participation rates, real-world impacts.

---

## Benchmark Mechanisms

* [Lindahl Pricing](https://en.wikipedia.org/wiki/Lindahl_equilibrium) — Pareto-efficient, budget-balanced; not incentive compatible.
* [VCG](https://en.wikipedia.org/wiki/Vickrey%E2%80%93Clarke%E2%80%93Groves_auction) — Strategy-proof, efficient; not budget-balanced.
* [Groves–Ledyard](https://www.jstor.org/stable/1914215) — Nash-implementable, budget-balanced; tested in labs.
* [Quadratic Voting](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2003531) — Expresses preference intensity; fairness vs. wealth concerns.
* [Quadratic Funding](https://arxiv.org/abs/1809.06421) — Efficient with subsidies; amplifies broad donor support; Sybil-prone.
* [Token Curated Registries](https://tokencuratedregistry.com/) — Decentralized curation; budget-balanced but plutocratic.
* [Assurance Contracts](https://en.wikipedia.org/wiki/Assurance_contract) — Threshold-based funding; core-stable; crowdfunding baseline.
* [Lotteries for Public Goods](https://www.jstor.org/stable/2677914) — Lottery incentives for contributions; raises funds but needs external pool.

### Mechanism Comparison Table

| Mechanism                        | Efficiency                            | Incentive Compatibility                   | Budget Balance                  | Fairness / Equity                                      | Notes / Use Cases                               |
| -------------------------------- | ------------------------------------- | ----------------------------------------- | ------------------------------- | ------------------------------------------------------ | ----------------------------------------------- |
| **Lindahl Pricing**              | ✔ Pareto-efficient (if truthful)      | ✘ Not IC (free-rider problem)             | ✔ Balanced (costs = benefits)   | ✔ Proportional to benefit; equitable in theory         | Theoretical ideal; requires full info & honesty |
| **VCG (Clarke Pivot)**           | ✔ Welfare-maximizing                  | ✔ DSIC (truthful)                         | ✘ Deficit (needs subsidy)       | Individually rational; not collusion-proof             | Baseline optimal outcome; info-heavy            |
| **Groves–Ledyard**               | ✔ Efficient at Nash equilibrium       | \~ Nash IC (not dominant-strategy)        | ✔ Balanced (self-financing)     | Symmetric penalty; some fairness                       | Lab-tested; stability depends on parameter      |
| **Quadratic Voting**             | ✔ Efficient in large populations      | \~ Approx. truthful; strategic in small n | N/A (credits may be artificial) | ✔ Minorities express intensity; wealth effects         | Governance & polling; fairness debated          |
| **Quadratic Funding**            | ✔ First-best (with subsidies)         | ✘ Sybil & collusion vulnerabilities       | ✘ Always deficit (needs pool)   | ✔ Amplifies broad donor support                        | Used in Gitcoin; identity checks required       |
| **Token Curated Registry (TCR)** | ✘ No welfare guarantee                | ✘ Not IC; multiple equilibria possible    | ✔ Stake redistribution          | Equity depends on token distribution (plutocracy risk) | Web3 curation (lists, oracles)                  |
| **Assurance Contracts**          | ✔ Core-stable threshold provision     | \~ Voluntary truthful pledging            | ✔ Balanced if no bonus          | ✔ Safe: refunds if fail                                | Crowdfunding baseline                           |
| **Lotteries**                    | \~ Approx. efficient with large prize | ✘ Not IC (gambling incentive)             | ✘ Needs external prize pool     | \~ Participation-driven; regressivity concerns         | State funding, charity raffles                  |

Legend: ✔ Yes, ✘ No, \~ Partial/Conditional, N/A Not applicable

---

## Notable Research & Papers

### Foundations & Classics

* Samuelson, P. A. (1954). *The Pure Theory of Public Expenditure*. [JSTOR](https://www.jstor.org/stable/1925895)
* Hardin, G. (1968). *The Tragedy of the Commons*. [Science](https://www.science.org/doi/10.1126/science.162.3859.1243)
* Ostrom, E. (1990). *Governing the Commons*. [Cambridge University Press](https://www.cambridge.org/core/books/governing-the-commons/7AB7AE11BADA84409C34815CC288CD79)
* Kaul, I., Grunberg, I., & Stern, M. (Eds.). (1999). *Global Public Goods: International Cooperation in the 21st Century*. [Oxford University Press](https://global.oup.com/academic/product/global-public-goods-9780195130522) • [PDF (UNDP/OUP)](https://www.ses.unam.mx/curso2014/pdf/Stiglitz.pdf)
* Pigou, A. C. (1920). *The Economics of Welfare*. [Online Library of Liberty (PDF)](https://files.libertyfund.org/files/1410/Pigou_0316.pdf)

### Mechanism Design Cornerstones

* Clarke, E. H. (1971). *Multipart Pricing of Public Goods*. [JSTOR](https://www.jstor.org/stable/30022651)
* Groves, T. (1973). *Incentives in Teams*. [JSTOR](https://www.jstor.org/stable/1914085)
* Groves, T., & Ledyard, J. (1977). *Optimal Allocation of Public Goods: A Solution to the “Free Rider” Problem*. [JSTOR](https://www.jstor.org/stable/1912672)
* Green, J. R., & Laffont, J.-J. (1979). *Incentives in Public Decision Making*. [Harvard (PDF)](https://scholar.harvard.edu/files/green/files/incentives_in_public_decision_making.pdf)
* Vickrey, W. (1961). *Counterspeculation, Auctions, and Competitive Sealed Tenders*. [JSTOR](https://www.jstor.org/stable/1906143)

### Quadratic Mechanisms

* Buterin, V., Hitzig, Z., & Weyl, E. G. (2018). *Liberal Radicalism: A Flexible Design for Funding Public Goods*. [arXiv](https://arxiv.org/abs/1809.06421)
* Lalley, S. P., & Weyl, E. G. (2018). *Quadratic Voting: How Mechanism Design Can Radicalize Democracy*. [AEA Papers & Proceedings](https://www.aeaweb.org/articles?id=10.1257/pandp.20181002) • [SSRN (WP)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2003531)
* Posner, E. A., & Weyl, E. G. (2018). *Radical Markets*. [Princeton University Press](https://press.princeton.edu/books/hardcover/9780691177502/radical-markets)

### Budget Balance & Alternatives

* Falkinger, J. (1996). *Efficient Private Provision of Public Goods by Rewarding Deviations from Average*. [ScienceDirect](https://www.sciencedirect.com/science/article/pii/0047272795004331)
* Walker, M. (1981). *A Simple Incentive Compatible Scheme for Attaining Lindahl Allocations*. [JSTOR](https://www.jstor.org/stable/1911126)
* Bagnoli, M., & Lipman, B. L. (1989). *Provision of Public Goods: Fully Implementing the Core through Private Contributions*. [JSTOR](https://www.jstor.org/stable/2297502)
* Morgan, J. (2000). *Financing Public Goods by Means of Lotteries*. [JSTOR](https://www.jstor.org/stable/2695947)
* Tabarrok, A. (1998). *The Private Provision of Public Goods via Dominant Assurance Contracts*. [Springer](https://link.springer.com/article/10.1023/A:1004997921056)

### Experiments, Dynamics & Human Factors

* Ledyard, J. O. (1995). *Public Goods: A Survey of Experimental Research*. [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6652)
* Healy, P. J. (2006). *Learning Dynamics for Mechanism Design: An Experimental Comparison of Public Goods Mechanisms*. [Journal of Economic Theory / ScienceDirect](https://www.sciencedirect.com/science/article/pii/S0022053105000931)
* Köster, R., … & Leibo, J. Z. (2022). *Human-centred Mechanism Design with Democratic AI*. [Nature Human Behaviour](https://www.nature.com/articles/s41562-022-01383-x)

### Digital Public Goods & Open Source

* Eghbal, N. (2016). *Roads and Bridges: The Unseen Labor Behind Our Digital Infrastructure*. [Ford Foundation (PDF)](https://www.fordfoundation.org/work/learning/research-reports/roads-and-bridges-the-unseen-labor-behind-our-digital-infrastructure/)
* Benkler, Y. (2002). *Coase’s Penguin, or, Linux and the Nature of the Firm*. [Yale Law Journal](https://digitalcommons.law.yale.edu/ylj/vol112/iss3/1/)

### Policy & Climate Clubs

* Nordhaus, W. (2015). *Climate Clubs: Overcoming Free-riding in International Climate Policy*. [PNAS](https://www.pnas.org/doi/10.1073/pnas.1501142112)
* Tirole, J. (2017). *Economics for the Common Good*. [Princeton University Press](https://press.princeton.edu/books/hardcover/9780691175164/economics-for-the-common-good)

---

## Events & Conferences

* [Funding the Commons](https://www.fundingthecommons.io/) — Mechanism design & funding models.
* [UN Open Source Week](https://opensource.org/blog/building-digital-public-goods-reflections-from-un-open-source-week-2025).
* [SustainOSS](https://sustainoss.org/) — Sustaining open source.
* [Global Digital Development Forum](https://digitaldevforum.com).
* [Effective Altruism Global](https://www.eaglobal.org).
* [Skoll World Forum](https://skoll.org/skoll-world-forum/).
* [UNFCCC COP](https://unfccc.int) — Global climate finance pledges.
* [European Philanthropy Calendar](https://philea.eu/event/philanthropy-calendar/).
* [Yale Philanthropy Conference](https://yalephilanthropyconference.com/).

---

## Tools & Platforms

* [Impala](https://impala.digital/) — Connecting nonprofits and funders.
* [ProPublica Nonprofit Explorer](https://projects.propublica.org/nonprofits/).
* [Open Collective](https://opencollective.com/).
* [Grants.gov](https://www.grants.gov).
* [IATI Datastore](https://iatistandard.org/en/using-data/).
* [Social Finance UK](https://www.socialfinance.org.uk).
* [Hypercerts](https://hypercerts.org).
* [GlobalGiving](https://www.globalgiving.org).
* [Kiva](https://www.kiva.org).
* [Our World in Data](https://ourworldindata.org).
* [Internet Archive](https://archive.org).

---

## Case Studies

* [Let’s Encrypt](https://letsencrypt.readthedocs.io/) — Free TLS certificates.
* [DHIS2](https://dhis2.org/invest-in-routine-systems/) — Open-source health data platform.
* [Wikipedia](https://en.wikipedia.org/wiki/Wikimedia_Foundation).
* [The Global Fund](https://www.theglobalfund.org).
* [Montreal Protocol](https://ozone.unep.org).
* [Peterborough SIB](https://en.wikipedia.org/wiki/Social_impact_bond).
* [Optimism RetroPGF](https://dspyt.com/retropgf-community).

---

## Repositories & Datasets

* [Digital Public Goods Registry](https://www.digitalpublicgoods.net/registry).
* [AidData](https://www.aiddata.org).
* [Our World in Data GitHub](https://github.com/owid).
* [Data.gov](https://www.data.gov).
* [EU Open Data Portal](https://data.europa.eu).
* [DPG Alliance Resources](https://github.com/DPGAlliance/dpg-resources).
* [OpenSpending](https://openspending.org).

---

## Other Resources

### Podcasts

* [Green Pill Podcast](https://greenpill.party) — Regenerative crypto & mechanism design.

### Blogs

* [Gitcoin Blog](https://gitcoin.co/blog).
* [Octant Blog](https://golem.foundation).

### Books

* [Impact Evaluation in Practice, 2nd Ed.](https://www.worldbank.org/en/programs/sief-trust-fund/publication/impact-evaluation-in-practice).

---

*Contributions welcome — open a PR or issue to add resources.*
