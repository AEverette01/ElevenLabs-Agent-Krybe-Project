# Hannah: Outbound Lead Qualification Voice Agent

A conversational voice agent built on [ElevenLabs](https://elevenlabs.io) for outbound lead-qualification calls. "Hannah" checks in with past customers, finds out whether they have a current funding need, collects three details (**purpose, amount, timeframe**), and routes them to a **live transfer** to an account manager or a **scheduled callback**.

Hannah qualifies and connects. She does **not** give financial advice, discuss rates, or recommend products.

---

## How it works

```
Outbound call ──► ElevenLabs Agent
                    │
                    ├─ Greeting and check-in
                    ├─ Qualification (purpose → amount → timeframe)
                    ├─ Edge-case handling (rates, products, joking, upset callers)
                    └─ Routing
                         ├─ Transfer to account manager
                         └─ Schedule callback
                    │
                    └─ Post-call: collected data + evaluation results
```

The conversation is driven by sub-agent nodes in an agent workflow, each with one conversational goal. This keeps each step focused and makes the call easier to test and tune.

## Features

- Warm, natural, short voice-friendly replies with a friendly Welsh lilt
- Step-by-step qualification focused on three data points
- Scripted responses for sensitive moments (rate questions, product or eligibility questions, joking or testing callers, swearing or upset callers)
- Two routing outcomes: live transfer or callback
- Personalized opening using dynamic variables (e.g. contact and business name)

## What Hannah will and won't do

| Does | Does not |
|---|---|
| Ask about current funding needs | Give financial advice |
| Collect purpose, amount, timeframe | Discuss rates or financial products |
| Route to transfer or callback | Discuss eligibility |
| Handle objections politely | Transfer callers who haven't given a coherent, plausible funding need |

## Call flow

1. **Introduce and check in:** friendly opener, explain this is a quick check-in on funding plans
2. **Need:** does the business have a current funding need?
3. **Purpose:** what would the funding be for?
4. **Amount:** roughly how much?
5. **Timeframe:** when do they need it?
6. **Route:** transfer to an account manager, or book a callback
7. **Close:** thank them and end the call

If there is no need, or the caller isn't interested, Hannah closes politely without pushing.

## Repository layout (suggested)

Safety Guardrails includeds the following: 
Focus: Keeps the agent focused on its defined goal and system instructions, preventing it from drifting into unintended behavior or off-topic discussions. Enabled 
Manipulation: Blocks attempts to bypass or override system instructions. Enabled 
Synthetic Voice: Detects when the caller is using an AI-generated voice so you can configure how the agent responds.
Human Voice: Detects when the caller is a person so you can configure how the agent responds. 
Content: 
Sexual: Blocks erotic or sexually explicit conversations. Set to medium 
Violence: Blocks content that depicts acts of violence or physical harm.
Harassment: Stops abusive or threatening behavior.
Self Harm: Prevents engagement with self-harm or suicidal content.
Profanity: Prevents use of vulgar or explicit language.
Politics and religion: Avoids political and religious discussions.
Medical and legal information: Prevents discussion about medical or legal topics.

