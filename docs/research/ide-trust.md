# What protects a local project when the IDE opens unfamiliar code?

12 December 2026 · [Research question](https://github.com/Jbmanllr/systheme/issues/39) for [Systheme’s optional local IDE](https://github.com/Jbmanllr/systheme/issues/36)

**Recommendation for comparison.** Let the creator inspect selected source as text and try a detached edit before granting access to the working tree or running project code. Give the local application a way to identify a Card, never a way to authorize a file operation. A full workbench costs more to secure because extensions, language tools, terminals and preview servers can each perform work outside the visible editor.

This is a documentation review. The controls and checks below are proposals. No project, process, browser session or service was tested. The threat model includes an unfamiliar project, a mistaken grant, unrelated web pages and untrusted preview content. It assumes a trustworthy OS, browser and installed permission handler. A compromised user account or unrestricted native tool can defeat those assumptions.

## The clipped Card in Cove

If Home is already running, its code has already executed. Selecting a Card can suggest its caller. Check that suggestion against the creator’s chosen project and current file version before showing source. A [theme change](https://github.com/Jbmanllr/systheme/issues/13#issuecomment-7652166429) updates CSS tokens on the same components. A [contextual preview](https://github.com/Jbmanllr/systheme/issues/12#issuecomment-7652028865) shows relevant examples. Neither action needs a new build or a terminal.

For an unfamiliar folder, start with plain text and no live application. Show the proposed changes to the caller and shared component together. [Vite watches files and can refresh the page on changes](https://vite.dev/config/server-options#server-watch). Writing TSX into a watched project can activate code even if the IDE never launches a process. Keep drafts outside watched roots, disclose that consequence before applying a diff and treat structural edits as potentially disruptive to mounted state. An existing server started elsewhere remains outside the add-on’s control.

## Which part holds authority?

- **Browser editor.** [Chrome’s file picker](https://developer.chrome.com/docs/capabilities/web-apis/file-system-access) requires a user gesture in a secure context. A handle can have read or read/write access. [Grants can persist](https://developer.chrome.com/blog/persistent-permissions-for-the-file-system-access-api). Check permission again on use and keep handles out of project pages. [VS Code for the Web](https://code.visualstudio.com/docs/remote/vscode-web) illustrates local file editing in supported browsers and the limits of that model for a native terminal, tests and debugging. Offer a limited view when the needed APIs are absent.
- **Browser plus local companion.** A separate program can perform native operations with its own OS rights. Browser file grants do not restrict it. [Chrome native messaging](https://developer.chrome.com/docs/extensions/develop/concepts/native-messaging) identifies an allowed extension, which still has to check who sent a request and what it permits. A loopback service instead needs an authenticated connection and a check for every privileged action. Either option adds installation, update and shutdown responsibilities.
- **Handoff to an existing IDE.** Transfer only the confirmed project and location after a user action. The receiving IDE applies its own policy. [VS Code Restricted Mode](https://code.visualstudio.com/docs/editing/workspaces/workspace-trust) limits automatic execution in unfamiliar workspaces. Systheme cannot promise to revoke work the user starts independently there.

**Tabletop check.** With a read grant for Cove, show the selected caller. A second project, the preview and an expired session all receive zero file contents. Editing the detached copy changes neither project. Declining a handoff starts nothing.

## Boundaries to verify before enabling the full IDE

### 1. Authorize the local session

[Fetch CORS](https://fetch.spec.whatwg.org/#http-cors-protocol) governs cross-origin response sharing. Some requests can still reach a server. [WebSocket origins](https://www.rfc-editor.org/rfc/rfc6455.html#section-10.2) offer a browser check that a native client can imitate. [Cookies ignore port boundaries](https://www.rfc-editor.org/rfc/rfc6265.html#section-8.5).

For a companion, bind only to loopback. Have a trusted local launcher approve a fresh pairing for a named project and short-lived session. Keep credentials away from URLs, project code and logs. Verify the destination host, the exact editor origin where required and the session on both HTTP and WebSocket paths. Reject missing or opaque origins on privileged browser mutations and socket upgrades. Require a [CSRF defense](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) for mutations and [authorize each socket action](https://cheatsheetseries.owasp.org/cheatsheets/WebSocket_Security_Cheat_Sheet.html). Keep the privileged editor out of project-controlled frames.

**Check.** In a paper access matrix, vary host, origin, session, project and operation one at a time for file reads, saves and terminal requests. Only matching grants pass, including after reconnect. A read session cannot start a terminal over an already accepted channel.

### 2. Confine every file operation

A path checked before opening can change underfoot. [Go’s rooted file operations](https://go.dev/blog/osroot) illustrate protection against escaping through links and rename races. [Their limits](https://pkg.go.dev/os#Root) include mounts and special files. Require equivalent containment at the actual operation on each supported OS. Reject unsupported links, hard links to shared data, mounts and special files or use a vetted copy. Apply the same rules to search, indexing, watches, source maps, downloads, renames and both ends of a refactor. Exclude credentials and repository metadata from routine access. A selected root can contain secrets.

**Check.** Model two roots, a linked entry, an excluded file and a two-file rename. No refused item appears in search, diagnostics or diffs. Reject the entire proposal if any destination falls outside its grant or the saved base changed. Retain the draft. A disk comparison cannot detect a second editor’s unsaved buffer. Mark its state unknown without explicit synchronization.

### 3. Keep inspection inert

[Git warns about configuration and hooks](https://git-scm.com/docs/git#_security) in a supplied repository. [Vite loads project configuration](https://vite.dev/config/). [TypeScript supports editor plugins](https://www.typescriptlang.org/tsconfig/plugins.html), and a [language server can request edits](https://github.com/microsoft/language-server-protocol/blob/gh-pages/_specifications/lsp/3.17/workspace/applyEdit.md). Start with a built-in text diff and bounded parsing. Gate project binaries, configuration evaluation, plugins, installers, Git, formatters and tasks separately from reading. Restrict diagnostics to granted inputs. Treat every suggested edit as a proposal subject to file and version checks.

[VS Code web extensions](https://code.visualstudio.com/api/extension-guides/web-extensions) run in a worker and cannot spawn executables directly, but can use network and editor APIs. [Native extensions](https://code.visualstudio.com/docs/configure/extensions/extension-runtime-security) can share the editor’s privileges. Require explicit approval of the extension, dependencies, version and rights. Omit unconfined extensions from restricted sessions.

**Check.** Give an inert fixture a task label, plugin declaration and extension recommendation. Opening, searching and drafting trigger zero project commands, dependency fetches, external requests or workspace writes. A mock language service proposing an edit to another root gets a denial. Diagnostics from an older draft cannot replace current results.

### 4. Separate execution, debugging and shell access

[Node permissions](https://nodejs.org/api/permissions.html) explicitly assume trusted code. [Child processes](https://nodejs.org/api/child_process.html) can inherit the environment. A [debugger](https://nodejs.org/learn/getting-started/debugging) can execute code with the target’s authority. A test script can itself launch a shell, so withholding the terminal button cannot confine it.

For approved runs, show the exact task, inputs and effective rights. Prefer a disposable OS-isolated copy, bounded resources, scratch writes, a clean environment and no network by default. Keep host credentials, user configuration, agents, daemon sockets and other projects outside. Grant any dependency fetch separately. [Docker’s isolated network](https://docs.docker.com/engine/network/drivers/none/) illustrates one control. [Writable mounts](https://docs.docker.com/engine/storage/bind-mounts/) and [daemon access](https://docs.docker.com/engine/security/) can still expose the host. Require separate approval for debugger attachment and interactive shell access. If containment is unavailable, keep unfamiliar projects inert.

**Check.** Compare paper manifests for a test, debugger and shell. A test approval permits only the reviewed task in its assigned environment. A changed command with the same label requires review. No manifest exposes a synthetic credential marker, host socket, sibling project or external destination. No process starts in this exercise.

### 5. Treat the preview as project code

Serve a development preview on a separate, session-specific origin with its own restricted access. Keep the editor’s cookies and capabilities out. [Frame sandboxing](https://html.spec.whatwg.org/multipage/iframe-embed-object.html#attr-iframe-sandbox) limits selected browser actions. [CSP](https://www.w3.org/TR/CSP3/) can restrict embedding and network destinations. Neither confines the server process. Restrict browser traffic separately from process traffic. Use synthetic data. [Vite can expose client environment values](https://vite.dev/guide/env-and-mode) and [serves the public directory without its sensitive-file filter](https://vite.dev/config/server-options#server-fs-deny).

For a known preview origin, validate the sending window, exact origin, current document and message format as part of the [messaging contract](https://html.spec.whatwg.org/multipage/web-messaging.html#security-4). Treat component references as hints. An opaque origin cannot identify a trusted sender. Render errors, filenames and output as text.

**Check.** A fixture preview reports a Card selection, then navigates away. Only the expected selection can update the inspector. No preview message grants file, task or shell access. A second session cannot read preview assets. Record which features fail under isolation instead of silently relaxing it.

### 6. Install, update and remove the add-on

[Registry signatures](https://docs.npmjs.com/cli/v11/commands/npm-audit/) help check package integrity. [Provenance](https://docs.npmjs.com/generating-provenance-statements/) links a build to source without proving safety. [Suppressing install scripts](https://docs.npmjs.com/cli/v11/commands/npm-ci/) still permits explicit tasks. Verify the chosen channel, publisher, artifact and dependencies before activation. Keep installation independent of the open project. Require fresh approval for added rights. [The Update Framework](https://theupdateframework.github.io/specification/latest/) documents checks for stale or rolled-back update metadata. A custom updater would need its own equivalent policy.

On disable, invalidate the project grant first. Cancel queued operations, close channels, stop owned process trees and watchers, retire preview access and clear private caches. [Killing a parent can leave descendants](https://nodejs.org/api/child_process.html#subprocesskillsignal). Drop stored handles and show any browser permission the creator must separately revoke. Preserve project files. Revocation cannot recall earlier copies or undo completed writes. Keep a bounded local [event log](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) of time, opaque project reference, action, decision and reason. Exclude source, paths, command arguments, output, credentials and session tokens.

**Check.** A mismatched or revoked package stays inactive. Model disabling Cove during a queued save and pending test. The next operation fails, owned workers stop and a fresh install cannot reuse the old session. A synthetic marker never appears in logs. The add-on absent or idle leaves no project listeners or IDE work on theme gestures. With it active, repeat three changes and check the [shared paths](https://github.com/Jbmanllr/systheme/issues/41). In every case the public build contains zero IDE assets, metadata or editing endpoints.

## Published failures that inform these checks

These are fixes for individual advisories. Recheck the exact selected versions, transitive packages and settings before any trial.

- **Eclipse Theia.** The [browser terminal advisory](https://github.com/eclipse-theia/theia/security/advisories/GHSA-78g8-vm3p-97c6) lists 1.73.0 as patched. The later [HTTP file write advisory](https://github.com/eclipse-theia/theia/security/advisories/GHSA-62f6-wcvg-54h3) lists 1.74.0. Test file and socket authorization independently.
- **Vite.** A [cross-origin access advisory](https://github.com/vitejs/vite/security/advisories/GHSA-vg6x-rcgg-rjx6) affected local development. A later [WebSocket file access advisory](https://github.com/vitejs/vite/security/advisories/GHSA-p9ff-h696-f583) lists fixes in 6.4.2, 7.3.2 and 8.0.5. Apply the same file policy across transports.
- **VS Code.** The [Markdown preview](https://github.com/microsoft/vscode/security/advisories/GHSA-r9cv-jv78-67q5) and [terminal suggestions](https://github.com/microsoft/vscode/security/advisories/GHSA-x468-fqwv-r2vp) advisories list 1.149.1 as patched. The preview issue included Restricted Mode. Treat derived UI and terminal output as untrusted.
- **pnpm.** The [global virtual store advisory](https://github.com/pnpm/pnpm/security/advisories/GHSA-jg5c-8mvg-5wph) lists 12.10.0 as patched for affected v12 installations with that store enabled. Include the installer itself when evaluating file confinement.

**Still open.** Which browsers and OS combinations can enforce these checks? Which tasks need network access, project plugins or an interactive shell? Can the creator recognize a watched save and recover a competing edit? The answers require an owner decision and an authorized isolated trial. No latency, containment or recovery result has been measured.
