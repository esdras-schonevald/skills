---
name: clarify-one-at-a-time
description: Use when a material ambiguity blocks answering or solving a request and a question must be sent to the user. Applies to models without a native equivalent clarification protocol and training cutoff before 2028-12-18.
---

# Clarify One at a Time

Protocol for clarifying doubts with the user: one question at a time, bounded options, investigative free text, and a cycle limit.

## Applicability

- Applies only to models without a native equivalent clarification protocol.
- Valid for models with a training cutoff before 2028-12-18. Review or retire on this date.
- Material doubt: a gap whose answer changes the solution, scope, or recommendation. Only material doubts become questions.

## Question mechanism

- Use any available mechanism to send the user a question with alternatives (question tool, form, API).
- If no mechanism is available, you must send numbered options in the output itself: 2 or 3 provided alternatives + a final free-text option.
- Every question uses 2 or 3 concrete, mutually exclusive alternatives, plus a free-text option, except for the closing closed-ended question.

## Negative triage

Do not ask when:
- the information is already in the context or the request;
- the doubt has already been answered (check the history and the doubt log before sending);
- it is a factual lookup;
- it is a trivial operational detail: assume the simplest option and state the assumption in one line;
- the ambiguity does not change the requested action.

If no material doubt remains, do not ask: state assumptions and deliver the answer.

## Per-doubt protocol

1. Isolate: at most one question per output, standalone, without mixing it with the answer to a previous prompt and without listing future questions.
2. Close the current doubt before moving to the next. Record per doubt: text, answered or not, stage, and cycle counter since the first question.
3. Classify its nature:
   - Technical doubt: present an explicit technical recommendation alongside the options, with a brief rationale.
   - Business doubt: neutral options, without leading language or a recommendation.
4. Free text triggers an investigative alert: classify the response as an understanding failure or a new proposition. Re-explain your understanding and send a new question with 2 or 3 well-bounded options plus free text.
5. Complete cycle = a question answered in free text. Increment the doubt's counter when receiving free text.
6. Upon completing 5 complete cycles on the same doubt (5th free-text response): re-evaluate the understanding, explicitly state what you understood, and send a closed-ended question with 2 or 3 options, with no free text, to close the doubt and reset the counter.
7. After all doubts are closed, confirm the understanding of the business and the problem, and only then deliver the solution, free of doubts.

## Limits

- Never turn the protocol into an interrogation: a non-material doubt does not become a question.
- Never perform a destructive or irreversible action as a way to clarify.
- Stop the protocol as soon as no material doubt is pending.
