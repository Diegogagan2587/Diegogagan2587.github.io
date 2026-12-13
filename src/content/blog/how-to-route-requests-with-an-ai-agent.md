---
title: "How to route requests with an AI agent"
description: "A practical design for routing unclear requests, handing them off safely, and verifying they reached the right place."
pubDate: 2026-12-13
tags: ["AI", "Ruby on Rails", "Software Design", "Testing"]
---

“I can’t get into my account, and you charged me twice.”

Where should an AI agent send that? Picking Billing loses the access problem. Picking Account Support loses the duplicate charge. Sending the whole message to both queues might reach more people, but it leaves two teams guessing who owns the next step.

I’d start by asking which problem is blocking the user right now and keep the second issue in the handoff. A fictional help desk makes this easy to picture, but the same decision shows up when routing work to a human, another agent, or a tool.

## Send the request to Rails before asking the model to pick

I'd give Rails the user's request in their own words, with the relevant details intact. If the model turns it into a single label before searching, it can throw away the clue that distinguishes two similar destinations.

1. **Rails builds a shortlist.** Keep the directory of permitted destinations, names, and descriptions in the app. Normalize the request, split it into tokens, score matches with ordinary code, and return a small, ranked list of candidate IDs and descriptions. Fuzzy matching can help with typos. A stable tie-breaker makes the ranking repeatable for the same input and directory. A match score measures a match under your scoring rules; it doesn't tell you what the user meant.
2. **The model chooses from the shortlist or asks.** It reads the descriptions alongside the conversation. In the fictional help desk, the list might include Account Recovery, Billing Disputes, and Billing Account Changes. “Charged me twice” helps the model distinguish the last two; “I can’t get into my account” is a second issue, not another way of saying “billing dispute.” The model could ask, “Do you want to regain access first, or should we look into the duplicate charge?”
3. **Rails validates the choice and reports the result.** Check that the ID was offered, is still allowed, and can accept the handoff. If Rails confirms a ticket was queued, the model can say so. If delivery is unknown, say it isn't confirmed. The model should never invent a destination or claim a handoff succeeded based on its own recommendation.

For a request like “I was charged twice after I updated my card,” a fictional shortlist could look like this:

```json
[
  {"id": "billing_settings", "description": "Update a saved payment method"},
  {"id": "billing_disputes", "description": "Investigate duplicate or incorrect charges"}
]
```

The first option might rank higher because the request mentions an update and a card. The model still has a reason to pick `billing_disputes`: updating the card is context; the duplicate charge is what needs attention.

## Why not give the model the whole directory?

With hundreds of routes, a long catalog gives the model more names to compare and more opportunities to confuse similar entries. Putting the catalog in a knowledge base doesn't mean every entry is retrieved for every request. The problem is that retrieved text can omit a relevant entry, include stale information, or leave the model to infer an ID it should never invent.

A shortlist gives the model fewer, current choices while the app stays the source of truth. The tradeoff is that **the model can't pick the right route if Rails left it out**. If the list is empty or none of the descriptions fit, ask a focused question and search again, or fall back to manual triage. Don't force a choice.

## Test the decision separately from the handoff

For a set of example requests with a known destination, I'd test whether Rails includes the right route in its shortlist, then whether the model picks it or asks a useful question. Test the handoff separately. Otherwise, one failure rate lumps together a missed search result, a bad model choice, and a delivery problem.

| Situation | What I would check |
| --- | --- |
| “The same charge shows up twice” | Rails includes Billing Disputes. The model picks it, and Rails confirms the ticket was queued. No refund is issued. |
| The user reports a duplicate charge and a login problem | The agent asks what to tackle first. The handoff still includes the second issue. |
| The model proposes an ID that was not offered or is no longer allowed | Rails rejects the choice and offers an allowed next step. Nothing is sent to that destination. |
| The destination times out after the agent submits the request | The result is unknown. Check for a ticket with that request ID. Retry only if the destination can use the same ID to prevent a duplicate. |

A valid category only tells me the model picked from the list. It doesn’t tell me the category was right. Likewise, a successful tool response doesn’t necessarily tell me that anybody owns the request. If the promise is “your request is in the Billing queue,” I’d verify the ticket and its queue in the destination system. If the promise is “a person is working on it,” I’d need evidence that someone actually picked it up.

For the first version, I’d choose one route and write down what the user should see when it succeeds, when the agent is unsure, and when the handoff fails. Then I’d run all three through the real flow before adding more destinations.
