# Changelog

## Unreleased

- **Full PSS re-read only where a saturation can act.** It ran from 5 points under the
  system threshold, where no saturation can stop anything: system memory comes from
  `/proc/meminfo`, fresh on every pass. With memory around 85 %, one workstation paid
  0.48 s of CPU per pass instead of 0.10 s for no decision. The re-read now starts at the
  system threshold itself, and still from 85 % of the agents' cap (their total comes from
  cached PSS). Tests: `FreshPss`.
- **One dialog per application, not one per process.** Roblox Studio started with
  `guard-ram launch -- flatpak run org.vinegarhq.Vinegar` gave twelve dialogs after an hour
  idle: `flatpak run` becomes a `bwrap` with an empty environment and Wine's daemons are
  reparented, so every piece became its own unit. `launch` now names its process in
  `GUARD_RAM_LAUNCH`; units of one launch, or a unit under another `for-user` unit, share
  one dialog. It comes once all of them are idle, names the application (`--reason`) and
  counts its processes, and its answer applies to all of them. A helper born later takes
  the application's clock rather than a fresh hour. Before this, Stop on an idle
  `wineserver` could end a Studio still in use. (`OneDialogPerApplication`)

- **Saturation no longer stops what was just started again.** A unit its owner started
  again less than 30 min after a stop comes after everything else. When only the agents'
  cap is exceeded, it is spared, the agents too, and the saturation event says so. Only a
  system above its threshold reaches it. Before this, on one workstation, Unity compilations
  were stopped over the cap and started again by the agent 162 times in two days.
  (`test_restart_spared_over_the_cap`, `test_restart_stopped_when_the_system_is_full`)

## 1.0.0 — first public release

Guard Ram replaces a private script that killed the whole tree of every Claude Code
agent above a fixed memory cap. Everything below was measured on one workstation
before release. Each item names the test that fails if it is reverted.

**Scope and decisions**

- Codex and detached processes are in scope, not only the descendants of Claude Code
  agents. Idle units are stopped after 20 + 20 min, units started for the user get a
  dialog after 1 h instead, and saturation stops by priority.
- **Detached processes with a cleared environment** are found by cgroup: reparented to
  systemd, in the cgroup of the application running the agents, born after its first
  agent. Tests: `test_detached_without_variables_found_by_cgroup`,
  `test_cgroup_ignores_the_app_helpers`.
- **Configurable limits**: `[limits] agents_mb` (a third of physical memory by default)
  and `system_pct` (90). Tests: `test_default_cap_is_a_third_of_memory`,
  `test_cap_applies_to_saturation`.

**False negatives found on real processes**

- **An idle agent no longer keeps its MCP servers alive.** It writes its session log in
  the background, and its MCP servers inherited that and never stopped. They now
  inherit only from hook heartbeats or the agent computing at 10 % or more. Test:
  `test_agent_background_writes_do_not_keep_its_mcp`.
- **Only new connections from outside the unit count.** A game editor's own workers
  kept reconnecting to it, so it was never idle. Tests:
  `test_connection_inside_the_unit_does_not_count`,
  `test_open_silent_connection_does_not_count`.
- **Reading without writing is not activity.** An idle `claude mcp serve` re-read
  121 KB of settings per 15 s pass and wrote nothing. Below 1 MB, I/O counts only with
  at least 4 KB written, above three times the unit's learned background noise (capped
  at 40 KB), on two passes in a row. Tests: `test_reading_only_is_noise`,
  `test_regular_polling_learned_as_noise`, `test_slow_download_stays_active`,
  `test_isolated_io_burst_ignored`.

**False positives**

- **First deployment incident:** an editor started for the user (about 10 GB) counted
  in the agents' cap, which triggered a saturation that stopped six MCP servers of live
  sessions. Units for the user now count only towards the system threshold, and no
  saturation is acted on without history unless the system itself saturates. Tests:
  `test_for_user_outside_the_agents_cap`,
  `test_no_stop_without_history_if_the_system_is_fine`.
- **An adversarial review found ten defects.** The six that could stop the wrong thing
  or nothing at all were fixed: saturation sorted on the 20-minute state, no agent
  stopped for pressure from outside, the Codex desktop server never stopped, broken
  rules suspend stops, stop results logged, a failed dialog is not an answer. Tests:
  `test_pressure_from_outside_stops_only_idle_units`,
  `test_codex_desktop_server_never_stopped`, `test_broken_file_no_stop_for_inactivity`.
- **Signals through `pidfd`**, opened before the identity check, so a recycled pid is
  never signalled. Test: `test_recycled_pid_untouched`.

**Traceability**

- `restarted_after_stop`: a process started again within 30 min of being stopped, by the
  session that lost it, is logged as a probable false positive. On the first day it fired
  4 times, and every one was wrong: a 16-second `claude --model haiku -p` of another
  session, started in the same folder, had loaded the same MCP servers. The detector now
  compares sessions, then agents, and counts a restart whose owner is unknown. Tests:
  `test_stop_then_restart_flagged`, `test_same_command_from_another_session_not_flagged`,
  `test_session_resumed_by_a_new_agent_flagged`, `test_other_agent_without_sessions_not_flagged`,
  `test_unknown_owner_flagged`.
- Every stop records the last sign of life seen. Test: `test_last_signal_kept`.

**Cost**

- 0.5 s → 0.08 s of CPU per pass. `smaps_rollup` cost 150 ms for one large editor. PSS
  is now cached for a minute while RSS stays within 10 %, and re-read for every process
  near a threshold.

**Install**

- `install.py` installs a copy, the systemd units and the skill, and merges the Claude
  Code hooks only with `--merge-hooks`. [AGENT_INSTALL.md](AGENT_INSTALL.md) lets an
  agent run the install step by step, asking the user before each change. Tests:
  `test_keeps_existing_settings_and_hooks`, `test_running_twice_adds_nothing`,
  `test_invalid_json_left_untouched`.
- **The guide was followed step by step on a new account of a clean Ubuntu 24.04 VM**,
  with a simulated agent session. Everything worked, including a real stop of an orphan
  and the protection of a unit by a local rule. Five frictions were fixed:
  - multi-line command lines broke the listing and the journal display. They are now
    shown on one line (test `test_multi_line_command_shown_on_one_line`).
  - the test run ended on installer messages instead of `OK`.
  - `~/.local/bin` was not in the `PATH` of the new account. The installer now says so.
  - the guide's dry run hid small units.
  - nothing removed the hooks on uninstall. `--remove-hooks` does, and the empty skill
    folder is removed (test `test_removes_only_guard_ram_hooks`).
