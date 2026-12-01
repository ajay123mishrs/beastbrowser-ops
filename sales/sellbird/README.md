# BeastBrowser — Sellbird (formerly Harvey) setup

Upstream: https://github.com/ethanplusai/sellbird
Run on a persistent machine with Python 3.11+ and an authenticated Codex or Claude Code CLI. GitHub is for configuration documentation, not running the sales agent or storing prospect PII.

## Install (Linux/macOS)
```sh
git clone https://github.com/ethanplusai/sellbird.git
cd sellbird
python3 -m venv .venv
source .venv/bin/activate
pip install -e .
cp .env.example .env
```
On Windows use `py -3 -m venv .venv` and ` .\.venv\Scripts\Activate.ps1` in PowerShell (without leading space).
Follow https://github.com/ethanplusai/sellbird/blob/main/docs/codex.md to authenticate and configure Codex. Edit .env locally following its comments. Never commit credentials or prospect data to this public repository.

```sh
sellbird train https://beastbrowser.com/
sellbird signals --confirm free
sellbird sending pause
sellbird discover
sellbird dashboard
```
Review generated configuration and signals against the playbook below before discovery. Run dashboard in a separate terminal if necessary. Resume sending only after explicit owner approval, mailbox verification, and compliance review. See upstream docs for provider configuration and export. Use `sellbird export` for private lead review; `sellbird run` starts the agent loop only after setup checks. Keep approval mode enabled.

## Product and qualification playbook
- Website: https://beastbrowser.com/
- Positioning: Unlimited profiles. Flat price. Built for 20+ authorized accounts.
- Pricing per existing STRATEGY.md: $30/month or $199/year; verify live pricing before outreach.
- Prioritize digital agencies, ecommerce service providers, software QA teams, and authorized research teams with evidence of multi-client or multi-environment workflows. No fake accounts, policy evasion or deceptive use.
- Initial market hypothesis: India, Vietnam, Indonesia, Brazil, Philippines; test English-language markets separately.
- Signals: public evidence of client portfolio, multiple storefronts, browser QA, or multi-brand operations. Do not infer account counts without evidence.
- Pilot target: 25 company-level prospects, not a guaranteed result. Record company, website, source URL, observed signal, fit reason, date, status. Deduplicate. Keep identifiable contact details in private local storage.
- Use published business contact channels, respect applicable laws and platform rules, honor opt-outs, never guess email addresses, no automatic mass sending. Drafts require human approval. No false promises of ban prevention or competitor pricing claims.
- CTA: offer a demo or free plan; link only to verified BeastBrowser pages.
- KPIs: qualified companies, approved messages, replies, demos, signups, activations, paid customers. Never count an unverified lead as a customer.

## Launch checklist
- [ ] Persistent machine and authenticated CLI
- [ ] Product training and generated config reviewed
- [ ] First 25 companies reviewed privately
- [ ] Mailbox and address verification configured locally
- [ ] Approval gate and suppression list tested
- [ ] Owner approves pilot outreach
- [ ] Track actual conversions

Status: documentation only; no runtime, credentials, verified leads or outreach established by this commit.
