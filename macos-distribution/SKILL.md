---
name: macos-distribution
description: Plan, build, audit, and verify macOS desktop app releases, including packaging, signing, notarization, release checks and binary protection.
---

# macOS Distribution

## Choose the work

When invoked without a specific task, inspect the project and offer a context-aware menu. Recommend two or three next actions with reasons grounded in evidence, then wait for the user to choose. Include readiness assessment, release build, release checks, binary protection, signing and distribution review, and release planning. Allow a custom choice. If the task is clear, start directly.

At consequential decisions, present two or three feasible choices when practical, recommend one with its tradeoffs, and accept a custom answer. Ask only for decisions not already established by the project or user. Continue independent authorized work while waiting. A default selection or elapsed time is not an answer. Record material decisions and outstanding questions. Avoid asking about routine implementation details.

## Shared release process

Inspect the actual stack, source revision, target architecture, release channel, build dependencies, packaging configuration and candidate artifacts. Execute the selected task and fix issues within its authorized scope. Record commands, test environment, results, source revision, final artifact hashes, limitations and evidence. Mark applicable gates pass, fail, blocked or not applicable with reasons. Missing hardware, credentials, artifact or platform is blocked or unverified. Recheck affected gates after changes and verify the final signed and packaged artifact. Distinguish repeatable builds from byte-identical builds when signatures or timestamps vary.

Define the protection threat model and compare applicable compilation, obfuscation and integrity approaches for compatibility, licensing, performance and support. Let the user decide material tradeoffs. Inspect and test the protected artifact, retain matching private debug information and describe remaining exposure. Never embed credentials in the client or promise that client-side protection guarantees secrecy.

Before the first build for anyone outside the team, strip comments, docstrings and internal notes from the generated copy only, using a parser for each language. Keep them in the development source, keep required third-party notices, and preserve line numbers or a private mapping. Prove the stripped copy parses to the same program and passes its tests, then scan the package for internal names, paths and documents.

Review dependency inventory, licenses, notices, secret and vulnerability scans, update authenticity, data migration, backup and rollback as applicable. Test clean installation, first launch, core workflows, offline use, upgrade, recovery and removal on supported configurations where available. Keep user data safe. Report unperformed checks and blockers. A successful build alone does not establish release readiness. Publishing and other external actions require the user's authorization.

Obtain signing identities before inviting beta users, sign in a protected pipeline, and change nothing after signing. Ask before sending any crash report, build it from an allowlist, and remove usernames, paths, media names and network addresses. Keep usage sharing opt-in, separate from crash reports, and never collect IP addresses or media sources. Publish a privacy policy covering the app and its website before collecting anything.

Compile protected modules on a Mac for each architecture; machine code from Windows cannot be reused. Inspect the actual DMG: it may contain an interactive installer or distribute an app directly. Where the product requires agreement or a separate acknowledgment, present it in the installer or an appropriate first-use flow, before use and never during live work. Keep any privacy choice separate. If acceptance records are required, design and test offline recording, failure handling, retention and any disclosed central collection; a local receipt alone does not establish the person's identity.

## macOS verification

Identify the channel, supported macOS versions and Intel or Apple silicon targets. Use a suitable macOS build environment. Inspect the exported app bundle, resources, architecture slices, nested libraries, frameworks, helpers, plugins and dynamic library paths. Verify the applicable signing identity and nested signatures, entitlements and Hardened Runtime. For direct distribution, assess notarization requirements, submit the final signed artifact when authorized, inspect results, staple where supported, and verify the final downloadable artifact with Apple tools. Confirm Gatekeeper behavior on a clean Mac with quarantine intact. Test claimed architectures and any supported translation mode separately. Verify permissions, Retina scaling, upgrade and removal, and preserve user projects. Do not treat project settings or a local debug launch as proof of distribution readiness. Use current Apple documentation for channel-specific requirements.
