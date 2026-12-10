# NINA Target Scheduler plugin (database and planner behavior)

Facts observed against Target Scheduler 5.9.6.1 in NINA 3.2.0.9001, from the plugin's source (<https://github.com/tcpalmer/nina.plugin.targetscheduler>) and by running the plugin on a copy of a real database. Verify against the installed version before relying on them for a different one.

## Which filter is taken first

- By default a target's exposure plans are used in the order they were created (plan `Id`). The plugin sorts by plan Id where it loads a target for its screens (`Target.OrderExposurePlans`). The planner's own load has no explicit sort, but its plan preview behaves the same way: a target whose `LeXtr` plan was created before its `UVIR` plan got `LeXtr` first, although `UVIR` was the earlier exposure template and was never rejected.
- With a project's filter switch frequency at 0, the planner takes the first plan that is not finished and repeats it until it is done. So plan creation order is the filter priority.
- The order of the exposure templates has no effect by itself. It only matters indirectly, when a tool creates plans in template order.
- A plan added to a target later comes after the plans the target already has. The plugin cannot renumber plans.
- Two settings replace the default order: a target's Override Exposure Order (an explicit repeating sequence of exposures and dithers, edited per target) and a project's Smart Exposure Order (the filter with the best moon avoidance score first).
- The preview plans more frames than the plan's desired count when grading is off (375 for a desired 300 was seen). This looks like the exposure throttle; the cause was not confirmed.

## Exposure templates

- The template form's fields and limits: name and filter (required); default exposure 0 to 32767 s; gain, offset and readout mode as a whole number of 0 or more, stored as -1 when left blank (camera default); binning 1x1 to 4x4 stored as 1 to 4; twilight level stored as 0 Nighttime, 1 Astronomical, 2 Nautical, 3 Civil; twilight offset -999 to 999 minutes; dither after every, -1 when blank (use the project's); maximum humidity 0 to 100, 0 ignores it; classic moon avoidance on/off, separation 0 to 180, width 1 to 14; relaxation scale 0 (off) to 8, minimum altitude -90 to 0, maximum altitude 0 to 30, moon must be down.
- The plugin's C# model has non-nullable numbers for these columns (only binning is nullable). A row written from outside the plugin needs a value in every column.
- The plugin lists a profile's templates without an ORDER BY, which in practice is creation order.
- Two templates may use the same filter. A second template on the same filter with a shorter exposure is a way to plan short exposures for a bright core without any other feature.
- A template is tied to a profile id. Rows whose profile id matches no NINA profile on the machine show up as orphaned.

## Checking an external database edit against the real plugin

- The plugin has a read-only HTTP API, off by default: `enableAPI` and `apiPort` (8188) in the `profilepreference` row of the active NINA profile. Base path `/ts/v0`. Useful calls: `/version`, `/profiles`, `/profiles/{id}/projects`, `/projects/{project guid}/targets` (targets with their exposure plans, template name and resolved exposure) and `/profiles/{id}/preview` (runs the plugin's planner; optional `startTime`).
- The preview works for any NINA profile on the machine, not only the active one. It needs an active project with an active target that is visible that night.
- The database lives at `%LOCALAPPDATA%\NINA\SchedulerPlugin\schedulerdb.sqlite`. At start the plugin copies it to a dated backup next to it and writes its log under `Logs`. The log records each planner selection (`Selected Filter: ...`), which shows the order and any rejection.
- To test with a copy of someone else's database, rewrite the profile ids in the copy to profile ids that exist on the test machine.
- When the API starts, Windows shows a firewall prompt for NINA. Localhost access works without allowing it. UI Automation does not list that prompt (window `Windows Security`, class `Shell_SystemDialog`, process `PickerHost`); posting `WM_CLOSE` to it while it is the foreground window dismisses it. Dismissing leaves two inbound Block rules for NINA.
- NINA's plugin list and the plugin's trees are not in the UI Automation tree. The main sidebar tabs are, as unnamed tab items that can be told apart by position.
