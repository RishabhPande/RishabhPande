**Try it:** [Play MandateBreaker](https://huggingface.co/spaces/RishabhPande/mandatebreaker) · [Check your leaderboard gap with agentstats](https://github.com/RishabhPande/agentstats)

<img src="assets/banner.svg" width="100%" alt="Rishabh Pande: fraud, identity and KYC data science. Testing how fraud models and AI agents fail, in the open."/>

I lead data science for fraud, identity and KYC. This GitHub is where I test, in public, how fraud models and AI agents fail, and publish the benchmarks and tools that come out of it.

<p>
  <a href="https://www.linkedin.com/in/rishabhpande/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://scholar.google.com/citations?user=wt7gBXEAAAAJ"><img src="https://img.shields.io/badge/Google_Scholar-4285F4?style=flat-square&logo=google-scholar&logoColor=white" alt="Google Scholar"/></a>
  <a href="https://orcid.org/0009-0004-1901-7109"><img src="https://img.shields.io/badge/ORCID-A6CE39?style=flat-square&logo=orcid&logoColor=white" alt="ORCID"/></a>
  <a href="https://huggingface.co/RishabhPande"><img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face"/></a>
  <a href="mailto:rish.pande@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

**Co-inventor**, [U.S. Patent No. 12,810,299](https://eureka.patsnap.com/patent/US12810299B2) (granted Nov 24, 2026) · **51 peer reviews** for IEEE Access, Pattern Recognition, Knowledge-Based Systems, Expert Systems with Applications, ACM TKDD, FAccT 2027 and WWW 2027 · **Committee member**, IEEE-USA AI and IP Ad Hoc Committee (appointed Dec 2026)

## Start here

<a href="START-HERE.md"><img src="assets/research-map.svg" width="100%" alt="One question, three projects: agentrisk measures how often fraud models decline legitimate AI agents, know-your-agent verifies who authorized an agent and what it may do, and fraud-eval tests any fraud detector with cost in mind."/></a>

| Project | What it answers | Paper / data |
|---|---|---|
| [agentrisk](https://github.com/RishabhPande/agentrisk) | How often do fraud models decline legitimate AI shopping agents, and what fixes it? On the benchmark, a standard model declines 94.6% of legitimate agent purchases; the AgentGate policy cuts that to 1.7%. Synthetic sessions, not production numbers. | Preprint "Automation Is Not Intent", [DOI](https://doi.org/10.5281/zenodo.23477625) |
| [know-your-agent](https://github.com/RishabhPande/know-your-agent) | When an AI agent pays for someone, which agent is it, who authorized it, and what is it allowed to do? Signed, scoped, revocable credentials with an audit trail. | v0.2.0, FastAPI demo |
| [fraud-eval](https://github.com/RishabhPande/fraud-eval) | Can an LLM-based fraud or abuse detector catch attacks without blocking real users, and what does each decision cost? | [Dataset](https://huggingface.co/datasets/RishabhPande/fraud-eval) · [Leaderboard](https://huggingface.co/spaces/RishabhPande/fraud-eval-leaderboard) · [DOI](https://doi.org/10.5281/zenodo.23695132) |

New here? [START-HERE.md](START-HERE.md) maps every repo to that question.

## More work

- **Evaluation:** [agentstats](https://github.com/RishabhPande/agentstats) (is that leaderboard gap real, and how many runs do you need), [feature-contracts](https://github.com/RishabhPande/feature-contracts) (reproduction package, IEEE CCWC 2027)
- **Agent security:** [memory-poison-lab](https://github.com/RishabhPande/memory-poison-lab) (poisoning agent memory and proving the repair), [agent-retry-rodeo](https://github.com/RishabhPande/agent-retry-rodeo) (agent recovery after failed tools)
- **Fraud and AML:** [GNN-fraud-ring-detection](https://github.com/RishabhPande/GNN-fraud-ring-detection) (graph networks from scratch, zero dependencies), [fraud-rings](https://github.com/RishabhPande/fraud-rings), [stream-fraud](https://github.com/RishabhPande/stream-fraud), [watchlist-diff](https://github.com/RishabhPande/watchlist-diff), [aml-sanctions-ml](https://github.com/RishabhPande/aml-sanctions-ml)
- **Learning:** [tiny-ml-lab](https://github.com/RishabhPande/tiny-ml-lab), one classic ML algorithm a day in numpy, built to be forked

<p align="center"><a href="https://github.com/RishabhPande/agentstats"><img src="https://raw.githubusercontent.com/RishabhPande/agentstats/main/docs/leaderboard_uncertainty.png" alt="Ten repeated runs of the same 12 agent configurations on SWE-bench Verified: the top spot changes between runs" width="85%"></a><br><sub>Ten repeated runs of the same 12 agents on SWE-bench Verified. Two tied agents swap first place, so one published run can crown either. Data: ASSERT-KTH (CC-BY-4.0).</sub></p>

## Papers

- **Accepted:** A Synthetic Evaluation of Layer-2 Alert Combination for Fraud-Attack Episodes, IEEE Access, [DOI](https://doi.org/10.1109/ACCESS.2026.3764188) · Feature Contracts, IEEE CCWC 2027 · Correspondence in JAMIA and in Frontiers of Computer Science
- **Preprints:** Selection-Aware Certification of Client-Constrained Fraud Rule Portfolios Under Synthetic Distribution Shift (with Yu Zeng), arXiv:2611.18687 · Automation Is Not Intent (AgentRisk), [Zenodo](https://doi.org/10.5281/zenodo.23477625) · fraud-eval, [Zenodo](https://doi.org/10.5281/zenodo.23695132)
- **Under review:** SN Computer Science, Engineering Applications of AI

Full list on [Google Scholar](https://scholar.google.com/citations?user=wt7gBXEAAAAJ).

## Writing

On what fraud software does to the people it gets wrong.

- [The other side of program integrity: What is the cost of stopping the wrong payment?](https://federalnewsnetwork.com/commentary/2026/12/the-other-side-of-program-integrity-what-is-the-cost-of-stopping-the-wrong-payment/), Federal News Network
- [How to spot medical identity fraud at the front desk before it reaches a claim](https://www.medicaleconomics.com/view/how-to-spot-medical-identity-fraud-at-the-front-desk-before-it-reaches-a-claim), Medical Economics
- [When Bots Are the Buyer: Audit Testing for AI-Assisted Payments](https://internalaudit360.com/when-bots-are-the-buyer-conducting-audit-testing-for-ai-assisted-payments/), Internal Audit 360
- [When Fraud Detection Gets It Wrong, Customers Shouldn't Have to Disappear](https://aijourn.com/when-fraud-detection-gets-it-wrong-customers-shouldnt-have-to-disappear/), The AI Journal
- [The Fraud Ring Hiding in Plain Sight: Why Blocking Individual Accounts Is No Longer Enough](https://cyberdefensemagazine.com/newsletters/december-2026/index.html#p=281), Cyber Defense Magazine, December 2026 edition, page 281
- [NJ holiday shoppers are paying for faulty AI fraud checks](https://www.northjersey.com/story/opinion/2026/11/24/nj-consumers-need-protections-faulty-artificial-intelligence-opinion/92849919007/), USA TODAY Network
- [Credit Unions Feel Fraud First](https://cutimes.com/2026/11/30/credit-unions-feel-fraud-first/), Credit Union Times
- [Coordinated Abuse Across Cloud-Native Services: Why Per-Service Signals Miss the Attack](https://cloudnativenow.com/contributed-content/coordinated-abuse-across-cloud-native-services-why-per-service-signals-miss-the-attack/), CloudNativeNow
- [AI is harming Jersey Shore tourism](https://pressofatlanticcity.com/opinion/letters/article_ad7f0313-0c6e-46da-aca6-022ac713304b.html), Press of Atlantic City
- Quoted in [Incident Response Plan for Cyber Attack: 25 Experts Share Steps](https://graylinepost.com/article/incident-response-plan-for-cyber-attack/), Grayline Post
- Quoted in [Expert Predictions for Cybersecurity in 2027, Part 2](https://techround.co.uk/cybersecurity/expert-predictions-for-cybersecurity-in-2027-part-2/), TechRound
- Quoted in [Bitcoin ATM Scams and Fees: 7 Experts on the Trap Buyers Miss](https://usacryptoreports.com/bitcoin-atm-scams-fees-experts/), USA Crypto Reports
- [Interview, Unite.ai](https://www.unite.ai/rishabh-pande-ml-and-ai-researcher-interview-series/)

<sub>Everything here runs on synthetic or public data. No production data, no real transactions, no real people.</sub>
