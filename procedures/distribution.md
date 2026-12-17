# Distribution checks

The maintainer uses the approved [component inventory](components.md) before pushing a release tag, linking a download, or handing software to a recipient. Check each channel and artifact separately.

| Case | Release check |
| --- | --- |
| Source distribution | Preserve required notices and license text. Mark changes where required. Verify the archive contains the files and notices the review identifies. |
| Binary distribution | Verify notices accompany the delivered binary or are provided through a method the license permits. Supply corresponding source, build material, installation information or a written offer only where applicable and in the form the applicable terms require. A generic link to upstream is not evidence of matching source. |
| Integrated or linked components | Record how they interact and the obligations that follow. Escalate unresolved boundaries rather than assuming how a license applies. |
| Modified upstream | Record the upstream revision and local changes. Include the exact changes and other required material with corresponding source when the license requires it. |
| Incompatible or unknown terms | Block the release until the issue is resolved. Record how and verify the corrected build and inventory. |
| Attribution | Preserve required copyright, license and attribution text, including applicable notices, in the locations and form required for each delivery channel. |

Check as a recipient: open the release package and verify the notices and any required source links or source offer. Record the release, artifact hashes, reviewer, decision, and paths to the [archived evidence](artifacts.md). Do not copy an older release's notices forward without checking the contents of the new one.
