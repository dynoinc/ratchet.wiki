Ratchet is an AI-driven Slack assistant built to reduce operational toil by automating runbooks, surfacing channel health insights, and surfacing or updating developer documentation—right where your team is already collaborating.

---

## Getting started

To get started, you simply need to add `@ratchet` bot to your public channel. 
To remove bot you can run Slack command `/remove @ratchet`.

> NOTE: It takes Ratchet some time to backfill historical messages in a new channel (like 10s of minutes mostly because of Slack rate limits), so it may not post useful runbooks immediately.

### 

## Key Features

### 1. Runbooks on Demand
Whenever an **alert** fires in a channel, Ratchet will:
- **Retrieve past incidents**: Fetch previous occurrences of that alert from the database.  
- **Compile debugging history**: Gather related debug messages and troubleshooting steps.  
- **Post a runbook**: Automatically post a curated runbook into the thread, so responders have context and proven remediation steps at their fingertips.

```text
*ALERT: high error rate on payment API*  
<@ratchet> runbook for alert
```

Ratchet responds with a thread reply containing:
- Symptoms observed  
- Past root causes  
- Step-by-step fix procedure

---

### 2. Weekly Channel Report
At the end of each on-call rotation, Ratchet can audit a channel’s history and suggest process improvements:
- **Actionable insights**: Identify recurring pain points and knowledge gaps.  
- **Trend analysis**: Highlight spikes in alert noise, handoff delays, or documentation misses.  
- **Exportable summary**: Post a concise report into the channel for your handoff notes.

```text
@ratchet show channel report
```

Ratchet responds with a message like:

> **Weekly Channel Report**  
> • 12 alerts fired, 8 auto-runbooks posted  
> • 2 high-impact incidents not covered by docs  
> • Suggested improvement: add steps for memory leak debugging in docs  

---

### 3. Documentation Lookup & Updates
Ratchet keeps your documentation at your fingertips:

- **Contextual Q&A**  
  Ask Ratchet to fetch relevant documentation excerpts in any thread:

  ```text
  @ratchet what does the docs say
  ```

  Ratchet will search indexed documentation and reply with the most relevant sections.
  When answering question, it takes channel name, messages in the thread and the exact ask to Ratchet bot into account.
  So, you can guide the bot by explicitly saying something like `@ratchet what does documentation for X say about this?`.

  By default, Ratchet will only respond by looking at documentation only when requested. If you want Ratchet to automatically
  respond to all non-bot messages, you can enable/disable `auto reply` feature by sending following commands:

  ```text
  @ratchet enable auto doc reply

  @ratchet disable auto doc reply
  ```

- **Draft PRs for Doc Updates**  
  After troubleshooting, capture new learnings and generate a draft pull request:

  ```text
  @ratchet update docs
  ```

  Ratchet will spin up a draft PR in your docs repo with suggested additions based on the thread conversation.
  By default it will try to figure out which document to update using semantic search. But you can also hint the bot
  that you want an explicit doc to be updated by mentioning the path to that document (or a suffix that can be used
  to uniquely identify the doc) in the request. Like `@ratchet update abc.md doc with this information`. 
