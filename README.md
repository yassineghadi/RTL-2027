# RTL 2027 · Start here

**First session** — Open [HANDOFF.md](HANDOFF.md). Fill [the trace](labs/W01/trace.csv) by hand before opening the RTL. The first question is which word survives edge 3. No installation is needed for that exercise.

## One private folder, many short chats

1. Extract this entire folder on your Lenovo. Put it in one permanent location, open its root in Codex and keep it private. Git is optional but recommended. If using a new local Git folder, run `git init`, review the files and make a local baseline commit. Use a private backup you control. Keep the spreadsheet outside the repository. Never upload employer code, screenshots, internal IP manuals or production logs.
2. In Codex start a fresh thread for each lab or week. Say **Read AGENTS.md and run python3 coach.py resume. Mentor me on the current session. Ask one question and wait. Leave the implementation to me.** Use `py -3` in Windows if that is your Python launcher. The journal needs Python 3.9+ with only the standard library. Work in one copy and use one writer at a time.
3. Optionally create a private ChatGPT Project for verbal practice and theory. Paste [these instructions](Project-instructions.md) into the Project. Start a new chat with the latest HANDOFF.md attached, or paste the output of `python3 coach.py resume`. Give it the relevant attempt or trace when needed. A chat cannot see a changed local file automatically. When two copies disagree, trust the latest local journal, then regenerate the handoff. Do not keep a second journal.
4. Keep your files in labs/Wnn and put a brief report in evidence/Wnn using [the template](evidence/Template.md). At the end say **Close this session. I spent ___ minutes. My evidence is ___. Record the exact attempt, remaining weakness and one next action. Run coach.py, then show me the next revision.** From a phone, bring this note back to Codex before starting the next task. Check the journal changed. Commit reviewed local changes and back up regularly.
5. Use the private spreadsheet at reviews for competency ratings, quarterly decisions and job applications. It does not sync with the journal. Daily hours and pass history live only in the journal.

## Commands if Codex is unavailable

From this folder run `python3 coach.py` to see the current session. To log work use the current revision, your actual time and a single line for each field. Example for a partial attempt only, after working on the trace:

```sh
python3 coach.py hold --expect 0 --minutes 25 --did "Predicted edges 1 to 3" --evidence "labs/W01/trace.csv" --gap "Replacement edge unclear" --next "Finish edges 4 to 6 and check both handshakes"
```

- **hold** preserves the slot. Use it for an incomplete task, a setup block or a retest in progress.
- **done** advances one weekday when the task is complete and a nonempty evidence file is provided. Its path must be relative to this folder. The script checks file existence. The learner and reviewer must verify the actual content.
- **review** on Saturday uses the same fields plus `--marks 26 17 13 14 8 8` as an example. The order is correctness, architecture, verification, independence, timing/resources and English. Add `--clean` only if the [rubric](review/Reviews.md) is fully satisfied. A score below 80 or no clean confirmation holds the same review. Log a separate retest. Do not add study time twice.
- **rebuild** regenerates HANDOFF.md from the journal after a file is lost or a restored backup is opened. Run it before starting if unsure. If two sessions have the same revision, reconcile the actual work before recording anything else. Never edit the generated handoff as a substitute for logging.
- After an accidental entry, use a reviewed backup or Git history to restore the last correct journal version, retain the mistaken record separately, then rebuild. No automatic cloud upload, grading, scheduling or model subscription is involved in the script.

## Guide to the year

[2027 calendar](Calendar.md) · [Six project specifications](Projects.md) · [Reading and tool references](Reading.md) · [Reviews and interviews](review/Reviews.md) · [Starting evidence](progress/Baseline.md)

46 active weeks and six flexible weeks starting 4 January. Suggested local time is 07:00–08:30 Monday through Friday and 150 flexible minutes on Saturday. Sundays off. If a review is missed, use a buffer or shift later dates. Complete foundations before expanding scope.

For RTL labs, establish a local simulator, such as Verilator in WSL2. Check `verilator --version` and follow the linked example in Reading.md. For a timed bench named tb in labs/W01/tb.sv an example from the root is `verilator --binary --timing --assert -Wall --top-module tb labs/W01/stream_stage.sv labs/W01/tb.sv` followed by `./obj_dir/Vtb`. Write the bench before running it. Later, add synthesis, formal and board tools as required. A simulated run is not a hardware observation.

The folder design borrows [ICM's selective reading principle](https://github.com/RinDig/Interpretable-Context-Methodology). See [Codex project instructions](https://developers.openai.com/codex/guides/agents-md/) and [ChatGPT Projects](https://help.openai.com/en/articles/10169521-projects-in-chatgpt). No orchestration framework is required.
