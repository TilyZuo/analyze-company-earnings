# Analyze company earnings

A Codex skill that turns quarterly filings into a visual income statement and three Benjamin Graham–style insights per company. Follow each dollar from revenue to net profit, then check how much of that profit could last.

## Example · Google (Alphabet)

![Animated chart showing Alphabet’s Q3 2026 revenue of $127.58 billion flowing through costs to $40.58 billion in operating profit and $26.47 billion in net profit](assets/google-earnings.gif)

**Why did operating profit rise 30% while net profit fell 24%?** Alphabet reported a $10.73 billion gain on equity securities a year earlier and an $8.66 billion loss this quarter. That swing helps explain why the two profit figures moved in opposite directions. [Alphabet Q3 2026 filing, Note on other income and expense](https://www.sec.gov/Archives/edgar/data/1652044/000165204426000084/goog-20260930.htm)

## Install in Codex

For access across projects, run these commands in a terminal with [GitHub CLI](https://cli.github.com/) installed and signed in to an account with access to this private repository.

```sh
mkdir -p "$HOME/.agents/skills"
gh repo clone TilyZuo/analyze-company-earnings "$HOME/.agents/skills/analyze-company-earnings"
```

In Codex, type `$` and select `analyze-company-earnings`. If it doesn't appear, restart Codex. [Codex skills documentation](https://developers.openai.com/codex/skills/)

## Try it

```text
$analyze-company-earnings Analyze Alphabet’s latest quarter. Animate the income statement as a looping GIF.
```

```text
$analyze-company-earnings Compare ServiceNow and Salesforce. How much of each company’s operating cash flow goes toward capital spending?
```

```text
$analyze-company-earnings 用中文解释 ServiceNow 的商誉为什么增加。列出每笔收购的金额，并保留英文财务术语。
```

## What you get

A full review defaults to the latest reported quarter. It includes a branded PNG chart, citations to the filings, and three findings. Each finding identifies a measurable change to watch next quarter.

| Investor question | What the skill checks |
| --- | --- |
| **Earnings quality** · How much profit could recur? | Reconciles operating profit, net income and free cash flow. Traces unusual gains and expenses to the notes. |
| **Downside protection** · What if growth stalls? | Examines liquidity, debt maturities, goodwill and tangible common equity. |
| **Margin of safety** · What growth does the price imply? | Compares a dated share price with three years of earnings and tests a conservative valuation scenario. |

Ask for animation to get a looping GIF. For companies reporting losses, the skill can use a waterfall chart to show negative values. A focused follow-up goes straight to the relevant filing note.

The [skill instructions](SKILL.md) guide Codex through the analysis. For current figures, give Codex web access or attach the filings and dated market data. Chart generation requires an environment that can run plotting code.
