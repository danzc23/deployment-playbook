# Verification: a claim is not true until something checks it

## The rule

"It's working now" is a hypothesis. The system is fixed when a query or a test
says so — and keeps saying so tomorrow, without you being there to ask.

## Where this came from

A systematic audit of one accounting module produced 65 findings. Fifty-nine
were real bugs: silent ones, the kind that do not raise an error and instead
quietly produce a number that is wrong by a plausible-looking amount.

None of them were caught by anyone reading the code. They were caught by
comparing what the code produced against what reality said, one figure at a
time.

The lesson is not "audit more." It is that **a bug you fixed without leaving a
check behind will come back**, and you will find it the same expensive way.

## Every fix leaves a check

The fix is not done when the behaviour changes. It is done when:

1. You ran a query **before** and captured the wrong result.
2. You ran the same query **after** and captured the right one.
3. You added a check that would have failed before the fix and passes now.
4. That check runs on a schedule and tells someone when it stops passing.

Step 4 is what makes step 3 worth doing. A test that only runs when you remember
to run it protects nothing.

## Health checks are for data, evaluations are for models

They are not the same thing and one does not cover the other.

**A health check** answers: is the pipeline still true? Row counts within range,
no duplicate keys, freshness inside the window, totals reconciling against the
source, no negative values where negatives are impossible.

**An evaluation** answers: is the model still right? A fixed set of cases with
known answers, a number comparable between versions, reported per criterion
rather than as a single average.

A system with an AI component needs both. Passing health checks on garbage the
model produced is a very convincing way to be wrong.

## Backtest on a schedule

Once a month, run today's logic over last month's reality and check whether it
would have been right.

Rules and models rot quietly. Nothing errors. The world moves, a threshold
tuned in March stops making sense in September, and the only way you find out is
by asking.

This is also how you separate "the model got worse" from "the world changed" —
which are different problems with different fixes.

## Signals that something is already wrong

Worth stopping for, whether or not anything errored:

- **A number moved by a suspiciously round multiple.** 6×, 8×, exactly 19%.
  Those are encoding bugs, double counting and tax-inclusive figures. Real
  performance rarely arrives in clean ratios.
- **Totals rise while the per-unit metric falls.** You are averaging over a
  changing population and reading it as growth. Segment before you celebrate.
- **A source stopped changing but never errored.** Frozen is worse than broken,
  because broken announces itself.
- **Two systems that should agree have drifted** and nobody can state the gap in
  a number.
- **A result improved right after an unrelated deployment.**
- **The fix worked but nobody can name the query that proves it.**

## Write down what you cannot verify

Every measurement has a lens. When a figure carries selection bias, an estimate,
or a lens that flatters you, say so next to the figure — not in a footnote, in
the same sentence.

Stating the weakness costs you nothing with people who know, and it is the only
thing that makes the strong numbers believable.
