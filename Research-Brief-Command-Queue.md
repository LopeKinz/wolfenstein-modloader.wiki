# Mission: Retail Command Execution

**Objective:** Explain statically why `+map`, `+exec`, and `+loadGame` did not appear to execute visibly during a direct TNC retail launch, and identify a reliable command queue or config file that executes after engine initialization.

**Sources:** TNC-EXE located at `<Steam library>\steamapps\common\Wolfenstein.II.The.New.Colossus`, `base/build.cfg`, user configs/logs, local probe scripts, and documentation. No EXE patches, no process spawning, no Steam file modifications.

Search for exact string neighborhoods and known config ordering (`exec`, `startup`, `autoexec`, `default.cfg`, `Wolfenstein II The New ColossusConfig.cfg`, `+set`, `com_*`). Separate existing strings from actual registered retail commands.

**Acceptance:** Reproducible static explanation or a precise single next test with negative control. Report exclusively to `re_probes/agent_reports/command_queue.md`.
