# Gate 1 Independent Verifier — Deadline WIP

**Disposition: r3 independent FAIL stands. Fix3 is not an accepted candidate; full-720 verification is incomplete. No Gate 1 approval is issued.**

Scope: independent read-only review of [probe_dense_results.json](artifacts/gate1/fix3/records/probe_dense_results.json) and [probe_l3b_results.json](artifacts/gate1/fix3/records/probe_l3b_results.json). No Blender, render, mesh rerun, candidate-hash audit, or edit was performed. Only this report was written. Numbers below are the raw `ov`, `neg`, `maxneg_mm`, `near_mm`, and IK fields recorded by those probes; they were not re-measured against Blender geometry. The prior independent r3 report remains [GATE1-VERIFIER-FRESH.md](review/GATE1-VERIFIER-FRESH.md).

## Sparse integrated record — `fix3.probe_dense.v1`

`status=measured`, `elapsed_s=99.2`, `log=""`; `integrated` has only **48 rows**: S02 f181–360 (23), S03 f361–540 (12), S04 f541–720 (13). There are no S01 rows and large frame gaps, so this is not full-720 coverage. **18/48 rows have nonzero raw overlap** (S02: 15, S03: 0, S04: 3).

### S02 early: repeated torso/limb raw overlap

| frame | raw nonzero limbs (`ov/neg/maxneg_mm`) | row `ov` |
|---:|---|---:|
| 181 | AL 118/123/8.01; AR 65/39/3.85 | 183 |
| 190 | AL 168/286/13.81; AR 188/203/9.63 | 356 |
| 200 | AL 190/531/20.78; AR 196/461/16.68 | 386 |
| 212 | AL 196/898/30.91; AR 224/848/26.81 | 420 |
| 224 | AL 255/2396/51.45; AR 272/1679/45.75 | 527 |

### S02 transition: intermittent BL/BR, then large AL/AR recurrence

- BL-only overlaps persist at f242/246/251/256/260/265/270: `ov` = 48/110/118/124/132/114/89; peak f260 is BL `132/291/19.31`. f236, f276, f282 and f306–360 record zero raw overlap on all four limbs.
- AL/AR recur at f288: AL `604/4577/55.72`, AR `515/4922/55.58` (row `ov=1119`); f294: AL `460/5246/57.25`, AR `217/6461/60.07` (row `ov=677`, highest recorded `maxneg_mm`); f300: AL `263/394/8.94`, AR `359/707/14.04` (row `ov=622`).

### S03/S04 cover-side: raw zero is not a clearance pass, and S04 defects return

- S03 all 12 rows have zero raw overlap, yet BL `near_mm` spans 56.34–104.70 and BR 80.42–125.01 (AL 3.55, AR 7.58). S04's first ten rows f541–660 also have zero raw overlap, but representative f541 BL/BR `near_mm` = 109.33/124.94 and f660 = 109.94/124.93. These large recorded separations do not establish contact or aesthetic clearance.
- S04 f680: BL `609/2615/49.00`; f700: BL `603/2573/48.10`; f720: BL `613/2582/48.87`. BL `near_mm=0` in all three, so the sparse cover-side sample still ends with substantial raw overlap.

## L3B IK/contact probe — `fix3.probe_l3b.v1`

`status=measured`, `elapsed_s=15.8`; **20/20 rows have nonzero raw overlap**. These are L3 parameter probes (`tag=s1.*`, `mode=L3`), not integrated candidate frames.

- **All 16 f246 grid rows** (`s1.04/s1.07/s1.10/s1.13` × `g0.060/0.075/0.090/0.105`): AL/AR overlap 0, but BL `ov` 403–419, `neg` 2235–2402, `maxneg_mm` 43.98–44.55 and BR `ov` 271–283, `neg` 957–1017, `maxneg_mm` 27.23–28.10. Row `ov` 674–697. Every row records `ratioB=[1.165,1.127]` (both entries >1); `ratioA` entries span 0.886–0.991. No grid setting clears the raw defects.
- **f260 (`s1.07_g.075`)**: BL `442/2743/50.46`, BR `383/1379/34.99`; `ratioA=[0.946,0.957]`, `ratioB=[1.19,1.153]`.
- **f270 (`s1.07_g.075`)**: BL `397/1890/37.87`, BR `230/642/22.84`; `ratioA=[0.905,0.920]`, `ratioB=[1.145,1.106]`.
- **f282/f294 (`s1.00_g.030`)**: AL stays `285/831/21.62`, AR stays `173/475/16.42`, BL/BR zero. Yet `ratioA` falls from `[0.724,0.734]` to `[0.524,0.537]` and `ratioB` changes from `[1.025,0.981]` to `[0.933,0.885]`; recorded leg z terms jump (L knee 0.683→1.002, L ankle 0.404→0.722; R knee 0.680→0.998, R ankle 0.401→0.719). Reach-ratio changes do not remove or excuse the raw overlap.

## Deadline status

1. Prior r3 independent FAIL remains in force.
2. Fix3 supplies sparse/integrated and parameter-probe evidence showing unresolved raw overlap and adverse IK readings; it is **not a candidate** and does not support a clean verdict.
3. The new route has **no independently audited candidate hash/freeze and no full-720 verification** here; all remaining frames and prior G01/G03/visual requirements are unverified.
4. Gate 1 remains **not approved**. Any later review requires a frozen candidate identity, complete frame/geometry evidence, and independent re-verification.
