# Worked example

A hypothetical audio-review product lets producers upload versions of a track and share review links. The people and observations here are synthetic.

## Shape the problem and choose an appetite

A producer sent a reviewer version 4, then uploaded version 5 while the reviewer was deciding. After approving version 4, the reviewer opened the project’s generic download menu and downloaded the new version by mistake. Their workaround was to ask the producer to find and resend version 4.

**Problem.** A reviewer cannot reliably retrieve the exact version they approved from that approval record.

**Appetite.** Two uninterrupted weeks with one designer and one engineer. Fixing download fidelity at the review decision is the goal. The time stays fixed while the team can simplify how the control appears.

**Essential elements.** The approval record shows the version label and a download action. The action resolves the exact approved file for someone allowed to access it. If the file is absent or access is revoked, the product explains the failure and preserves existing access rules.

**Breadboard.**

- Review result → open approval details → approval record.
- Approval record → download approved mix → exact approved file, if available and authorized.
- Approval record → download with missing file or revoked access → clear error using the existing permitted response.

**Rabbit hole.** An approval may currently point to a revision record while downloads resolve the latest uploaded file. Inspect the association before betting. Reuse an existing signed download mechanism and verify it can use the authorized immutable file identifier.

**No-gos.** Changes to the overall version-history interface, new reviewer permissions, bulk downloads, and restoring deleted files.

## Bet and hand over

Compare the pitch alongside alternative bets on the importance of the problem, appetite, fit, timing, and real team availability. Suppose the team selects this as a small batch project and reserves the actual two weeks. Keep the scope boundary and stop condition visible in the kickoff. Give the team responsibility for the execution tasks.

A meaningful first slice is to open an approval containing version 4, add a plain download control, and exercise the real path while version 5 is also available. Given approved file A and newer file B, the downloaded file must match A. A reviewer's lack of permission or an absent file must give the existing safe behavior without leaking unrelated files. Use fixture files rather than customer audio.

## Map and report scopes

| Scope | Finish evidence | Illustrative hill position |
| --- | --- | --- |
| Resolve the approved version | A test project selects approved A despite new upload B | Downhill after working proof |
| Wire the download control | A reviewer clicks from an approval and receives file A | Downhill after the interaction is connected |
| Handle missing and revoked files | Both states follow the intended access rules and useful error path | Uphill until the current permission and retention behavior is understood |

If the last scope stays still, ask whether the issue is the authorization rule, retention behavior, or a single scope hiding two separate states. Test the uncertain behavior first. Add one history note about what the team learned.

## Hammer scope and close

The existing version list can stay in place. A new approval-page layout and batch download shortcuts are optional. Correct file identity, access behavior, and a way to reach the action are required. Compare the simplified release to the current workaround of asking the producer to resend the file. Exercise the normal reviewer path and the consequential failure cases in the intended environment.

If authorization remains open at the time limit, apply the circuit breaker instead of committing to a short extension. A bounded extension could be considered if the only remaining work is understood, essential, and leaves the next cycle's commitments intact. When the product ships, record the release and the observed behavior. Treat requests for archived files as potential fresh shaping input.
