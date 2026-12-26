# Pre-release checklist

Product-neutral gates to apply before a desktop build leaves the team. Use those that fit the project. Mark each pass, fail, blocked or not applicable, with evidence from the candidate itself.

## 1. Strip comments and internal notes

Do this for the first build given to anyone outside the team, and for every one after it. During development, keep comments in the source: people and coding agents rely on them.

- [ ] Strip only generated copies (the export or packaging staging folder). Never edit or commit stripped files back to the development repository.
- [ ] Remove comments from every shipped text format: scripts, styles, markup, templates and configuration. Remove docstrings and developer notes that survive compilation. Python bytecode keeps docstrings, for example.
- [ ] Use a real parser or tokenizer for each language. Text matching breaks strings, URLs, regular expressions and template literals.
- [ ] Keep what must stay: third-party copyright and licence notices, licence headers in vendored files, and comments that tools or the runtime read, such as encoding lines and conditional directives.
- [ ] Check for code that reads its own docstrings, comments or source files, and for assertions doing real work. Optimization flags that drop docstrings can also drop assertions.
- [ ] Prove equivalence: compare the parsed program before and after, ignoring comments and docstrings, then run the test suite and launch the app from the stripped copy.
- [ ] Preserve line numbers, or keep a private mapping, so crash reports still lead to the right source line.
- [ ] Scan the final package for leftovers: internal document names, developer paths, names and email addresses, ticket links, TODO notes, agent instructions, source maps and co-author lines. Fail the build on a match.
- [ ] Record that stripping removes explanations, not logic. Decide separately whether minifying, bundling or native compilation is worth its cost.

## 2. Separate shared from internal documentation

- [ ] Label every document as shareable or internal, and keep an index that says which is which.
- [ ] Make shared text say what the product does and how to use it, not how it is built. Include README files, in-app help, error messages, tool descriptions given to AI clients, and notes written into exported folders.
- [ ] Check automatically that shared documents contain no file names, internal formats, algorithms or addresses, and that internal documents are not in the package.
- [ ] Retire or update old guides and screenshots. A guide that contradicts the build is a release defect.
- [ ] Check the visibility of every repository, site and wiki that holds planning material.

## 3. Check the package is complete

- [ ] Build from an allowlist. Include files that no import names: helper scripts started as separate processes, templates and data read by path.
- [ ] Test the exported or packaged copy itself. A development checkout hides missing files.
- [ ] Exclude developer consoles, component galleries, test tools and key-issuing tools, and confirm they are absent from the result.
- [ ] Exercise features that start helper processes or use optional runtimes on a clean machine.

## 4. Version and build evidence

- [ ] Use semantic versions with honest pre-release labels such as `-beta.1`. Show the same version in the app, package, release notes and bug reports.
- [ ] Know what a tag or push triggers before creating it. It may start paid builds or publish files.
- [ ] Treat a continuous integration job that never started, was skipped or was blocked by billing as not run, never as a pass. Record which platforms went unchecked.
- [ ] Budget build minutes. Some hosted platforms cost more than others, so decide which jobs run on every push and which run on request.

## 5. Publish only supportable compatibility claims

- [ ] Take minimum versions from vendor documentation for the exact pinned dependencies; the strictest one wins. Confirm them against the shipped binaries.
- [ ] Label each requirement documented, simulated, measured on hardware, or unknown. Publish only documented or measured ones.
- [ ] Keep the website, package metadata and release notes in agreement.
- [ ] Below the minimum, show a readable message rather than a silent failure or raw error.

## 6. Test refusals and failure behaviour

- [ ] For each safety or security claim, write the test that tries to break it. Check that a refusal changes nothing: a failed reconnect must not stop work already running.
- [ ] Fail to the safe state when a value is missing, invalid or not a number, especially when it drives hardware. Test clamping code with NaN and infinity.
- [ ] Keep one faulty device, file or packet from stopping the others, and keep its error visible.
- [ ] Use one shared validation rule wherever the same value is accepted, including the interface, engine and file loader.
- [ ] Give long work a visible cancel. Stop every helper process it started, and discard late results.
- [ ] Refuse malformed or newer files with a clear message, and leave the original file unchanged.
- [ ] Test on representative real projects before tightening file validation.

## 7. Local servers, credentials and AI access

- [ ] Bind local servers to the loopback address, require a per-launch key, and match Host and Origin exactly. Prefix matching accepts lookalike domains.
- [ ] Pass keys to helper programs through the environment or a protected file, never on the command line.
- [ ] Limit AI tools to user-level actions, make edits undoable, and exclude file access, device selection and physical output unless deliberately approved.
- [ ] Tell users what leaves the computer, who receives it and whether it can cost money.

## 8. Licence enforcement

- [ ] Prefer offline verification with a public key. Never ship the signing key or issuing tool.
- [ ] Treat malformed keys as invalid without crashing, and check the type of every field, including signed ones.
- [ ] Never let licence state interrupt running work, block opening, saving or exporting a user's files, or disable a safety control.
- [ ] Rebuild the third-party notice list from the actual package for each release, including components added since the last one.

## 9. Worldwide readiness

