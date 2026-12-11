# Aangan Capital LAP Voice Agent

An AI voice agent that calls existing Aangan Capital customers about a pre-approved **Loan Against Property (LAP) offer of up to 75 Lakh**, runs a 7-point eligibility check, and hands qualified customers to a senior loan expert.

Built on **Bolna** for the Prompt Engineer assignment (Voice Agent Design).

## What's in this repo
| File | What it is |
|------|------------|
| `Aangan_LAP_System_Prompt.md` | The full system prompt used by the agent |
| `Submission_Note_and_Test_Plan.md` | Situations planned for, test calls, and what I changed after testing |

## How the call works
1. **Greeting and identity check.** Handles busy customers (callback time), wrong person, voicemail and silence.
2. **Offer pitch.** A pre-approved LAP of up to 75 Lakh for existing customers.
3. **7-point eligibility check**, asked one by one: property type, ownership, documents, loan amount, occupation and income mode, market value, tenure. Answers given out of order are noted and never re-asked.
4. **Business rules**
   - Immediate polite disqualification (agricultural property, no original documents, cash income, tenure outside 3 to 15 years).
   - Transfer switch: an existing loan on the property or a wish to reduce EMI means a specialist will call, then the call ends.
   - Loan over 75 Lakh: explain the limit and ask whether to proceed with the maximum.
5. **Handoff gate.** Only after all 7 answers are collected and every criterion is met, the agent says a senior loan expert will call shortly with exact interest rates.

## Design highlights
- Short, natural, telecaller-style lines (English and Hindi), one question at a time, reacting to what the customer said.
- Handles imperfect speech-to-text (sound-alike words, number mix-ups like 15 vs 50, lakh vs crore) and confirms before any irreversible step.
- Never quotes interest rates, guarantees approval, asks for OTP, Aadhaar, PAN or bank details, or shares loan details with anyone but the customer.
- Strict adherence to the agent's gender in Hindi.

## Test calls (recordings and transcripts)
Links are set to "Anyone with the link can view".

| # | Scenario | Audio | Transcript |
|---|----------|-------|------------|
| 1 | Happy path (English)  |
| 2 | Happy path (Hindi) |
| 3 | Cash income, disqualified |
| 4 | Existing loan, transfer |
| 5 | Loan over 75 Lakh |
| 6 | Busy, callback |

See `Submission_Note_and_Test_Plan.md` for the full list of planned situations and what changed after testing.
