# Final Project Proposal: Coalesce

**Michael Parina** · CIS 091 Agentic Automation · November 24, 2026

## 1. System name and description

**Coalesce** is a memo router: I send it a quick thought in plain words, and it decides where that thought belongs, does the follow-up work, and asks me a question only when it can't be sure.

## 2. Problem statement

Fleeting thoughts get lost because saving them properly takes too many steps. "Buy eggs", "remind me about the gym at 7" and "the rest timer sound cuts out in my game" each belong in a different place, so I either open three apps or forget. Coalesce takes one line of text and files it for me.

It helps anyone who juggles small projects and errands, and it starts with me. I already have a desktop prototype of this idea. The final project rebuilds its routing as an n8n system so it runs from a webhook without my PC being open.

## 3. Architecture

```mermaid
flowchart TD
    A[Webhook: memo text<br/>header auth] --> B[Validate and clean memo]
    B --> C[AI Router<br/>destination, confidence, question]
    C --> D{Confident?}
    D -- No --> Q[Sub-workflow: Ask Me<br/>Discord question, wait for reply]
    Q --> C
    D -- Yes --> S{Switch on destination}
    S --> L[Sub-workflow: Lists and Notes]
    S --> T[Sub-workflow: Alarms and Events<br/>AI reads the time]
    S --> G[Sub-workflow: Project Update]
    S --> I[Sub-workflow: Idea Brief<br/>AI writes brief and open questions]
    L --> DT1[(Data Tables:<br/>Shopping List, Notes)]
    T --> DT2[(Data Table: Alarms)]
    T --> DC[Discord API: reminder message]
    G --> GH[GitHub API: create issue]
    I --> DT3[(Data Table: Briefs)]
    T -. time unclear .-> Q
    L & T & G & I --> LOG[(Data Table: Memo Log)]
    LOG --> R[Respond to webhook]
    ERR[Error workflow] --> EL[(Data Table: Error Log)]
    ERR --> DC
```

- **Main workflow:** receives the memo, validates it, routes it, logs it and responds.
- **Sub-workflows** (called with Execute Workflow): Lists and Notes, Alarms and Events, Project Update, Idea Brief, and Ask Me.
- **Human-in-the-loop:** when the router's confidence is low, or an alarm's time is unclear ("at 8" with no AM or PM), Coalesce sends me a question on Discord and waits for my answer before acting. Nothing is filed on a guess.
- **Logging:** every memo is written to a Memo Log table with its destination, confidence, status and result.
- **Error handling:** retries on the API calls, error outputs that still log the memo, and a separate error workflow that records failures and alerts me on Discord.

## 4. API list

| Service | What it does here | Why |
|---|---|---|
| **GitHub API** | Files an issue in a project's repository when a memo is a project update | Issues are where project to-dos already live. The demo uses a small test game repository |
| **Discord API** | Sends reminders, asks me questions and collects my answers, and delivers error alerts | It reaches my phone, and it gives the human-in-the-loop step a real channel |
| **OpenRouter (LLM)** | Runs the three AI steps below | One credential, and the model can be swapped without rebuilding |

Shopping lists, notes, alarms, briefs and logs are stored in n8n Data Tables. All credentials are kept in n8n's Credential Manager, and the webhook requires a secret header.

## 5. AI usage

| Step | What the AI does | Why AI and not rules |
|---|---|---|
| **Route** | Reads the memo and returns the destination, a confidence score and, if needed, a question, as structured JSON | Memos are free text. "Buy eggs" is a shopping item, but "an idea for an app that buys eggs" is a project idea. Keyword rules can't tell those apart |
| **Read the time** | Turns "tomorrow at 7 AM" into an exact date and time, and flags wording it can't resolve | People phrase times in endless ways, and the right move for an unclear time is to ask, not guess |
| **Develop a brief** | Expands a project idea into a short brief with open questions and next steps | This is writing and reasoning, not lookup |

Each step uses a Structured Output Parser, and a Code node validates the result before anything acts on it, the same pattern I used in my midterm.

## 6. Risk assessment

| Risk | How I'll handle it |
|---|---|
| The router sends a memo to the wrong place | Low confidence goes to the Ask Me step. The original text is always saved in the Memo Log, so nothing is lost |
| The model returns bad JSON | Structured Output Parser plus a validation Code node. Invalid output is treated as "undecided" |
| GitHub or Discord is down | Retry On Fail, then an error output that logs the memo as pending. The error workflow records it |
| I never answer a question | The wait step times out and the memo is logged as "needs answer", so it can be picked up later |
| A stranger finds the webhook | Header authentication, and the webhook path stays out of the public repository |
| Private information in memos | The class server is shared, so I'll only use test memos there |
| Scope grows too large | Four destinations are the core. Calendar integration and more destinations are stretch goals |
