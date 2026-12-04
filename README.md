# agentic-degrees

Self-study workspace for two MIT OpenCourseWare degree-equivalent tracks, electrical engineering and software engineering, plus authored lessons that turn the course material into teachable artifacts. The workspace holds the downloaded curriculum, the lesson plans and progress records, and a checker that keeps authored lessons consistent.

```mermaid
flowchart LR
    Cur["curriculum.json<br/>19 courses, two tracks"] --> DL["download_ocw.py"]
    DL --> OCW["mit-ocw-curriculum/<br/>notes, assignments, exams, manifest"]
    OCW --> TW["teach-workspace/<br/>mission, lesson map, lessons, records"]
    TW --> Chk["verify_workspace.py"]
    TW --> Pages["gap-ee-week1<br/>GitHub Pages lessons"]
    Research["research/ and plans/"] --> TW
```

## What is here

| Path | Contents |
|---|---|
| `curriculum.json` | The 19-course plan: course number, track, order, OCW slug |
| `download_ocw.py` | Builds `mit-ocw-curriculum/` from the OCW download manifests; skips videos |
| `mit-ocw-curriculum/` | 19 courses, about 710 non-video files (lecture notes, assignments, exams, readings, software) |
| `teach-workspace/` | Mission, resources, glossary, lesson map, authored lessons, learning records, progress |
| `teach-workspace/gap-ee/` | The energy-efficiency-as-a-service crash course built for the Gap Inc. clean-heat work |
| `teach-workspace/tools/verify_workspace.py` | Checks required files, numbering, stylesheet links and quiz sections |
| `research/` | Source notes and pre-planning briefs, with a sources ledger |
| `plans/` | The two-month MIT OCW plan and the gap-ee course plan |

## Tracks

- **Software engineering (10 courses).** 6.0001 and 6.0002 build the Python and modeling base, 6.042J and 6.006 add discrete math and algorithms, then software construction, systems, distributed systems, automata and advanced data structures.
- **Electrical engineering (9 courses).** 6.01SC and 6.002 build circuits and signals, then 6.003, 6.007, 6.012, 6.061, 6.685, 6.622 and 6.071J cover power systems, machines, power electronics and measurement.

Videos are not stored in the repository. Each course folder has `videos.txt` with the official OCW playlist links; stream them or fetch them with `yt-dlp` when needed.

## Working with the workspace

```bash
# Refresh the downloaded course material (writes into mit-ocw-curriculum/)
python download_ocw.py

# Check the authored workspace contract
python teach-workspace/tools/verify_workspace.py teach-workspace
```

Lessons are numbered `NNNN-slug.html`, run from `0001`, link the shared stylesheet, name a primary source, link back to `MISSION.md` and include a quiz. Learning records are numbered the same way and live under `teach-workspace/learning-records/`. `LESSON-MAP.md` is the plan of record; `PROGRESS.md` tracks hours, completed lessons and weekly checklists.

The published `gap-ee-week1` repository carries the first five lessons as a static GitHub Pages site. Change a lesson here, then copy it there when it is ready to publish.

## Notes

- `mit-ocw-curriculum/` is read-only study material. Do not edit downloaded files; put your own work in `teach-workspace/work/`.
- The plan is built for 12 to 14 focused hours a week, 60/40 EE to software engineering, with week 6 as buffer.
- OCW grants no credential and no graded feedback. Completion is defined by the checks in `MISSION.md`: timed finals, problem sets and the design lab.
