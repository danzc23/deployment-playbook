# deployment-playbook

**Twenty-one rules for putting automated systems in front of real people, and
the protocol for proving they work.**

This is not a style guide. Every rule here was written the day something broke,
and each one names the failure that produced it. It came out of running a
portfolio of data, automation and AI programs for a retail network across two
countries — nine internal business units, dozens of scheduled jobs, outbound
messaging to tens of thousands of customers, and a regulated accounting pipeline
where a wrong number is a fine.

The audit that started it found 65 defects in one module. Fifty-nine were real
bugs. The rules exist so that number goes down instead of repeating.

---

## The four laws

Everything else is detail.

### 1. A claim is not true until something checks it

"It's working now" is a hypothesis. The system is fixed when a query or a test
says so, and keeps saying so tomorrow without you. Every bug that gets fixed
leaves behind a check that would have caught it — that is what turns a fix into
progress rather than a coincidence.

→ [patterns/verification.md](patterns/verification.md)

### 2. Roll out narrow, then widen

One store before thirty-six. One percent before fifty. A screenshot and an
explicit yes between stages. The point is not caution for its own sake — it is
that a mistake caught at one unit costs a conversation, and the same mistake
caught at thirty-six costs a relationship.

→ [patterns/progressive-rollout.md](patterns/progressive-rollout.md)

### 3. Put the brakes inside the vehicle

Controls that live in the wrapper only work when the job runs the way it is
scheduled. They do not protect you at 2am when you run the thing by hand,
which is exactly when you need them. Caps, windows, kill switches and approval
gates belong in the program.

→ [patterns/guardrails.md](patterns/guardrails.md)

### 4. Know what would make you kill it

Before launch, write down the number that means this is working and the number
that means it is not. A program without a stated failure condition never dies —
it just quietly consumes budget while everyone waits for it to turn around.

→ [patterns/viability.md](patterns/viability.md)

---

## The twenty-one rules

### Building

1. **One definition, one place.** A business metric gets defined once, in one
   layer, and everything downstream inherits it. Two definitions of "revenue"
   means two numbers in two meetings and no way to tell which is right.
2. **Normalize at ingestion, never at analysis.** Mixed date formats, mixed
   encodings and mixed units must die at the door. Fixed downstream, they get
   fixed differently in each query.
3. **One timezone discipline.** Store in UTC, evaluate in the user's local zone,
   and never let the server's clock decide. Most scheduling disasters are this
   rule, violated once.
4. **Re-running must be free.** Every job is idempotent — same input, same
   result, no duplicates. If re-running is dangerous, you will avoid re-running
   during exactly the incident where you need to.
5. **Explicit beats implicit, always.** No unbounded defaults, no silent
   fallbacks, no "it'll probably be fine." Unlimited has to be typed out.
6. **Fail loudly, early, and with the fix in the message.** An error that says
   what broke and how to resume is worth ten that say `None`.
7. **Deduplicate at the source.** Retries and streaming inserts will duplicate.
   Design for it rather than cleaning up after it.
8. **The expensive query goes after the cheap check.** Validate what does not
   depend on the data before you pay for the data.
9. **Dry run is not a luxury.** Every job that writes or sends supports showing
   what it would do without doing it.
10. **Configuration lives outside the code.** Anything that changes per
    environment is an environment variable, not a constant someone will edit
    under pressure.

### Deploying

11. **Canary is mandatory, not a phase you skip when you are confident.**
12. **Every rollout has a way back, tested before it is needed.**
13. **Validate on the device the user actually holds.** A page that looks right
    on a 27-inch monitor can be unusable inside a mobile in-app browser. This
    rule cost a live funnel most of its conversions before it was written.
14. **Irreversible actions require a human.** Money moving, messages leaving,
    records being deleted — a person confirms, in the program, not in the
    runbook.
15. **The kill switch is a file.** Not a flag, not a database row, not a
    redeploy. It has to work when everything else is down and be usable by
    someone who does not code.

### Operating

16. **Every module has a health check, and every fixed bug adds one.**
17. **An alert that fires constantly is not an alert.** Tune it or delete it.
18. **Log what actually happened, on disk, locally.** During an incident you
    cannot depend on the warehouse that may be what broke.
19. **Freshness is part of correctness.** A pipeline silently serving
    three-week-old data is broken, even though nothing errored.
20. **Backtest monthly against reality.** Run today's logic over last month and
    check it would have been right. Models and rules rot quietly.
21. **Every program shows whether it pays.** A live board with cost, return and
    the threshold that would end it. Programs without one survive on narrative.

---

## The pre-production checklist

Nothing ships until every line has an answer.

- [ ] What is the baseline number, measured **before** this change?
- [ ] What result means success, and what result means we stop?
- [ ] What is the blast radius if it is wrong — how many people, how much money?
- [ ] Can it be turned off without a deploy?
- [ ] Can it be re-run safely?
- [ ] Which check will notice when it breaks, and who does it wake?
- [ ] Has it been seen on a real device, in real conditions?
- [ ] What is the rollback, and has anyone actually performed it?
- [ ] Which single person can explain this at 3am?

## Signals that something is already wrong

Symptoms worth stopping for, whether or not anything has errored:

- A number moved by a suspiciously round multiple — 6×, 8×, 19%. Those are
  encoding bugs, double counting and tax-inclusive figures, not performance.
- Totals grow while the per-unit metric falls. You are averaging over a changing
  population and reading it as growth.
- A result improves right after a deployment nobody connected to it.
- A source stops changing but never errors. Frozen is worse than failing,
  because failing announces itself.
- Two systems that should agree drift apart and nobody can say by how much.
- The fix worked, but nobody can name the query that proves it.

---

## Applying this to AI systems

Everything above predates the model and applies unchanged. Three additions:

- **An evaluation is the health check for a model.** A fixed set of cases with
  known answers, a number that is comparable between versions, and a report per
  criterion rather than a single average. "It seems better" is rule 1, violated.
- **The prompt is code.** Versioned, reviewed, revertible, and evaluated before
  and after every change.
- **Autonomy scales with reversibility.** Read-only work can run unattended.
  Anything that contacts a person, moves money or writes to a system of record
  earns rule 14, regardless of how good the model is.

## License

CC BY 4.0 — use it, adapt it, credit it.
