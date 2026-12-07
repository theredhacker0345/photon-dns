# Pocket Relay

![Pocket Relay launcher icon](docs/assets/pocket-relay-icon.png)

> **Turn a dedicated Android phone into a private, owner-operated AI relay.** Pocket Relay embeds a pinned CPython/Hermes runtime, a Kotlin foreground supervisor, and a mobile control plane on the phone itself. There is no Pocket Relay-operated cloud relay, visible Termux workflow, general Android terminal, or public multi-user control plane.

| Project | Current state |
|---|---|
| **Source** | [GitLab: `theredhacker0345/pocket-relay`](https://gitlab.com/theredhacker0345/pocket-relay) |
| **Application license** | [GPL-3.0-only](LICENSE) |
| **Package identifier** | `com.app.pockethermes` |
| **Platform** | Android 7.0+; ARM64 device host target |
| **Embedded runtime** | CPython 3.11 · Hermes Agent 0.20.1 pinned and vendored |
| **F-Droid status** | Version 1.0.0 (version code 1) is published on [F-Droid](https://f-droid.org/packages/com.app.pockethermes/): added 2026-11-17 and built by F-Droid from public commit `2a328d4`. Owner physical-device acceptance remains an external gate. |

Pocket Relay is for a person who wants to dedicate an Android phone to a long-running personal agent while keeping the control plane on that phone. It is not a rooting tool, a Linux distribution, a general-purpose Android automation framework, a device-wide sandbox, or a promise that Android/OEM background policies can be bypassed.

> **Read the complete operational manual:** [Markdown guide](docs/Pocket_Relay_User_Guide.md) · [PDF guide](docs/Pocket_Relay_User_Guide.pdf).

## Contents

| Start and operate | Understand limits and security | Build and contribute |
|---|---|---|
| [Capabilities](#capabilities) · [Quick start](#quick-start) · [Telegram conversations and routing](#telegram-conversations-and-routing) · [Daily operation](#daily-operation) | [Security and privacy](#security-and-privacy) · [Agent authority](#what-the-agent-can-and-cannot-do) · [Backup and restore](#encrypted-backup-and-restore) | [Development](#development) · [F-Droid](#f-droid-and-release-status) · [Contributing](#contributing) |

## Capabilities

Pocket Relay is a mobile control plane and an Android-hosted runtime. The owner configures a private Telegram gateway and model provider, reviews resource policy, then starts a persistent Android foreground service that hosts the embedded Python worker. The application deliberately separates what is **implemented in the source/package** from what must be tested with the owner’s real phone, network, Telegram bot, and model account.

| Area | What Pocket Relay provides |
|---|---|
| **24/7 Android hosting** | A non-exported Kotlin foreground supervisor, persistent Android notification, charging/storage readiness checks, bounded recovery, opt-in boot recovery, and app-private CPython 3.11 worker lifecycle. Android foreground work is visible by design because the operating system constrains background execution.[1] |
| **Private Telegram gateway** | One configured private owner chat, protected bot token, group/unrecognized-chat rejection, direct/HTTP/SOCKS5 Telegram routing, native `getMe` checks, and measured route latency. |
| **Model providers** | Presets for OpenAI, OpenRouter, Groq, Mistral AI, Kilo Code, Ollama, LM Studio, and custom OpenAI-compatible services; protected credentials; model discovery; catalog search; favorites; connection latency/authentication feedback. |
| **Shared owner context** | The local Agent Console and authenticated Telegram owner chat share one canonical Hermes owner session and a bounded owner-visible conversation ledger. |
| **Tasks and automations** | Immediate owner requests, durable queued work, validated five-field cron schedules, run state/history, retries, and owner delivery boundaries. |
| **Resource guardrails** | Native CPU, process-RAM, workspace, storage, and charging telemetry; configurable limits and warnings; hardware-aware recommended values; and a volatile 30-sample dashboard history. |
| **Remote MCP** | Owner-added public HTTPS Streamable HTTP endpoints with optional protected bearer tokens, reviewed manifests, short grants, and explicitly owner-triggered calls. |
| **Skills** | Capability-free, source-hashed QuickJS JSON transformations; first-party gallery; AI drafting; public GitHub import; review, approval, isolated execution, export, and deletion. |
| **Encrypted backups** | Owner-triggered `.prbackup.neuron` exports using a strict non-secret allow-list, password protection, preview-first restore, and final confirmation. |
| **Owner controls** | Five themes including OLED Black, Android-local notification master toggle and test, backup reminders, creator/project links, changelog access, and issue reporting. |

## Complete feature guide

The following guide explains the app’s full owner-facing feature set. It describes **what Pocket Relay does on the phone**, how its control surfaces relate to one another, and the deliberate safety limits that remain in force. The [User Guide](docs/Pocket_Relay_User_Guide.md) provides the matching step-by-step operating manual; this section is the repository’s complete capability map.

### 1. Dedicated-phone host and Dashboard

Pocket Relay turns one Android phone into the host for an embedded CPython 3.11 and Hermes Agent 0.20.1 worker. Starting the host launches a **non-exported Android foreground supervisor**, so Android shows a persistent notification while long-running work is active. This is an intentionally visible host service, not a hidden background process; foreground services are Android’s supported model for user-important, long-lived work.[1]

The Dashboard is the daily control surface. It shows the host state—stopped, starting, running, or policy-blocked—together with charging readiness, free-storage readiness, native CPU and process-RAM measurements, private-workspace usage, the selected policy, Telegram-route state, and the last successful encrypted-backup time. The resource chart retains the latest 30 **in-memory** samples only; it is not persistent analytics. When Android cannot provide a reading, Pocket Relay reports it as unavailable rather than inventing a value.

| Dashboard and host control | What the owner can do | Important boundary |
|---|---|---|
| **Start, stop, and recovery** | Start or stop the foreground host, review a policy block, and opt into bounded recovery or boot recovery where supported. | OEM battery management and a real device’s reboot/Keystore behavior still require physical-device acceptance testing. |
| **Readiness** | Review charging, battery, storage reserve, workspace, CPU, and RAM status before relying on continuous operation. | These are guardrails for Pocket Relay’s process and app-private workspace, not device-wide cgroups or controls over other apps. |
| **Recommended limits** | Fill conservative editable CPU, RAM, workspace, warning, and storage values based on reported phone hardware. | The owner reviews and saves the proposed values; no invisible performance policy is imposed. |
| **Safety response** | Configure warnings and safe host stops for sustained policy breaches. | Android’s own memory manager remains authoritative; the app cannot override system scheduling. |

### 2. Setup, provider connections, models, and Favorites

The guided setup keeps configuration in four validated stages: give the host phone a name and inspect readiness; configure one Telegram owner chat and route; choose a model provider and model; then define the runtime policy. The native supervisor does not receive the configuration until the inputs are normalized. API keys, Telegram tokens, proxy passwords, and MCP bearer tokens follow Android’s protected secret path; public labels and endpoint metadata can be displayed locally without revealing the secret material.

Pocket Relay supports OpenAI, OpenRouter, Groq, Mistral AI, Kilo Code, Custom OpenAI-compatible services, **Ollama**, and **LM Studio**. You can keep multiple provider connections, choose the active one, test its authentication and latency before saving it, refresh its model catalogue, search and filter the returned models, and bookmark models in the Favorites view. Hosted and custom endpoints must use HTTPS. Ollama and LM Studio are the intentionally narrow exception: plain HTTP is accepted only for a numeric private-LAN address, with optional authentication. The direct **Add Ollama** and **Add LM Studio** controls in Settings open those local-provider presets without requiring owners to search the broader provider picker.

### 3. Telegram gateway, Agent Console, and one owner conversation

Pocket Relay is a one-owner host. The Telegram setup accepts one positive private chat ID, rejects groups and unrecognized senders, protects the bot token, and measures a native `getMe` route check in milliseconds. Telegram can use **Direct**, **HTTP proxy**, or **SOCKS5 proxy** routing. The chosen proxy applies only to Telegram Bot API traffic: it does not redirect model-provider traffic, remote MCP requests, telemetry, or unrelated app networking. Route diagnostics redact protected proxy material and prove present reachability only—not a proxy’s future reliability or privacy.

The on-phone Agent Console and the authenticated Telegram owner chat share the same canonical Hermes owner session rather than creating disconnected conversations. Pocket Relay keeps a bounded, owner-visible 100-entry app-private ledger so you can see the recent cross-surface context. **Reset conversation** clears that displayed ledger and begins a new Hermes context. Console-originated replies are mirrored once to the owner chat; replies originating in Telegram remain on Telegram, preventing duplicate delivery.

### 4. Immediate work, automations, and resource policy

Use the Agent Console for an immediate owner request. Use Automations for durable, owner-configured scheduled work: each schedule validates a five-field cron expression, has a visible run state and history, and can be paused or deleted when no longer needed. Immediate requests and scheduled work follow the same owner identity, provider selection, telemetry, Telegram delivery, and resource-policy boundaries.

The owner sets CPU, RAM, private-workspace, low-battery, storage-reserve, warning-threshold, notification, and restart preferences. A sustained breach can safely stop the host, and a private-workspace breach can prevent new task or schedule persistence. These limits do **not** give an AI device-wide resource control, unlimited storage, or permission to automate Android outside Pocket Relay.

### 5. Remote MCP connectors

Remote Model Context Protocol support is deliberately small and owner-mediated. Pocket Relay accepts only a trusted public **HTTPS Streamable HTTP** endpoint on the default port. It can store an optional bearer token through protected storage, discover and display a server’s manifest and tools, and require a short owner approval before an explicit tool call. Local, `stdio`, file, HTTP, loopback, private-network, redirecting, and non-default-port MCP endpoints are rejected.

An approved call is explicit: the owner submits `/mcp serverId toolName {"argument":"value"}` through the controlled path. The connector must be enabled, the manifest must still contain the selected tool, the approval grant must be active, and bounded request/response validation must pass. The embedded model does not autonomously choose or execute MCP tools.

### 6. Skills and owner-visible execution audit

Skills are small, deterministic QuickJS packages for synchronous JSON transformations—not Android plugins, browser extensions, arbitrary packages, or background scripts. A valid skill contains `skill.json` and `main.js`, declares a FOSS SPDX license, has an empty permissions list, carries an exact source hash, and exports `run(input)`. Owners can start from the first-party gallery, request an AI-drafted pure transformation, import a public GitHub source pinned to a resolved commit, review it, install it, enable it, approve it, run it, delete it, or export a portable `*.pocket-relay-skill.json` envelope.

**Approve & run** invokes only the exact reviewed source in a non-exported isolated QuickJS process with bounded JSON input and output. Skills cannot read secrets, Telegram, provider APIs, MCP credentials, the network, a shell, arbitrary files, CPython, compilers, native libraries, dynamic imports, or background schedules. The Android Agent Console includes an owner-safe view of recent QuickJS execution metadata; it intentionally redacts source, credentials, output bodies, and raw exception text while retaining actionable status information.

### 7. Encrypted backup, restore, and verification

Backups are created only from Settings and use the `.prbackup.neuron` format. Before encryption, Pocket Relay builds a versioned portable payload from a strict allow-list. Neuron Encrypt then provides the authenticated AES-256-GCM-SIV construction, Argon2id password derivation, and HKDF-SHA512 domain separation.[2] The backup password is not stored and cannot be recovered.

The backup can include selected non-secret settings, public provider metadata, proxy host/type/port, resource policy, automations, Favorites, non-secret MCP metadata, and source-verified skill bundles. It deliberately excludes Telegram tokens, model API keys, proxy passwords, MCP bearer tokens, Android Keystore material, conversations, task history, telemetry, audit records, diagnostics, and private paths. Restore is **preview first**: choose a file and password, inspect a safe summary of additions/changes/exclusions plus any format or app-version warning, then give final Android confirmation. A wrong password, malformed file, incompatible version, or dismissed preview makes no live configuration change. Restored providers require credentials again, and restored MCP connectors remain disabled and unchecked until the owner re-verifies them.

### 8. Notifications, themes, creator links, and project controls

Pocket Relay provides five themes, including **OLED Black** for low-light or low-power displays. The master device-notifications switch governs Android-local host alerts and optional encrypted-backup reminders; it does not disable Telegram delivery. **Test notification** requests Android permission feedback where required and lets the owner confirm that local alerts actually reach the device. Settings also exposes creator credit, an email/WhatsApp hiring route, the project issue tracker, the changelog, provider/connector management, skill management, backup/restore, and the current resource policy.

### 9. Security boundaries and deliberately unavailable powers

The worker lives in Pocket Relay’s app-private Android boundary. It has a private workspace, not shared storage or a general Android terminal. Normal Hermes sessions have an explicit empty upstream toolset: they cannot run shell commands, install packages, compile code, browse the web, take screenshots, access arbitrary files, start servers, use Docker, control Android settings, or access other apps’ data. This is a least-privilege Android app, not a Linux-container VM or a claim that Android/OEM policy can be bypassed.

Pocket Relay is connected-operation only. Telegram and hosted model providers need their network routes; same-LAN Ollama or LM Studio can reduce third-party inference dependence but do not make Telegram remote control available offline. The app contains no analytics SDK, advertising SDK, account sign-in service, public multi-user relay, or Pocket Relay-operated cloud control plane. Read the [threat model](docs/threat-model.md), [privacy statement](docs/privacy.md), [MCP policy](docs/mcp-connectors.md), [skills security guide](docs/skills-security.md), and [backup design](docs/encrypted-backup-design.md) before deploying a spare phone for unattended work.

## Quick start

Set up Pocket Relay on a dedicated phone that can stay powered and connected. The in-app flow validates every stage before the native host receives a configuration.

| Step | Owner action | Boundary enforced by the host |
|---|---|---|
| **1. Device** | Name the phone and review charging and free-storage readiness. | The app reports whether the phone is ready for persistent hosting before start. |
| **2. Telegram** | Add a bot token and one private owner chat ID, select Direct/HTTP/SOCKS5 routing, then test the gateway. | Only a positive private user ID is accepted; group messages do not become owner commands. |
| **3. Model** | Choose a provider, supply its protected credential if needed, test it, refresh models, select a model, and optionally favorite it. | Hosted and custom providers require HTTPS. Ollama/LM Studio have narrow numeric private-LAN HTTP exceptions. |
| **4. Policy** | Choose CPU, RAM, workspace, battery, storage, alert, notification, and restart preferences. | Values are normalized before they are passed to the Android supervisor. |

For a complete device-first walkthrough, including recovery and troubleshooting, see the [User Guide](docs/Pocket_Relay_User_Guide.md).

## Telegram conversations and routing

Pocket Relay is deliberately a one-owner host, not a group bot or a collection of disconnected chat surfaces. A message sent in the Android Agent Console and a message received from the authenticated Telegram owner chat continue the **same canonical Hermes owner session**. A **bounded 100-entry, owner-visible app-private transcript** records the cross-surface conversation; **Reset conversation** clears that displayed ledger and begins a new Hermes context.

| Route | Use case | Live check | Data boundary |
|---|---|---|---|
| **Direct** | Telegram is reachable normally from the phone. | Shows authentication outcome and measured `getMe` latency in milliseconds. | No proxy is configured. |
| **HTTP** | A trusted HTTP proxy is needed for Telegram. | Shows the chosen route, progress, redacted result, and measured latency. | Only Telegram Bot API traffic uses the proxy. |
| **SOCKS5** | A trusted SOCKS5 proxy is needed for Telegram. | Shows the chosen route, progress, redacted result, and measured latency. | Only Telegram Bot API traffic uses the proxy. |

The proxy does **not** redirect model-provider calls, remote MCP traffic, Android telemetry, or other application network traffic. Proxy credentials use protected storage and are never shown in the UI, transcript, diagnostics, logs, or backup. A successful route check proves current reachability, not a third-party proxy’s future reliability or privacy. The detailed behavior is documented in [conversation synchronization and proxy design](docs/conversation-sync-and-proxy.md).

## Daily operation

The Dashboard shows host state, charging/storage readiness, native CPU/RAM/workspace readings, the latest volatile usage history, active policy status, gateway state, and encrypted-backup health. Missing native readings are shown as unavailable rather than replaced with placeholder values. Use **Recommended limits** to fill conservative editable values based on reported hardware, then review them before saving.

The Agent Console is the owner’s local surface for an immediate request; Automations is the durable schedule surface. Schedules use validated five-field cron expressions and remain constrained by the same resource, Telegram, provider, and owner policy as immediate tasks. The app-local notification toggle affects Android safety alerts and backup reminders only; it does not disable Telegram delivery.

## Model providers and Favorites

Provider connections keep public endpoint/label metadata locally while keys remain in Android-protected secret storage. Use **Test connection** before saving, inspect its latency/authentication result, refresh the model list, then use search and filter controls to find a model. Favorite models are a convenience view; they do not copy or expose provider credentials.

| Connection type | Rule |
|---|---|
| Hosted provider or custom OpenAI-compatible service | HTTPS endpoint and protected key are required. |
| Ollama / LM Studio | HTTP is accepted only at a numeric private-LAN address; bearer authentication is optional. |
| Empty or failing catalogue | Refresh models after a passing test; provider capabilities and account access determine the returned list. |

Pocket Relay is online-only by design. Telegram and hosted providers need a network route; a LAN model endpoint reduces third-party inference dependency but does not make Telegram remote control available offline.

### Local-LAN troubleshooting: Ollama and LM Studio

The model server runs on another device, while Pocket Relay runs on the Android phone. Therefore, `localhost` means the **phone**, not the computer hosting Ollama or LM Studio. Enter the computer's numeric private-LAN address and base path in Settings—never a public address, hostname, or an endpoint ending in `/models`.

| Check | Ollama | LM Studio |
|---|---|---|
| **Provider and endpoint** | Select **Ollama** and enter, for example, `http://192.168.1.20:11434/v1`. | Select **LM Studio** and enter, for example, `http://192.168.1.21:1234/v1`.[5] |
| **Server readiness** | Confirm a model is installed and that Ollama is listening on an address reachable from the phone; its OpenAI-compatible path is `/v1`.[6] | Load a model and start LM Studio's local server before testing; its OpenAI-compatible server exposes `GET /v1/models`.[5] |
| **Phone reachability** | Keep the phone and model host on the same trusted LAN. Disable guest-network isolation, remove VPN routes that split the two devices, and permit the selected local port through the host firewall. | Apply the same trusted-LAN, guest-network, VPN, and firewall checks. |
| **Pocket Relay test** | Tap **Test connection**, then **Refresh models**. An API key is optional for this provider. | Tap **Test connection**, then **Refresh models**. An API key is optional for this provider. |

If the test times out, first open `http://<numeric-private-IP>:<port>/v1/models` from a browser on the Android phone. A failure there is a LAN/server/firewall problem rather than a Pocket Relay credential issue. Do not port-forward or publicly expose an HTTP model server; Pocket Relay accepts plain HTTP only for numeric private-LAN addresses. Use an HTTPS endpoint for any non-LAN provider.

### Why Pocket Relay is connected-operation only

Pocket Relay is a phone-hosted control plane for a connected agent, rather than an offline assistant. Remote Telegram control requires a reachable Telegram Bot API route, and hosted model providers require their own authenticated network endpoint. The **same-network Ollama and LM Studio presets** can route inference to a compatible model server on the private LAN, but the server must still be reachable and Telegram remains unavailable without its own network route. This explicit boundary prevents the app from implying offline functionality that it does not provide.

## Remote MCP and Skills

Remote MCP and skills are intentionally narrower than general plugins. Pocket Relay accepts only an owner-selected, public default-port HTTPS Streamable HTTP MCP endpoint, validates its manifest, stores an optional bearer token through protected storage, and requires a time-limited owner grant for an explicit `/mcp serverId toolName {"argument":"value"}` command. It blocks redirects, local/stdio transports, loopback/private-network endpoints, unattended discovery-as-permission, and model-selected tool execution. Read [Remote MCP connectors](docs/mcp-connectors.md) for the complete policy.

Skills are pure, capability-free QuickJS packages that transform JSON. The starter gallery, GitHub import, and Hermes drafting flow all lead to reviewable manifest/source bytes before the owner can install, approve, and run them. Skills cannot access network APIs, secrets, Telegram, MCP credentials, a shell, a filesystem, Python, compilers, native libraries, dynamic imports, or background schedules. See [skills security](docs/skills-security.md).

## Encrypted backup and restore

Pocket Relay creates password-protected `.prbackup.neuron` files only through an explicit Settings action. The portable payload is built from a strict allow-list before Neuron Encrypt’s authenticated AES-256-GCM-SIV / Argon2id / HKDF-SHA512 construction is invoked.[2] The backup password is never stored.

| Included after review | Deliberately excluded |
|---|---|
| Non-secret host settings, model selection metadata, proxy host/type/port, policies, automations, favorites, non-secret MCP metadata, and source-verified skill bundles | Telegram token, provider/API keys, proxy password, MCP bearer tokens, Android Keystore data, conversations, task history, telemetry, diagnostics, audit records, and private file paths |

Restore is preview-first: select a file, enter its password, inspect the safe difference summary, then confirm in the Android prompt. A failed password, malformed file, unsupported version, or dismissed preview makes no live state change. Restored providers need credentials again, and restored connectors are disabled/not-checked until re-verified. Read [encrypted backup design](docs/encrypted-backup-design.md) and the [physical-device checklist](docs/physical-device-backup-acceptance-checklist.md).

## Security and privacy

Pocket Relay’s security model is a least-privilege Android application boundary. The worker has an app-private workspace, not shared storage or a device shell. Protected secrets use Android Keystore-backed mechanisms; Android’s Keystore keeps key material non-exportable from the normal app data path.[3]

| Pocket Relay does | Pocket Relay does **not** do |
|---|---|
| Keeps credentials in protected native storage; retains public configuration, bounded histories, and host events locally. | Include analytics, advertising SDKs, account sign-in, or a Pocket Relay-operated cloud relay. |
| Limits Telegram ownership to one configured private identity and exposes a clear route diagnostic. | Treat groups, unknown chats, a failed route check, or a proxy hostname as authorization. |
| Gives normal Hermes sessions an explicit empty upstream toolset. | Expose a terminal, package installer, browser, file tools, general web tools, root, ADB, Docker, arbitrary subprocesses, or local MCP. |
| Allows an owner to explicitly approve one remote MCP call. | Let the model autonomously browse tools or make remote calls. |

## What the agent can and cannot do

The embedded agent can reason over owner messages and return model-generated text through the configured provider. It can take a narrowly validated, owner-authorized remote MCP call through the documented command path. It cannot independently run shell commands, compile code, install packages, browse the web, read or edit arbitrary files, alter Android settings, access other applications, start servers, or execute general local code. The Android private workspace is a runtime boundary, not a developer terminal.

## F-Droid and release status

Pocket Relay 1.0.0 (version code 1) was published on [F-Droid](https://f-droid.org/packages/com.app.pockethermes/) on 2026-11-17 through [MR !46222](https://gitlab.com/fdroid/fdroiddata/-/merge_requests/46222). The listing is built and signed by F-Droid from public commit `2a328d493b76b847c692c2841f4344bb38f425c0` for `arm64-v8a` on Android 7.0+, and the reviewer-response pipeline `2780396625` passed all nine jobs before publication: F-Droid build, update checks, redirects, lint, metadata rewriting, script checks, schema validation, source scan, and APK validation. The listing carries the canonical `NonFreeNet` classification because optional Telegram and third-party AI endpoints are non-free network services; this does not change the application’s GPL-3.0-only license.[4]

The accepted recipe resolves later versions through `UpdateCheckMode: Tags`, so each new release needs an immutable release tag on the public repository. Owner physical-device acceptance with real Telegram and model credentials remains external to the published listing.

## Development

The project uses Expo SDK 54, React Native 0.81, Expo Router 6, TypeScript, NativeWind, Kotlin, Chaquopy, vendored CPython dependencies, and a local Android Expo module. A browser preview is useful for UI work but is not proof that the Android foreground service, Keystore path, notification behavior, or device telemetry works.

```bash
git clone https://gitlab.com/theredhacker0345/pocket-relay.git
cd pocket-relay
corepack enable
pnpm install
pnpm test
pnpm check
```

Run release gates before changing native/runtime or release material:

```bash
pnpm run sbom:js
pnpm run sbom:python
pnpm run audit:licenses
pnpm run release:preflight
```

The documented native build path uses a compatible Android SDK/NDK, Java toolchain, an appropriate Python build interpreter, and the checked-in vendored source closure. Refer to [Android build validation](docs/android-build-validation.md) and the [reproducible release policy](docs/reproducible-release-policy.md).

## Documentation map

| Need | Read |
|---|---|
| Complete owner workflow and troubleshooting | [Markdown User Guide](docs/Pocket_Relay_User_Guide.md) · [PDF User Guide](docs/Pocket_Relay_User_Guide.pdf) |
| Threats, trust boundaries, and residual risk | [Threat model](docs/threat-model.md) |
| Privacy and data-flow details | [Privacy notes](docs/privacy.md) |
| Telegram synchronization and proxy details | [Conversation synchronization and proxy design](docs/conversation-sync-and-proxy.md) |
| Remote MCP limits | [Remote MCP connectors](docs/mcp-connectors.md) |
| Agent sandbox and tool boundary | [Agent sandbox and tool surface](docs/agent-sandbox-and-tools.md) |
| Skills lifecycle | [Skills security](docs/skills-security.md) |
| Backup contract | [Encrypted backup design](docs/encrypted-backup-design.md) |
| F-Droid evidence | [F-Droid submission checklist](docs/fdroid-submission-checklist.md) |

## Contributing

Contributions must preserve the owner-only boundary, protected-secret model, no-telemetry commitment, online-only honesty, FOSS release requirements, and deterministic coverage expectations. Read [CONTRIBUTING.md](CONTRIBUTING.md), [COPYRIGHT_POLICY.md](COPYRIGHT_POLICY.md), [CONTRIBUTORS.md](CONTRIBUTORS.md), and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) before contributing. Please include a `Signed-off-by` line as required by the contribution policy.

## License and attribution

Pocket Relay application code is [GNU GPL v3.0 only](LICENSE). It incorporates the MIT-licensed [Hermes Agent](https://github.com/NousResearch/hermes-agent) runtime through a pinned, reviewed source closure, but is not an official Nous Research product. Password-protected backup export and restore use [Neuron Encrypt](https://gitlab.com/theredhacker0345/neuron-encrypt), whose GPL-3.0-only source and notice are retained with the native encryption boundary. Third-party notices remain part of compliant distributions.

## References

[1]: https://developer.android.com/develop/background-work/services/fgs "Android foreground services"
[2]: https://gitlab.com/theredhacker0345/neuron-encrypt/-/raw/main/README.md "Neuron Encrypt README"
[3]: https://developer.android.com/privacy-and-security/keystore "Android Keystore system"
[4]: https://f-droid.org/en/docs/Anti-Features/ "F-Droid Anti-Features"
[5]: https://lmstudio.ai/docs/app/api/endpoints/openai "LM Studio OpenAI Compatibility Endpoints"
[6]: https://docs.ollama.com/api/openai-compatibility "Ollama OpenAI compatibility"
