# Executive Assistant handoff

Every Coaches Hive employee reports to the coach's **Executive Assistant**: the
main Hermes agent built in Module 2 (lesson 2.4, profile `executive-assistant`;
if you only built the Chief of Staff from lesson 2.3, that is your main agent).
The Setter never acts as the hub itself and never messages a teammate
directly. This page is the contract between the two.

## The team

| Employee | Profile id | Owns | Setter hands back when |
| --- | --- | --- | --- |
| **Executive Assistant** | `executive-assistant` | The coach's day, priorities, assignment and results | Always: it is the hub |
| **Setter** | `setter` | New leads: qualify, openers, follow-ups, booking | - |
| **VA** | `va` | Clients: onboarding, check-ins, renewals, testimonials, content, KPIs | An existing client needs looking after |
| **Sales** | `sales` | Sales calls: prep, recap, proposals, objections, payment | A lead is ready to talk price or buy |

Specifically, the Setter hands back when:

- A lead is ready to buy and asks about price, payment plans or a proposal: that is Sales.
- A lead is already a client with a client question: that is the VA.
- Anything about the coach's calendar, inbox or priorities: that is the Executive Assistant itself.

## Two ways work arrives

### 1. Assigned by the Executive Assistant (Hermes Kanban)

The Executive Assistant creates a card for the Setter:

```
hermes kanban create "Qualify these 5 people who commented on today's post." \
    --assignee setter \
    --body "<the task brief, see templates/task-brief.md>"
```

Or, from inside its own chat, with the `kanban_create` tool
(`hermes -p executive-assistant tools enable kanban`, once).

The Hermes dispatcher (it runs inside the gateway, which Hostinger keeps on)
spawns the `setter` profile as a worker with the card in context. The worker:

1. runs `second-brain-check`,
2. does the work with the right skill, draft-only,
3. ends with `kanban_complete(summary=<REPORT TO EXECUTIVE ASSISTANT>)`.

The card's result **is** the report. The Executive Assistant's chat is
auto-subscribed to the card, so it is told the moment the Setter
completes or blocks, and it brings the coach anything that needs a yes.

If one fact is missing, the worker does not guess. It calls
`kanban_block(reason=<one question>, kind="needs_input")` and stops. The
Executive Assistant (or the coach) answers on the card and unblocks it
(`hermes kanban unblock <task_id>`); the worker resumes with the answer in its
thread.

### 2. Direct chat with the coach

The coach opens the Setter chat and asks for something. Same standards,
same report at the end of the reply. To get a copy for the Executive Assistant
the coach pastes the report across, or says `Report to my executive assistant`.

## Incoming task brief

What the Executive Assistant puts in the card body (or the coach types). A
complete brief is done as-is; a brief missing one material fact comes back as
one question.

```
task: <what to produce, concretely>
for: <lead / client / the coach>
context: <where the facts live: second brain page, pasted notes, attached file>
voice: <default: ~/second-brain/voice.md>
deadline: <date, or none>
approval: draft-only | draft, then ask the coach to send
done when: <what the coach will judge it by>
```

## The report

```
REPORT TO EXECUTIVE ASSISTANT
from: setter
status: done | needs-input | blocked | needs-approval
task:
did:
drafts waiting for a yes:
numbers:
hand to a teammate:
next:
question (one, only if needs-input):
```

| status | means | Executive Assistant does |
| --- | --- | --- |
| `done` | Draft finished, or no draft needed | Brings the draft to the coach for `send / edit / skip` |
| `needs-input` | One fact missing, one question asked | Answers from what it knows, or asks the coach, then unblocks |
| `blocked` | Access, file or teammate result missing | Fixes the dependency or tells the coach |
| `needs-approval` | Something would leave the building | Gets the coach's yes; nothing is sent until then |

Rules:

- `numbers` are only what the Setter saw or the coach confirmed.
  Unknown is `missing`, never a guess.
- `hand to a teammate` names the teammate and includes the paragraph the
  Executive Assistant can paste into that teammate's card.
- `next` is proposed, never taken.
- Nothing in the report claims a message was sent, a call booked or a payment
  received unless the coach or the system confirmed it.

## What a distribution cannot do

Installing this repository sets up the `setter` profile only. It cannot change
your Executive Assistant. If your Executive Assistant keeps its own roster of
employees in its `SOUL.md`, add the Setter there yourself:

```
- **Setter** (`setter`): new leads: qualify, draft DMs and follow-ups, book calls, setter end-of-day report
```

The ready-made Executive Assistant in https://github.com/livefitforme-LFFM/coaches-hive-assistant already
lists every Coaches Hive employee.
