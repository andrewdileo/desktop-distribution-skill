# Usage data standard

How an application may learn what people use it for, with their permission. Purpose: decide what to support and improve next. It is never for advertising, resale or identifying anyone.

## Never collected

State this list to users in plain words, and enforce it in code:

- IP addresses, or location derived from them. A server necessarily sees an address while receiving a request; it must not store, log or pass it on.
- Media sources: files, file names, paths, thumbnails, stream addresses, capture sources or audio, and anything derived from their content.
- Names, email addresses, account or licence details, computer names and usernames.
- Project files and project names.
- Hardware serial numbers, network addresses and device identifiers.

## May be collected, with the usage switch on

- App version, operating system family and version.
- Features used, as counts.
- External hardware by type: manufacturer, model, mode and quantity.
- For user-made or imported device profiles: manufacturer, model, mode and general capabilities. Do not send the file, or its author, description and revision text. Offer a separate **Submit this profile** action for someone who wants it supported.

Custom names are free text. Someone may name a device after a client or a place. Send a name automatically only if it matches a known product list; otherwise count it as "custom" and let the user choose to submit the name.

Never send the names people give to items inside a project, even when the item itself is counted.

Unknown hardware is often the most useful finding, yet a "generic" count does not say what it is. Offer an optional make and model field, separate from the item’s own name and chosen from a list where possible.

## Typed text needs its own switch

Console prompts, searches and notes can contain client names, places, email addresses and file paths. Automatic redaction misses some of these.

- Consider leaving this out of a first beta. Counting tools and outcomes answers most early questions.
- Keep a separate switch, off by default, with its own explanation.
- By default, record only what the prompt led to: the command or action type, and whether it succeeded, failed or was undone.
- Send prompt text only after the user has reviewed that text and can edit or remove any entry. Redact on the user’s computer first: emails, phone numbers, addresses, links, file paths, and names already used in the open project. This is a safeguard, not a guarantee, so the review stays.
- Store text apart from usage data, with no shared identifier and a shorter retention period, such as 90 days.
- If the app passes prompts to the user’s own AI account, say so separately. That happens whichever sharing switches are set.

## Collection design

- Send one summary per installation per month, not a live stream of events. Each summary counts as one installation, so averages work without tracking anyone.
- Use a random identifier that is replaced every month, only to discard duplicates. Never link it to a licence, payment, crash report or prompt.
- Tell users that because summaries cannot be traced to them, one already sent cannot be found and deleted later.
- Send over HTTPS to a server the team controls. Never put a database credential in the app.
- Accept a fixed schema with length limits. Reject unknown fields. Rate-limit without keeping addresses.
- Turn off request logging at the server, host, proxy and any analytics add-on. Some hosts log request headers, including the client address, by default.
- Sending must never delay, block or interrupt the app, or run during live or time-critical work. Drop the data if offline too long.
- Hide rare results in reports, for example anything from fewer than five installations; a one-off combination of hardware can point to one person.
- Set a retention period, delete on schedule, and restrict access. Thirteen months allows one year to be compared with the next.
- Keep the collection server small, with its code in its own private repository.
- Treat submitted data as untrusted and possibly false. Look at trends, not single entries.

Do not call the data "anonymous" without qualified review. "Not linked to you" is easier to support. Obtain privacy advice for the countries served before launch.

## Suggested wording

> **Help improve [App]?**
> Once a month, share which features and hardware you use, so we know what to support next.
> We never collect your IP address, media sources, project files or name. You can see exactly what is sent and turn this off at any time.
> **[Share usage]  [No thanks]**

Publish this wording only when tests show every statement in it is true.

## Evidence before release

- [ ] Network capture: nothing sent on first launch, after **No thanks**, or after switching off.
- [ ] The preview matches the bytes sent.
- [ ] Seed a test project with a fake name, email, path, media file and network address. None appears in any payload.
- [ ] Send a test request, then search the database and every log for the sender's address. It is absent.
- [ ] Unknown and oversized fields are rejected.
- [ ] The app behaves normally with the server down.
- [ ] The prompt, settings page, privacy notice and schema agree.
