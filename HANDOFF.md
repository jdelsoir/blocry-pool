## Session 2026-11-30

## State

- Pipeline green again. Manual run 46386220482: update, health and deploy succeeded; live `schedule.json` has weeks 2026-11-23 and 2026-11-30.
- Fix commit `134500f` (parser + 3 tests + `docs/SPEC.md` rules 5 and 6). 76 tests pass.
- Cause of the failures since 2026-11-23: the workbook gained a tab "du 29 nov au 6 décembre" (29 Nov 2026 is a Sunday, week really starts Monday 30 Nov), dated 2027 by the parser, and a stale copy of the 12 to 18 October tab appended after the 23 November tab (order broken).

## Decisions

- Parser-side fix only: the workbook cannot be edited.
- End date minus 6 days is a priority-2 fallback start: it only wins when every start interpretation lands in an implausible year. It emits a non-structural info warning.
- An old week placed after newer sheets and older than the published window is ignored (quiet warning, `--all-weeks` only), so it neither replaces the real week nor fails the order check.

## Open questions

- The stray October tab stays in the workbook; harmless now.
- Push run 46386203829 stays red from the transient deploy-pages error; not rerun.

## Next steps

- Check that the next week's tab (week of 2026-12-07) is dated correctly by the next scheduled runs.
- If a tab title is wrong at both ends, the fallback cannot help: watch for "far ahead" or "missing" health alerts.
