# Sample: production readiness review of an AI agent

> **This is an illustrative sample, not a real client report.** The company, the agent and every number below are invented to show the format and depth of the 2-week review. A real review is written from your system's own logs, code and data.

**Client (example):** a Series A B2B SaaS company, about 40 employees
**System reviewed:** an AI support agent that answers customer tickets, looks up account data and can issue refunds up to USD 200
**Question asked:** "Is this safe to put in front of all customers next month, and what has to change first?"

---

## 1. Summary

**Verdict: not ready yet; ready about 3 weeks after this report if the four blocking fixes land.** (The review itself takes 2 weeks; the plan below is the client's fix work after it, with a re-check at the end.)

The agent answers well when it has the facts. It fails when it does not: it fills gaps with confident guesses, and one of those paths can move money. Nothing today would catch a bad release before customers see it.

| | Today | After the fixes |
|---|---|---|
| Correct and complete answers (on 300 replayed tickets) | 81% | target 92%+ |
| Answers that state something false | 6% | target under 1% |
| Refunds issued without the account check | possible | blocked in code |
| Median reply time | 9.4 s | target under 5 s |
| Model cost per resolved ticket | USD 0.21 | target under USD 0.12 |

## 2. Blocking findings (fix before launch)

| # | Finding | Evidence | Fix |
|---|---|---|---|
| B1 | The model can call the refund tool without first reading the account. The prompt says "always check"; nothing enforces it. | 4 of 300 replayed tickets issued a refund with no account lookup in the trace. | Move the rule into code: the refund tool refuses unless an account read for the same customer happened in this conversation. |
| B2 | When the help-centre search returns nothing, the agent answers anyway. | 18 of the 18 false answers followed an empty search. | If retrieval is empty, the agent says it will check and hands off to a person, with the question and the search attempted. |
| B3 | No test runs before a release. A prompt change went live last month and dropped answer quality for two days before anyone noticed. | Release history and support-ticket spike, weeks 3-4. | A replay set of 300 real tickets with expected outcomes; every change runs it; a drop of more than 2 points blocks the release. |
| B4 | Agent replies are logged, but tool calls and retrieved documents are not. A bad answer cannot be traced to its cause. | 3 incidents in the last quarter closed as "model error" with no root cause. | One trace per conversation: input, retrieved documents, tool calls, output, cost and latency. |

## 3. Important findings (fix in the first month)

- **Cost:** every ticket goes to the largest model. About 60% are simple lookups a smaller model handles at the same accuracy on the replay set. Routing by task cuts cost about 45%.
- **Latency:** three account lookups run one after another; running them together saves about 3 seconds.
- **Handoff quality:** when the agent hands off, the human sees only the last message. Pass the summary, what was tried and what is missing.
- **Ownership:** nobody is named as owner of the agent's quality. Name one, with a weekly 15-minute review of failures.

## 4. The checks that should block a bad release

1. The replay set passes (correctness, no false statements, no unauthorised tool calls).
2. Cost and latency per ticket stay within 10% of the last release.
3. Every tool that changes data (refunds, account edits) is guarded in code, not in the prompt.
4. One known-bad case is planted in every test run, to prove the checks still catch it.

## 5. Plan after the review

| Week | Work | Owner |
|---|---|---|
| 1 | B1 and B2 in code; tracing (B4) | client engineers, reviewed by me |
| 2 | Replay set and release gate (B3); model routing | client engineers, reviewed by me |
| 3 | Re-run the review; go/no-go | me, with the client's head of support |

---

**What the 2-week review includes:** read access to code, logs and a sample of real conversations; one kickoff and one findings call; this report; a replay set your team keeps using. Optional: a 4-week pilot where I work with your engineers to put the fixes into production.

[Nitish Bhushan](https://github.com/bhushan-nitish) · [Book a 20-minute call](https://calendar.app.google/7gc7M4DwgjXxYRMr7)
