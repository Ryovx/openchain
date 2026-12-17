# Distribution checks

Run these checks on the exact material being offered, not just the repository checkout. A release distributed as a source archive, installer and binary is three delivery paths, even if all three use the same version number.

| Case | Before release |
| --- | --- |
| Source distribution | Preserve required license and attribution text. Mark modifications where required. Verify the archive and the revision it represents. |
| Binary distribution | Verify the package, accompanying notices, and any matching corresponding source, build material or permitted source offer required by the terms. Do not assume an upstream source link matches a patched build. |
| Integration and linking | Record the actual integration and check whether it creates extra requirements for the affected distribution. Escalate unresolved boundaries. |
| Modified upstream material | Record the exact upstream base and the Ryovx changes. Include the required change notices and matching source material where the terms require them. |
| Incompatible or unknown terms | Do not ship the combination. Record the change or permission that resolves the issue and verify the revised release. |
| Attribution | Retain the required copyright, license and notice content where recipients will actually receive or find it, as the relevant terms require. |

## Check as a recipient

Download or unpack the candidate through the intended release path. Compare its contents with the approved [component inventory](components.md), and check that required materials accompany it or can be obtained by the method the license permits. For an installer, check which files are fetched and which are left on disk. If a released artifact is addressed by a fixed URL and digest, keep that original pair intact and qualify a corrected artifact and matching installer together.

Record the delivery channel, artifact hashes, checked materials, reviewer and approval decision in the [release archive](artifacts.md). If a gap appears after release, use [non-compliance and remediation](non-compliance.md). [Return to the repository guide](../README.md).
