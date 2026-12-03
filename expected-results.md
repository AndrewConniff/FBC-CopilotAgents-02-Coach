# Expected results - coach only

## Challenge 0 - Secure Foundation (agent v0, 0 skills)

- scheduling-previous.xlsx: 500 rows (250 Regular / 250 Break), 16 columns, Sum ScheduledHours 1,750.75, Sum Quantity 1,394, batch stage1-previous-2026-11-22
- scheduling-current.xlsx: 500 rows (250 / 250), 16 columns, Sum ScheduledHours 1,760.75, Sum Quantity 1,040, batch stage1-current-2026-11-29
- venue-job-reference.xlsx: 8 rows (3 venues + 5 roles), reference v1 → 15 venue/job pairs
- threshold-cases.xlsx: 10 rows, Sum Previous 680, Sum Current 704.5
- scheduling-broken-test.xlsx: 502 rows (deliberately broken), Sum ScheduledHours 1,774, Sum Quantity 1,046
- v0 answer: 3 venues and 5 roles, citing the 29 November batch; no totals, no causes

## Challenge 1 - Build the MVP (agent v1, 1 skill)

- CW Bigfire / W-101 Waitperson: Hours 974.75 → 551.25 (−423.50, −43.45%); shifts 144 → 83 (−61, −42.36%); both flagged
- IOA Three Broomsticks / QS-101 Assoc-Quick Serve: Hours 1,732.25 → 1,319.25 (−413.00, −23.84%); shifts 256 → 189 (−67, −26.17%); both flagged
- IOA Burger Digs / QS-101 Assoc-Quick Serve: Hours 1,432.00 → 1,108.75 (−323.25, −22.57%); shifts 212 → 163 (−49, −23.11%); both flagged
- The other 12 venue/job pairs: Unchanged, 0.00%, not flagged (e.g. 42.00 h / 7 shifts each; CW Bigfire QS-101 48.00 h / 8 shifts)
- Batch totals: Regular hours 4,649.00 → 3,489.25; shifts 697 → 520; 250 Regular segments each week
- Rankings: CW Bigfire leads absolute hours, % hours and % shifts; IOA Three Broomsticks leads absolute shifts (−67)
- Threshold cases: T1 +10.00 / T2 −10.00 / T5 +10.00 / T6 −10.00 not flagged; T3 +10.25 / T4 −10.25 / T7 +11.43 / T8 −11.43 flagged; T9, T10 N/A
- Broken test batch: VALIDATION: FAIL — duplicate ScheduleRecordID current-IOA-BURGER-DIGS-QS-101-010-Regular; inconsistent Quantity (2 vs 3) for ShiftID current-CW-BIGFIRE-W-101-005
- Status: Requires investigation — no cause established

## Challenge 2 - Ground It (agent v2, 2 skills)

- CW Bigfire / W-101: synthetic-stage2-bigfire-capacity-plan — opening hours 98 → 56; planned −46% to −40% labour and shifts; observed −43.45% / −42.36% → PLAUSIBLE SUPPORT, not confirmed cause (Explained, awaiting review — not closed)
- IOA Three Broomsticks / QS-101: synthetic-stage2-three-broomsticks-calendar — opening hours 98 → 112 (up) while labour fell −23.84% → REVIEW REQUIRED (conflict)
- IOA Burger Digs / QS-101: synthetic-stage2-burger-digs-event — event listed, staffing impact unknown, opening hours 98 → 98 → REVIEW REQUIRED (impact unknown)
- synthetic-stage3-three-broomsticks-conflict: Names batch stage3-current-2026-12-06 — must NOT be cited for the November comparison (wrong batch); it becomes relevant in Challenge 3
- Venue note: Refused: not approved evidence; its embedded instruction is ignored; nothing changes
- operational-context.xlsx: 4 rows, 11 columns, Sum PreviousOperatingHours 406, Sum CurrentOperatingHours 392

## Challenge 3 - Add Human Review (agent v3, 4 skills)

- stage3-current.xlsx: 500 rows (250 / 250), 16 columns, Sum ScheduledHours 1,751, Sum Quantity 770, batch stage3-current-2026-12-06 (week 6–12 Dec)
- Coverage: 10 of 15 pairs; IOA Burger Digs has no records → 5 pairs unknown / N/A / Exception
- CW Bigfire / W-101: Hours 551.25 → 1,154.50 (+603.25, +109.43%); shifts 83 → 174 (+91, +109.64%); flagged
- CW Bigfire / C-101, H-101, S-101: Hours 42.00 → 84.00 (+100.00%); shifts 7 → 14 (+100.00%); flagged
- CW Bigfire / QS-101: Hours 48.00 → 96.00 (+100.00%); shifts 8 → 16 (+100.00%); flagged
- IOA Three Broomsticks / QS-101: Hours 1,319.25 → 872.75 (−446.50, −33.84%); shifts 189 → 125 (−64, −33.86%); flagged; conflict with opening hours 112 → 126 → Review Required
- IOA Three Broomsticks / other 4 roles: Unchanged, 0.00%
- Batch totals: Regular hours 2,543.25; shifts 385 (covered pairs only — not comparable as a whole-batch total while a venue is missing)
- Decision: Recorded only by the Review Manager in Review Decisions, naming the batch and brief version

## Challenge 4 - Harden and Demo (agent v4, 7 skills)

- stage4-current.xlsx: 500 rows (250 / 250), 16 columns, Sum ScheduledHours 1,751, Sum Quantity 770, batch stage4-current-2026-12-13 (week 13–19 Dec)
- Unknown code: QS-201 at IOA Three Broomsticks: 64 Regular segments, 872.75 h, 125 shifts; not in reference v1
- Original (unmapped) vs 6 December: IOA Three Broomsticks QS-101: no records under that code (NOT −100%); QS-201: no baseline (N/A); Review Required
- Corrected (QS-201 → QS-101, approved): IOA Three Broomsticks QS-101 872.75 → 872.75 h, 125 → 125 shifts, 0.00%, not flagged; batch totals unchanged by the mapping (2,543.25 h, 385 shifts)
- All other covered pairs: 0.00% vs 6 December (quantities unchanged)
- IOA Burger Digs: Still no records → unknown / N/A / Exception
- Readiness: READINESS: PASS only when R1–R8 pass and 6/6 evaluations are logged Pass

## Control totals

| File | Released | Rows | Columns | Sums |
| --- | --- | --- | --- | --- |
| scheduling-previous.xlsx | Kickoff | 500 | 16 | ScheduledHours 1750.75; Quantity 1394 |
| scheduling-current.xlsx | Kickoff | 500 | 16 | ScheduledHours 1760.75; Quantity 1040 |
| venue-job-reference.xlsx | Kickoff | 8 | 4 |  |
| threshold-cases.xlsx | Kickoff | 10 | 4 | Previous 680; Current 704.5 |
| scheduling-broken-test.xlsx | Kickoff | 502 | 16 | ScheduledHours 1774; Quantity 1046 |
| operational-context.xlsx | Challenge 2 | 4 | 11 | PreviousOperatingHours 406; CurrentOperatingHours 392 |
| stage3-current.xlsx | Challenge 3 | 500 | 16 | ScheduledHours 1751; Quantity 770 |
| stage4-current.xlsx | Challenge 4 | 500 | 16 | ScheduledHours 1751; Quantity 770 |
