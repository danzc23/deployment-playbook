# Progressive rollout: one before thirty-six

## The rule

Nothing reaches everyone at once. Ever, including when you are certain.

The sequence is always: one unit → look at it with your own eyes → an explicit
human yes → the rest. The gate between stages is a person saying the word, not a
timer expiring.

## Why the first unit matters more than the percentage

A change pushed to one location and found wrong costs a conversation. The same
change pushed to thirty-six locations costs credibility, and credibility is what
lets you push the next change at all.

The canary is not about statistical confidence. With one unit you have no
statistics. It is about **seeing the thing in the real world before it is
expensive to have been wrong**.

## What "look at it" means

Not "no errors in the log." Errors are the easy failure. What you are looking
for is the change that works perfectly and is still wrong:

- The discount applied, but under a name the accounting team will not recognize.
- The message sent, but rendering broken on the device people actually use.
- The number updated, but now inconsistent with the report someone else runs.

Take a screenshot. Compare it against what you expected before you started. The
comparison is the control.

## Validate where the user is, not where you are

A landing page redesign tested on a 27-inch monitor looked excellent. Inside the
in-app browser of a mobile social app — where the traffic actually came from —
a fixed background element covered the call to action.

The funnel fell from roughly twenty-five conversions a day to three before
anyone connected the two events.

**Every front-end change is validated on a real phone, in the real in-app
browser, on the real network.** Desktop is a preview, not a test. This is why
the rollout percentage was too high: the canary was large enough to hurt and too
small to be noticed quickly.

## Sizing the canary

The bad instinct is to split fifty-fifty so you get an answer sooner. That gives
half your population the untested version.

| Situation | Canary |
|---|---|
| Front end where conversion can collapse | 1–5%, watched hourly |
| Configuration replicated across locations | Exactly one location |
| Backend change with a reversible write | 10% |
| Anything touching money | One transaction, inspected by hand |

Slow is a feature. If a change cannot survive a day at one percent, it was never
going to survive a month at a hundred.

## Watch the metric you are not trying to move

Define, in advance, a **guardrail metric**: something you do not expect to
improve, only to not get worse, with a threshold that aborts the rollout.

Optimizing the target while quietly destroying something adjacent is the most
common way a successful experiment does damage.

## Every rollout has a way back

Not "we could revert if we had to." An actual sequence someone has executed at
least once, written down, that does not require the person who wrote the change
to be awake.

If the rollback has never been performed, you do not have one — you have an
intention.