- [ ] State the supported interface languages. Before translating, move text into a string table and allow for longer text and other scripts.
- [ ] Use plain, consistent terms for readers whose first language differs.
- [ ] Test comma decimals, other date formats and keyboard layouts. Keep saved files independent of locale.
- [ ] Test accented and non-Latin user names, redirected or synced folders, network drives and long paths.
- [ ] Confirm settings survive restart and upgrade, and that uninstall keeps or removes them as documented.
- [ ] Test without a usable GPU, in a virtual machine and over remote desktop. Explain unavailable features.
- [ ] Prevent or warn about a second running copy when two could compete for a device or file.
- [ ] Set targets for download size, installed size and accessibility, and record results.
- [ ] Before collecting diagnostics or charging, review privacy law, tax, sanctions and export requirements for the chosen countries with qualified advice.

## 10. Signing in place before the first beta

- [ ] Obtain signing identities before inviting beta users. Allow several business days for identity validation.
- [ ] Apply in the legal name of the publishing organization, on each platform, and record who holds the accounts.
- [ ] Settle the final program name, description and icon first. Remove words such as "preview" or "development" left from internal builds, then keep names steady.
- [ ] Sign and timestamp every beta build, and notarize macOS builds distributed directly. Unsigned builds earn no reputation that carries forward.
- [ ] Sign from the inside out: the app and its own helper programs first, then the installer or bundle. On macOS, use the hardened runtime, staple the notarization ticket and test on a clean Mac.
- [ ] Use one consistent publisher identity across releases. Changing it can cost the reputation already earned.
- [ ] Do not buy an extended validation certificate just to avoid SmartScreen; it no longer bypasses the warning. Check current Microsoft guidance.
- [ ] Tell beta users that Windows may warn on first download, and which publisher name to look for.
- [ ] Sign in the release pipeline, not by hand, and modify nothing after signing.
- [ ] Limit signing to release tags or another protected trigger. Keep credentials in the pipeline’s secret store, never in the repository or build log.
- [ ] Decide which processor architectures are covered before publishing requirements, and say plainly which are not.

## 11. Crash reports and problem reports

- [ ] Offer **Report a Problem** with a short form, a preview of everything attached, and a report ID on submission.
- [ ] After a crash, ask on the next launch before sending. Nothing is sent without a yes.
- [ ] Record hard crashes in native code as well as ordinary errors. A normal error log misses them.
- [ ] Never show the prompt while the app is doing live or time-critical work.
- [ ] Build the report from an allowlist of fields. Do not attach the whole log.
- [ ] Keep this choice separate from usage sharing. Neither switches on the other.
- [ ] Remove usernames, file paths, media names, network addresses and project contents before sending. Check stack traces and memory dumps, which can carry all of these.
- [ ] Read through real logs for less obvious leaks: device and display names, where recovery copies were saved, and records of AI assistant activity.
- [ ] Offer **Save report to file** for computers that are offline. An invited beta can start with saved reports sent by hand, before automatic sending exists.
- [ ] Turn off IP address storage at the crash service, and remove location derived from it.
- [ ] Make contact details optional and use them only to reply.

## 12. Opt-in usage data

Offer this in every application. Follow the [usage data standard](usage-data.md).

- [ ] Off by default. Ask with equal **Share** and **No thanks** choices, never a pre-ticked box, and lose no features on refusal.
- [ ] Separate switches for product usage and for anything users type, such as console prompts.
- [ ] For a first beta, prefer not to collect typed text at all. Count which tools were used and whether they worked.
- [ ] Check that the data can answer the question being asked. If unsupported hardware appears only as "generic" or "other", add an optional make and model field chosen from a list.
- [ ] State in the prompt, settings and privacy notice what is collected and what is never collected, including IP addresses and media sources.
- [ ] Let users see the exact data before it is sent, and turn sharing off at any time.
- [ ] Accept only listed fields, in the app and again on the server.
- [ ] Prove by test that nothing is sent before consent or after opting out, and that no IP address reaches a database or log.

## 13. One privacy policy for the app and its website

- [ ] Publish a single policy covering both, at a stable address. Link it from the site footer, checkout, installer, the app's About and Settings screens, and every consent prompt. Make the text readable in the app without a connection.
- [ ] Choose the host, analytics, forms and payment company before writing the website section, because each collects its own data.
- [ ] Give the app and the website separate, clearly headed sections. They collect different things, and a promise about one must not be read as covering the other.
- [ ] In the app section, name each kind of data, its purpose, whether it is optional, how long it is kept, and what is never collected.
- [ ] Say how typed text is scrubbed, that scrubbing can miss things, and that the user reviews it before it is sent.
- [ ] In the website section, cover hosting logs, analytics, cookies, forms and downloads. Check what the host records before promising that IP addresses are not stored.
- [ ] Name the outside companies involved, such as payment, crash reporting, hosting and AI providers, and link their policies. Explain when the user's own AI account receives their prompts.
- [ ] Give a contact, an effective date, how to make a privacy request, and how changes are announced. Ask again before collecting anything new.
- [ ] Compare the policy with the running app and site before each release. Obtain qualified review before publishing.

## 14. Order of work for a first beta

Start by listing what the app has now and what is missing for builds, signing, crash records, usage data and privacy. Then work in this order, adjusting it to the project:

1. Apply for signing identities, since validation takes the longest.
2. Clean the log, record hard crashes and add **Save report to file**.
3. Add the installer, signing and notarization to the build pipeline.
4. Publish the reviewed privacy policy.
5. Invite the first beta users. They can send saved reports by hand.
6. Add in-app report sending, then the usage switch and its server.

- [ ] Record each open decision with its owner and recommendation. Do not let a default stand in for the owner’s choice.
