# Pipeline picture

Triggered by a task or a weekly routine. Budget 30 minutes. The outcome is a short dated note a person
can read in two minutes: what moved, what is stuck, what needs a decision.

## 1. Read the source
Read the pipeline from the CRM or export named on the task (read only). If you cannot read it, say so
and stop. A picture built from memory is worse than none. Record the date and time you read it.

## 2. Compare
Compare with the previous `reports/*-pipeline.md`. List, by account name and stage only:
- moved forward since last time;
- moved backward or closed lost;
- untouched for longer than the usual gap (state the gap and where it came from);
- new.

## 3. Write `reports/YYYY-MM-DD-pipeline.md`
Sections: **Moved**, **Stuck**, **New**, **Needs a decision**, **Unknown**, **Sources**. Every number is
one you read, with the read time. Do not forecast and do not add "probability" columns nobody set.

## 4. Finish
Attach it to the task (`tico task attach`), and finish with a two-line note: the biggest movement and the
biggest stuck item. One task to the owner of the stuck account if a decision is needed.
