# Guardrails: put the brakes inside the vehicle

## The failure

A set of outbound messaging jobs, well written, each with a shell wrapper that
enforced the daily cap, the duplicate guard and a health gate before calling
them. Good controls. Real ones.

Then a scheduled job fired at 1am local time. The server ran in UTC, the cron
lines had been written as if they were local, and five hours of drift put
messages on people's phones in the middle of the night.

The postmortem found the deeper problem. The controls only applied when the job
ran the way it was supposed to. Running the sender by hand — which is exactly
what you do at 2am when something is broken — skipped every single one.

The seatbelt was in the garage, not in the car.

## The rule

Every control that protects a person lives **inside the program**, on the path
that always executes. Not in the scheduler, not in the wrapper, not in the
runbook, not in a code review checklist.

The test: if someone runs your entry point directly, with no arguments, at the
worst possible hour, does the protection still apply? If not, it is not
protection — it is a convention.

## The four controls

Applied in this order, because order encodes priority.

**1. Kill switch.** Checked first, before any other reasoning. If a human
flipped it, something is wrong and this is not the moment to be clever.

Make it a file. Not a feature flag, not a database row, not an environment
variable requiring a redeploy. A file works when the warehouse is down, when the
network is unreliable, and it can be flipped by someone who does not write code
— at 3am, from a phone, over SSH. Every dependency you add to a stop button is
another way for the stop button to fail.

**2. Environment guard.** The default environment must be the harmless one.
Production requires an explicit, typed confirmation. The cost of the extra flag
is a keystroke; the cost of the missing flag is real people.

**3. Delivery window.** Evaluated in the *recipient's* timezone, never the
server's. Servers run in UTC and schedules get written in local time; that gap
is the single most common cause of things happening at the wrong hour.

**4. Volume cap.** Finite by default, per channel. "No limit" has to be
requested out loud, because the batch that hurts you is always the one nobody
sized.

## The design guarantee

Whatever your gate returns, it can only ever be **smaller** than what it
received. Never longer, never containing something it was not given.

That single property is what makes it safe to add a gate to a system already
running in production. The worst it can do is block a batch, and not sending for
one cycle always beats sending something you cannot recall.

Write that guarantee as the first test in the file.

## Check early, before you pay

Run the checks that do not depend on the data *before* you fetch the data. Then
"kill switch is on" means the program did nothing at all — rather than
discovering the problem halfway through, holding a recipient list it already
spent money to build.

```
preflight()        <- kill switch, environment, window
fetch()            <- the expensive part
authorize(list)    <- the cap, plus everything above again
send()
record()
```

## Autonomy scales with reversibility

The higher the blast radius, the tighter the default:

| The system... | Default posture |
|---|---|
| Reads and reports | Runs unattended |
| Writes to a system of record | Cap, audit trail, daily reconciliation |
| Contacts a person | All four controls, narrow window |
| Calls, pays, or deletes | All four, plus a human approving each batch |

This is not a statement about how good the model or the code is. It is a
statement about what happens when it is wrong.

## Implementation

A working, dependency-free reference implementation of exactly this:
**[safe-send](https://github.com/PLACEHOLDER-USER/safe-send)**.
