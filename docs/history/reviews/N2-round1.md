# MN2 review, round 1

PR: #313 at 13e647584f2b19c8709981a9fc1214aea554fd40
Verdict: APPROVED

## Findings

| # | Severity | file:line | Finding | Suggested fix |
| - | -------- | --------- | ------- | ------------- |
| 1 | minor | docs/releasing.md:393 | Future certificate-change sample still announces the first Developer ID release; nearby text says real notarization has never run, and ENGINEERING.md:76 still calls releases dev-signed. | Align remaining prose with N1/N2 evidence, preserving the unverified update/renewal caveat. Tracked in [#314](https://github.com/gargankit90/dictation-app/issues/314). |

## Checklist

1. Scope: OK. Acceptance criteria map to configuration, docs, release self-tests and the optional VM scenario; PR notes describe evidence and remaining work.
2. Correctness: OK. Configured identity failures stop; publish refuses overrides and no-notarize. Explicit dry signing runs can still create unnotarized artifacts, as documented, but cannot publish them through this script.
3. Security and privacy: OK. No new secret handling or telemetry. No owner credentials accessed and no actual release executed. Only the throwaway copy of release.sh was exercised by the stubbed self-test.
4. Architecture: OK; no crate or application architecture changes.
5. Rust and TypeScript practice: not applicable; shell/docs changes only.
6. Licences and reuse: OK; no dependencies or external code added.
7. Tests: OK. bash syntax checks pass for all changed shell scripts. scripts/test-release.sh passes after npm ci, using throwaway keys and stub security/codesign/notarytool/spctl/gh. No real signing, publishing or VM run performed by reviewer. VM evidence is described in PR notes and remains the tester's responsibility.
8. Git and PR: OK. No guard changes; milestone is the Lead-provided specification. PR notes identify the reviewed head, owner evidence, and open #259. Minor tracked above.

The notarized first-launch scenario is optional and absent from ALL_SCENARIOS; default runs and CI retain development/ad-hoc signing. Host input is only the supplied DMG (or documented default); it does not access owner signing credentials. Missing quarantine attributes mark the scenario failed, and unexpected Gatekeeper refusal prevents the required fresh ready log and process check. DMG assessment is diagnostic; app assessment must report Notarized Developer ID, codesign must verify, and launch must succeed. No claim here that real Developer ID updates preserve Keychain access: #259 remains open and needs two owner-built releases.

The full gate was not rerun by this reviewer; CI checks were pending when inspected. This review does not authorize a merge, which is outside this dispatch.
