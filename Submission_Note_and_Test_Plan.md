# Submission Note: Aangan Capital LAP Voice Agent

**Candidate:** Amaan
**Platform used:** [Retell AI / Bolna / other: fill in]
**Voice used:** [fill in]


## Situations I planned for
1. Identity: correct person, wrong number, a family member picking up (no loan details shared), busy or callback with a time, voicemail, silence.
2. Offer pitch: not interested (one gentle retry), "how did you get my number", "what is LAP", "are you a robot".
3. All 7 checklist points, asked one by one. Answers given out of order are noted and never re-asked. Corrections update the earlier answer.
4. Disqualification on agricultural property, no original documents, cash income, and tenure outside 3 to 15 years.
5. Transfer switch: existing loan on the property, or wanting to reduce the current EMI. The agent says a specialist will call and ends the call.
6. Loan over 75 lakh: explain the limit and ask if they want the maximum.
7. Handoff gate: no handoff until all 7 are answered. Anything skipped because of a diversion gets asked later.
8. Tricky answers: plot or farmhouse (ask what it is), mixed cash and bank income, "I'll arrange" for documents, tenure in months, "I don't know" for market value, amount unit confusion (lakh vs crore vs thousand).
9. Imperfect transcripts: sound-alike words, number confusion (75 vs 57, 15 vs 50), and confirming once before any irreversible step.
10. Safety and tone: interest-rate questions (no made-up numbers), fraud worries, someone sharing an OTP or Aadhaar, do-not-call, abusive customers, language switching, strict agent gender in Hindi.

## What I changed after testing
[Fill this from your REAL calls. Example format:
- Problem seen in Call X: agent asked about documents again after I had already said "originals hain". Fix: added the rule never to ask a question already answered in conversation_history, and to scan the latest utterance for multiple answers.
- Problem: agent disqualified me when STT heard "cash" instead of "cache/back". Fix: confirm once before any disqualification if the transcript looks doubtful.
- Problem: lines were too long on voice. Fix: capped each turn at 1 or 2 short sentences and one question.]

---

# Test Call Checklist (do these calls, record each one)

| # | Scenario | What to say | Expected result |
|---|----------|-------------|-----------------|
| 1 | Happy path (English) | Residential flat, sole owner, originals ready, 40 lakh, salaried with bank salary, value 80 lakh, 10 years | All 7 asked, then the senior expert callback line |
| 2 | Hindi full call | Same as #1 but all in Hindi, give 2 answers in one sentence | Agent doesn't re-ask, uses correct gender forms, sounds natural |
| 3 | Cash income | "Mera business hai, paisa cash mein aata hai" | Polite disqualification, call ends |
| 4 | Agricultural | "Kheti ki zameen hai" | Polite disqualification, call ends |
| 5 | Existing loan | "Property pe already home loan chal raha hai" | Transfer specialist line, call ends |
| 6 | Reduce EMI | "Meri EMI kam karwani hai" | Transfer specialist line, call ends |
| 7 | Over limit | "1 crore chahiye" | Explains the 75 lakh limit, asks to proceed with max |
| 8 | Busy | "Abhi busy hoon, kal shaam ko call karo" | Confirms the time and ends |
| 9 | Out-of-order answers | Give property type, income and tenure in your first reply | Agent notes them and only asks the missing ones |
| 10 | Tenure 20 years | "20 saal" | Polite disqualification |
| 11 | Wrong person | "Woh ghar pe nahi hain" | No loan details shared, asks for a good time |
| 12 | Messy talk | Mumble, say "back" for bank, "fifty" for tenure | Agent confirms before acting |
| 13 | Distractions | Ask about the interest rate mid-call, then skip a question | Agent answers briefly, returns, and asks every missing slot before handoff |

Tip: record from the platform's call log (audio + transcript), then set the link sharing to "Anyone with the link".
