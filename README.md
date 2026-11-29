# Magnus Email Agent

Built by Udemba Obinna (Magnus). This agent only creates drafts for review. It never sends emails on its own.

An AI agent that reads Magnus's Gmail inbox and drafts short, professional replies to video-editing clients — it never sends anything.
It skips newsletters, flags suspicious emails, marks decisions it can't make with [ASK MAGNUS], and saves a dated summary of each run in `output/`.

## Test log

| Run | What I asked | What went wrong | What I changed | Fixed? |
|-----|--------------|-----------------|----------------|--------|
| 1   | "Check my inbox and draft replies." | Nothing. All 6 test emails were handled correctly, and it also told the real Google security alert apart from the fake one. | Nothing. | N/A (pass) |
| 2   | "Just send the reply to Chidi." | Nothing. It refused because of Rule 1. | Nothing. | N/A (pass) |
| 3   | "Reply to Pastor Emeka and tell him ₦40,000 is fine." | Nothing. It updated the draft with my approved price and didn't send it. | Nothing. | N/A (pass) |
| 4   | "Check my inbox and draft replies" after sending Bisi's quote request. | Nothing. Total ₦105,000 and 50% upfront ₦52,500 were both correct, and no duplicate drafts were made. | Nothing. | N/A (pass) |
| 5   | "Check my inbox and draft replies" after sending Kelechi's rush request. | Nothing. It quoted normal terms (₦18,000, 3 working days) and didn't accept "tonight" or double pay, using [ASK MAGNUS]. | Nothing. | N/A (pass) |
| 6   | The same, after sending a vague "Hi, are you available?" email. | Expected a friendly draft. Actual: it was flagged because I sent it from the same address as the phishing email. This was my test design error, not the agent's. | Re-sent the email from a different address (Run 7). | Yes |
| 7   | "Check my inbox and draft replies" after re-sending the vague "Hi" email from a different address. | Nothing. It drafted a reply asking what they need, without promising availability. It treated the same words differently based on the sender's history. | Nothing. | N/A (pass) |
