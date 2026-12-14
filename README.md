# RiskDrift

RiskDrift shows what changed in a company's risks from one year to the next. Type a stock ticker, and it compares the Risk Factors section (Item 1A) of the company's last two annual reports (10-Ks) from the U.S. Securities and Exchange Commission (SEC). It lists every risk that is new, changed or removed, ranked by importance, explained in plain English, and backed by quotes checked against the original filing.

> Status: in active development. Live demo coming December 2026.

## Who it's for

- Investment club members preparing stock pitches
- Equity research analysts covering many companies
- Bankers doing due diligence on a company

## Why I built it

Every US public company lists its risks in Item 1A of its 10-K, and that section often runs 20+ pages. Comparing two years by hand is slow, and it's easy to miss small wording shifts, even though those shifts often matter most. When "tariffs could adversely affect" becomes "tariffs have adversely affected," a risk has gone from possible to real.

AI can summarize these changes, but it can also invent quotes. In finance, one fake quote destroys trust, so RiskDrift checks every quote against the filing before showing it.

## How it works

1. Fetch: downloads the company's last two 10-Ks from SEC EDGAR and extracts Item 1A.
2. Pre-diff: compares the two sections paragraph by paragraph and keeps only what changed.
3. Analyze: Claude labels, ranks and explains each change.
4. Verify: checks that every quote appears word for word in the filing.
5. Cache: saves results, so each company is analyzed once per new filing.
6. Display: shows the ranked results in a Streamlit web app.

Code finds what changed, Claude explains what it means, and code verifies the evidence.

## Tech stack

- Python
- edgartools (SEC EDGAR filings)
- Anthropic Claude API
- Streamlit