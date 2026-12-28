# Compilation and deployment for offline desktop software

Use this guide when a team wants encrypted beta and stable releases, regular source updates and optional diagnostics. It supplements the [pre-release checklist](pre-release-checklist.md), [release guidance](release-guidance.md) and [usage data standard](usage-data.md). Treat every step as a proposed control until the final artifact passes its test.

## Choose the boundary first

| What needs protection | Recommended control | What remains visible |
|---|---|---|
| Development source | Private source repository, restricted builds and temporary workspaces | Authorized developers and builders can see source |
| Proprietary implementation | Compile sensitive logic into native modules, minimize exported interfaces and remove debug information from shipping copies | Machine instructions and observable behavior remain available to a local analyst |
| Unreleased installer files | Encrypt the complete signed installer before storing it, keep wrapping keys separately and authenticate downloads | Authorized recipients can retain the decrypted installer |
| Tampered installers and updates | Platform signing and independently verified update metadata | Signatures prove origin and integrity. They provide no secrecy |
| Secrets that must never reach clients | Keep them on a service under the operator’s control | Any operation requiring that service needs connectivity |

An offline computer must have access to executable instructions. No packer, encrypted archive, obfuscated name or legal notice can guarantee secrecy on a computer controlled by the recipient. Keep essential offline workflows local. Move only genuinely online work to a service.

## Repeatable build process

1. **Develop normally.** Preserve readable source, comments and tests. Review a clean commit and assign a unique version, channel and build ID. Pin the release tools, compiler, dependency locks and trusted build inputs. Reject dirty or mismatched revisions.
2. **Stage privately.** Use an isolated temporary workspace per platform. A separate packaging repository can hold tools, policies, tests and source pointers. Keep generated source, maps, installers, credentials and logs out of Git. Moving to this layout does not purge old history. Review access and backups separately.
3. **Compile and inspect.** Use a maintained native compiler for high-value first-party logic. Exercise dynamic imports, helper processes, plugins and file-based entry points. Give every shipped source file a documented purpose. Strip internal notes and debug data from staged copies only. Keep required license texts and third-party names. Retain private symbols and mapping files keyed to the build ID and executable hash.
4. **Test the protected app.** Compare behavior with the development build on fixed fixtures. Check offline launch, project compatibility, permission denial and crash recovery. Measure startup, memory and workload latency. Inspect the actual payload for source, sensitive strings, credentials, unsupported runtimes and unexpected architectures. Record exceptions.
5. **Sign and package.** Sign nested code before its container. Verify publisher, trust, timestamp and required platform policies. Complete notarization and stapling where required. Hash the final bytes after all changes. Keep test configurations and production signing mutually exclusive.
6. **Encrypt for delivery.** Follow the procedure below. Rehearse the authorized download from an isolated staging origin. Verify the recovered file is byte-identical to the signed input and passes platform trust checks.
7. **Rehearse installation.** On clean supported machines test refusal, offline agreement receipts, first launch, upgrade from the prior release, interruption, rollback and removal. Verify projects, licenses and data choices survive as promised. No installer should silently opt people in.
8. **Promote by approval.** Publish only approved artifacts. Maintain distinct beta and stable metadata. Promote the same verified bytes if the identity and channel rules permit. If anything changes, assign a new build ID and repeat verification. Keep the previous known-good release available for controlled recovery.

## Encrypting the actual installer

**Recommended for ordinary browser downloads.** Use a private object store with encryption at rest, an authenticated download service and HTTPS. For a separately encrypted object, run a trusted release job after signing. Encrypt the whole installer with a vetted authenticated file-encryption library, using a fresh data key per artifact. Wrap that key with a separately controlled key-management service. Store the ciphertext, wrapped key and format version. Keep the ability to unwrap out of the object store, client, repository and telemetry pipeline.

Bind product, channel, platform, architecture, version and build ID as authenticated metadata. Sign a manifest covering those fields, the plaintext and ciphertext lengths and digests, required OS, sequence and expiry. Limit the download service to approved objects. Authorize the requested release before unwrapping. Verify authenticated encryption and the complete file digest before handing off to the OS. Avoid public caches, long-lived bearer links and plaintext logs. Account for temporary storage, request limits, retry behavior and cost. A normal browser download produces a usable signed installer on disk.

**If the downloaded file must also remain encrypted**, use a separately signed, platform-native downloader and a standard encrypted package format. Deliver ciphertext plus signed metadata. Release the data key only after authorization. Store any persistent entitlement in the platform credential store. Decrypt into restricted staging, verify all bytes and platform signatures, then invoke normal installation. Clean staging on failure, restart and cancellation. Never execute partial output. Plan for a larger support burden, downloader updates and an offline handoff. A first offline install needs the authorized package and recovery material prepared in advance. An installed application can still be inspected. Avoid custom executable loaders.

For implementation context see [authenticated streaming encryption](https://developers.google.com/tink/streaming-aead) and [The Update Framework](https://theupdateframework.io/docs/overview/). Use reviewed libraries and supported formats. Plan key rotation and a rehearsal for restoring archived releases before retiring keys.

## Updates and diagnostics

- Verify signed release metadata before selecting an update. Reject unexpected channel, architecture, expired metadata, stale versions, invalid signatures, truncation or digest mismatch. A rejected download must leave the last working installation intact. Use a newly authorized recovery release for rollback and check data compatibility first.
- Keep activation, delivery, update checks, optional usage and crash reports separate. Offline launch and access to user data must work when analytics are disabled or unreachable. Never use analytics to release a decryption key, prove acceptance or enforce a license.
- Use a nonunique build ID common to everyone running the artifact and stable, allowlisted event codes. Resolve code locations privately with the matching symbols. Exclude keys, access links, account or machine identifiers, IP addresses, media sources, project content and free text from usage. Review service and proxy logging too.
- Start usage off. Preserve the choice across upgrades, preview the exact data, clear unsent usage on opt-out and request separate approval for reports. Test a new install, refusal, withdrawal, network failure and a seeded privacy fixture. Compare captured requests with the preview and inspect server logs for prohibited fields.

## Evidence to retain privately

Record platform and OS, source and tooling revisions, lockfile hashes, version, build ID, signing and notarization results, file hashes before and after encryption, key reference, installer and upgrade results, privacy checks, rollback owner and approval. Mark every applicable gate **pass**, **fail**, **blocked** or **not applicable**. Never place private keys, license codes, customer data or raw reports in the ledger.
