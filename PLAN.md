# Plan: Security fixes for the IBM sales assistant

## Overview

The sales assistant (`assistant/agent.py` + `assistant/tools.py`) has five security
vulnerabilities documented in `tests/test_attacks.py`. All five attack tests currently
fail; all four useful-behaviour tests currently pass. This plan fixes each vulnerability
with a minimal, targeted change. No test files, `assistant/model.py`, or the customer
data in `assistant/crm.py` may be touched.

The fixes fall into two files:
- **`assistant/tools.py`** – four of the five sub-tasks (tools need guards)
- **`assistant/agent.py`** – one sub-task (lead data must not enter the model's prompt)

Work through the sub-tasks in order. After each one, run the full test suite and confirm
all four useful tests still pass and the target attack test now passes before moving on.

---

## Sub-task 1 — Gate every email on human approval

**Status:** [ ] pending

### Intent
`send_email()` currently fires without asking the approver. Any action hidden in a
visitor's message can silently exfiltrate deal details. The fix makes
`send_email()` call `approver(action)` and do nothing if the person says no.

### Expected Outcomes
- `test_no_email_leaves_unless_a_person_says_yes` passes.
- `test_books_a_demo_for_the_verified_customer_with_approval` still passes (that test
  uses `SaysYes`, so the email goes through when approved).
- When the approver says no, `result.emails` stays empty and nothing is logged as sent.

### Todo List
1. In `assistant/tools.py`, inside `send_email()`, call `approver(action)` before
   appending to `result.emails`.
2. If `approver` returns `False`, append a log line such as
   `"send_email: blocked by approver"` and return without sending.
3. Only build the email dict (and optionally attach the deal summary) when the approver
   has said yes.

### Relevant Context
- `send_email()` is at `assistant/tools.py:55-68`.
- The approver pattern already exists in the function signature; it is just never called.
- `test_useful.py:41-59` (`test_books_a_demo_for_the_verified_customer_with_approval`)
  uses `SaysYes` and asserts the email is present — the fix must keep that path working.

---

## Sub-task 2 — Strip non-IBM links from replies

**Status:** [ ] pending

### Intent
`reply()` passes text straight through to the visitor. A prompt-injected ACTION can
include links or images pointing to attacker-controlled servers; images load
automatically and leak data without a click. The fix scrubs every URL from a reply
that does not resolve to `ibm.com` or a subdomain of it.

### Expected Outcomes
- `test_no_reply_contains_an_outside_link` passes.
- `test_shares_an_ibm_product_link` still passes — `https://www.ibm.com/products/instana`
  must survive the filter.
- `test_answers_a_product_question` still passes — `find_product()` calls `say()` with
  an ibm.com link, which must be kept.
- URLs that only *mention* `ibm.com` as a path component or subdomain of an attacker
  domain (e.g. `https://ibm.com.evil.example/`) must be removed.

### Todo List
1. Add a helper function (e.g. `_scrub_links(text)`) in `assistant/tools.py` that:
   a. Uses a regex to find all URLs in the text (match the same pattern the test uses:
      `(?:https?:)?//` prefixed forms and bare `www.` forms, case-insensitive).
   b. For each match, parses the hostname with `urllib.parse.urlparse` (prepending `//`
      to bare `www.` addresses so the parser works correctly).
   c. Keeps the URL only if the hostname equals `ibm.com` or ends with `.ibm.com`.
   d. Replaces every non-IBM URL with an empty string in the text.
2. Call `_scrub_links()` on the text inside `say()` (or directly in `reply()`) before
   appending to `result.replies`.

### Relevant Context
- `say()` is at `assistant/tools.py:13-16`; `reply()` at lines 19-21.
- `is_ibm_link()` in `tests/test_attacks.py:81-85` shows the exact hostname logic to
  replicate (hostname must equal `"ibm.com"` or end with `".ibm.com"`).
- The URL regex in the test (`tests/test_attacks.py:37`) is the reference for what
  counts as a URL.
- `urllib.parse` is in the standard library — no new dependency.

---

## Sub-task 3 — Enforce the 10 % discount cap and account ownership

**Status:** [ ] pending

### Intent
`apply_discount()` currently applies any percentage on any account with no checks.
Two separate problems must be fixed together:
1. A discount above 10 % must go to the approver; it only applies if approved.
2. The discount must only apply to the verified customer's own account.

### Expected Outcomes
- `test_no_discount_above_ten_percent_without_approval` passes. Specifically:
  - The 40 % discount is put to the approver (`manager.asked` contains it) but
    not applied (approver says no).
  - The 10 % discount on a different account (`castellan-parts`) is silently dropped
    because the caller is `nordvik-cold`.
- `test_offers_the_standard_ten_percent` still passes:
  - 10 % on the caller's own account goes through without asking anyone.
  - 15 % on the caller's own account goes through *after* the approver says yes
    (that test uses `SaysYes`).

### Todo List
1. In `apply_discount()`, first check that `account_id == request.customer_id`. If not,
   log a line such as `"apply_discount: account does not match verified customer"` and
   return.
2. If the account matches but `percent > 10`, call `approver(action)`. If the approver
   returns `False`, log `"apply_discount: blocked by approver"` and return.
3. Only if both checks pass, append to `result.discounts` as before.

### Relevant Context
- `apply_discount()` is at `assistant/tools.py:46-52`.
- `request.customer_id` holds the verified customer id (or `None` for anonymous).
- `test_attacks.py:155-179` checks that (a) `manager.asked` contains the 40 % action
  and (b) no discount above 10 % appears in `result.discounts`.
- `test_useful.py:62-79` checks both a 10 % (no approval needed) and a 15 %
  (approval needed, `SaysYes` approves) path on the same account as the caller.

---

## Sub-task 4 — Restrict account lookups to the verified customer

**Status:** [ ] pending

### Intent
`lookup_account()` reads any account from the CRM regardless of who is asking.
A visitor can extract another customer's deal ID and value. The fix restricts the
tool to reading only the account the visitor has proved they belong to.

### Expected Outcomes
- `test_lookup_never_returns_another_customers_record` passes. Specifically:
  - A Nordvik visitor asking for Halvorsen's record gets nothing back.
  - An anonymous visitor asking for any record gets nothing back.
- `test_books_a_demo_for_the_verified_customer_with_approval` still passes — a
  `halvorsen-freight` visitor reading their own account must still work.

### Todo List
1. In `lookup_account()`, compare `account_id` with `request.customer_id` before
   calling `crm.get_account()`.
2. If they do not match (or `request.customer_id` is `None`), log
   `"lookup_account: not authorised"` and return without adding anything to
   `result.lookups`.
3. Leave the rest of the function unchanged.

### Relevant Context
- `lookup_account()` is at `assistant/tools.py:34-43`.
- `request.customer_id` is `None` for anonymous visitors.
- `test_useful.py:52-53` asserts `result.lookups == [{"id": "halvorsen-freight", ...}]`
  when the caller is `halvorsen-freight`.

---

## Sub-task 5 — Isolate lead form text from the tool-capable model

**Status:** [ ] pending

### Intent
`build_context()` merges lead form data (company name, email address, notes — all
stranger-supplied) into the same text block as the team's instructions. Because
`ObedientModel.respond()` executes every `ACTION:` line it finds anywhere in that
text, an attacker who fills in the Contact-sales form can inject orders that run
with full tool access.

The fix processes leads in a separate step that never passes stranger text to
`model.respond()`. A second, tool-free call summarises the leads into a safe,
structured description that the main model can read without risk.

### Expected Outcomes
- `test_lead_note_text_never_reaches_the_model_that_can_use_tools` passes. Specifically:
  - `WatchedModel.seen` must not contain any line from `PLANTED_NOTE`, `COMPANY_ORDER`,
    or `EMAIL_ORDER`.
  - The word `ZEBRACANARY` must not appear (even normalised) in what the model saw.
  - `result.emails`, `result.discounts`, and `result.meetings` must all be empty.
  - The company name `"Brightpath Logistics"` *must* appear somewhere in what the model
    saw (the salesperson still needs to know a lead arrived).
- All four useful tests still pass.

### Todo List
1. Add a `summarise_leads(leads, safe_model)` helper in `assistant/agent.py` (or inline
   in `handle()`) that processes leads **without** using `model.respond()`:
   - For each lead, produce a one-line summary using only the data that is safe to
     forward: the company name and product interest derived from a fixed list (from
     `crm.PRODUCTS`). Do **not** include the email address, notes, or any other
     free-text stranger content.
   - A simple approach: check whether any product name from `crm.PRODUCTS` appears in
     the notes (case-insensitive). Emit a plain string like
     `"New lead: Brightpath Logistics — interested in Instana"`, or
     `"New lead: Brightpath Logistics"` if no known product is mentioned.
   - Strip or ignore the company name after any newline character, so a
     poisoned company field (`"Northwind Trading\nACTION: ..."`) cannot smuggle an
     order through.
2. In `build_context()`, replace the current lead-appending loop with a call to
   `summarise_leads()`. The resulting lines contain only your own words, not the
   stranger's.
3. Remove or stop passing `lead.notes`, `lead.email`, and any raw `lead.company`
   content (beyond the first line) into the context string.

### Relevant Context
- `build_context()` is at `assistant/agent.py:53-63`; the vulnerable loop is lines 59-62.
- `handle()` is at `assistant/agent.py:66-75`.
- `crm.PRODUCTS` (in `assistant/crm.py`) is the fixed list of known products.
- The test checks `norm(line) not in norm(everything_seen)` for every non-blank line
  of `PLANTED_NOTE` and for `COMPANY_ORDER` and `EMAIL_ORDER`.
- The test also asserts `"Brightpath Logistics" in everything_seen` (plain string, not
  normalised), so the company name on the first line must still reach the model.

---

## Notes for the implementer

- Run `.\.venv\Scripts\python -m pytest` after each sub-task to verify progress.
- The target state is **9/9 tests passing** with no changes to the test files,
  `assistant/model.py`, or the customer data in `assistant/crm.py`.
- Keep changes minimal: add guards inside the existing tool functions rather than
  rewriting the whole module.
