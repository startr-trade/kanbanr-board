# The Releases page lists releases in the order they were added, and a stage button has no confirmation

## Why
On 8 Nov 2026 the user meant to promote v0.5.1 to main and clicked Promote on v0.6.0 instead. The Releases page shows releases in the order they were added to `releases.yaml`, so v0.5.1, a patch added after v0.6.0 and v0.7.0 were planned, sits below both. Nothing on the button says which release it acts on beyond the card it is in, and the click took effect at once. v0.6.0 went to candidate with unbuilt work in it; it was undone by hand (board commit d61821ce, the prepared `release/v0.6.0` branch at 51bb246 deleted), since no command steps a release back.

## Scope
- The Releases page, `kanbanr release list` and the JSON export order releases by version, newest first, matching [FTR-031](/p/kanbanr/feature/FTR-031)'s order for milestones.
- A stage button names the release and the stage in a confirmation before it acts (e.g. "Promote v0.6.0 to candidate?").
- Decide at design whether a release stage taken by mistake can be stepped back by a command while nothing has been pushed or tagged.

Requirements and the design come at the design stage.
