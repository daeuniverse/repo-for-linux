---
editLink: false
lastUpdated: false
---

<div v-pre lang="en-US">

# Feature requirements {#title-feature-requirements}

Find your standard-edition feature in the table, then use its section to check prerequisites and enable it. Compare the listed capabilities with **System status → Backend features** before changing your configuration.

| Feature | Main condition | Section link |
| --- | --- | --- |
| Sign-in and administrator setup | Native API and authentication | [Requirements](#req-sign-in) |
| Configuration sources and forms | Writable configuration source, or a listener-secret file | [Requirements](#req-config-edit) |
| Outbound mode | Runtime mode control or writable main file | [Requirements](#req-outbound-mode) |
| Configuration validation | Full validation capability | [Requirements](#req-validation) |
| Configuration backups, export, and import | Action-specific capability | [Requirements](#req-revisions) |
| System status and live metrics | Advertised runtime metrics | [Requirements](#req-runtime-status) |
| Exit IP lookup | Honk exit IP capability | [Requirements](#req-exit-ip) |
| Traffic usage | Honk runtime usage capability | [Requirements](#req-traffic-usage) |
| Traffic and memory history | Startup recorders enabled | [Requirements](#req-traffic-history) |
| Nodes and subscription declarations | Writable owning source, or a listener-secret main file | [Requirements](#req-nodes) |
| Node share links and pasted-link previews | Honk node link capabilities | [Requirements](#req-node-share-links) |
| WireGuard nodes | Node creation conditions and WireGuard link support | [Requirements](#req-wireguard-nodes) |
| Subscription refresh | Refreshable subscription | [Requirements](#req-subscription-refresh) |
| Group listing, selection, and pins | Group selection capability | [Requirements](#req-group-selection) |
| Group creation, editing, and check settings | Complete writable declaration, or a listener-secret file | [Requirements](#req-group-edit) |
| Latency probes | Compatible probe options | [Requirements](#req-probes) |
| Connections and closing traffic | Userspace transfer for closing | [Requirements](#req-connections) |
| Flows and recorded rule hits | Active flow recorder | [Requirements](#req-flows) |
| Routing rules, DNS rules, and templates | Writable rule source | [Requirements](#req-rules) |
| Routing trace | Routing trace capability | [Requirements](#req-routing-trace) |
| Events | Events capability | [Requirements](#req-events) |
| Logs | Active log recorder | [Requirements](#req-logs) |
| DNS queries and upstream selection | DNS query and upstream capability | [Requirements](#req-dns-query) |
| DNS counters and upstream servers | Honk DNS statistics and upstreams; writable configuration for servers | [Requirements](#req-dns-counters) |
| DNS cache actions | Action-specific cache capability | [Requirements](#req-dns-cache) |
| DNS log | Active DNS recorder | [Requirements](#req-dns-log) |
| Runtime overrides | Advertised runtime field | [Requirements](#req-runtime-options) |
| Geodata availability | Consistent loaded assets | [Requirements](#req-geodata) |
| Manual geodata updates | Loaded assets with usable URLs | [Requirements](#req-geodata-update) |
| Geodata settings and reset | Working state database | [Requirements](#req-geodata-settings) |
| Operations, reload, suspend, and resume | Supported backend action | [Requirements](#req-reload-suspend) |
| Process-name routing and UDP trace details | Required kernel hooks | [Requirements](#req-process-routing) |
| Keeping selections and probe history | Working state cache | [Requirements](#req-persistence) |
| Appearance and browser storage | Browser support and storage | [Requirements](#req-browser-settings) |

Capability names refer to the native API's `resources` object. A missing resource is unavailable; installing a newer UI alone cannot provide it. **Settings → Temporary runtime overrides** changes only advertised fields. For storage and activation rules, see [What doona can change](what-doona-can-change.md).

Error codes identify API failures. The sections distinguish them from read-only reasons, runtime degradation codes, and geodata operation stages. A disabled button can explain a local prerequisite without sending a request or producing an API error.


## Sign-in and administrator setup {#req-sign-in}

**Needs**

- A [compatible honk build](requirements.md#honk-version), an enabled native API, and its configured sign-in method.
- In `experimental.native_api`, password mode needs `password_auth: true` and a working state database; token mode uses `secret`.
- Initial administrator setup accepts only loopback, private, or link-local peers.
- A doona page served over HTTPS reaching an HTTP backend needs both this site's origin in `experimental.native_api.allow_origins` and the browser's permission to access the local network (Chrome or Edge).

**Check in doona**

- The sign-in page shows whether you need setup, a password, or a token.
- System status shows the engine and backend features.
- When an HTTPS page cannot reach an HTTP backend, **Test connection** in Settings lists the `allow_origins` line to add and the browser permission to grant.

**To enable**

1. Enable `enabled: true` and your sign-in method in `experimental.native_api` outside doona. For a hostname, another origin, or an HTTPS page reaching an HTTP backend, also configure the permitted hosts and origins. Restart honk.
2. Follow [First sign-in](first-sign-in.md) from the gateway or LAN.
3. Check the engine and backend features on System status.

**Errors**

- [Sign-in failures](troubleshooting.md#sign-in): [`setup_required`](troubleshooting.md#sign-in), [`setup_already_completed`](troubleshooting.md#sign-in), [`invalid_credentials`](troubleshooting.md#sign-in), [`authentication_required`](troubleshooting.md#sign-in), [`permission_denied`](troubleshooting.md#sign-in).
- If the API is absent, see [missing native API](troubleshooting.md#no-native-api).

**Details**

- A saved token is not carried over when you change the address to another origin.
- The tabs of this site share a password session: signing out in one signs out the others.
- See honk's [`native_api`](/honk/reference/experimental#native-api) for `allow_origins` and host checks.


## Configuration sources and forms {#req-config-edit}

**Needs**

- Reading needs `config.available` and a loaded source set within the backend's byte and source-count limits.
- Editing needs `config.writable`, `config_write: true` in `experimental.native_api`, credentials, complete source content, and a writable owning source.
- Creation needs `config.create` and a path loaded by an include pattern.
- Global settings and module forms need support from the detected engine.

**Check in doona**

- Configuration shows source badges, diagnostics, and disabled-action explanations.

**To enable**

1. Enable `config_write: true` and credentials in `experimental.native_api` outside doona, then restart honk.
2. Resolve the source's read-only reason. Keep listener secrets in a separate file.
3. Apply your change and check both operation success and source readback.

**Errors**

- [Write failures](troubleshooting.md#read-only): [`stale_revision`](troubleshooting.md#read-only), [`state_conflict`](troubleshooting.md#read-only), [`permission_denied`](troubleshooting.md#sign-in).
- [Refusal reasons](troubleshooting.md#read-only): [`writes_disabled`](troubleshooting.md#read-only), [`configuration_unavailable`](troubleshooting.md#read-only), [`listener_secret_source`](troubleshooting.md#read-only), [`listener_secret_in_content`](troubleshooting.md#read-only), [`listener_settings_changed`](troubleshooting.md#read-only), [`unsafe_path`](troubleshooting.md#read-only).
- For missing local dependencies, see [offline dependencies](troubleshooting.md#offline-dependency).

**Details**

- An external edit can invalidate the revision used by a pending write.
- On a honk without the runtime mode control, changing the outbound mode also writes the configuration; see [outbound mode](#req-outbound-mode).
- [Single changes in a listener-secret file](what-doona-can-change.md#why-a-source-is-read-only) need honk v0.1.0-beta.8 or later; honk v0.1.0-beta.7 refuses all of them.


## Outbound mode {#req-outbound-mode}

- On the **Outbound** card, on Activity or in the floating panel, choose **Rule**, **Direct** or **Global** (with a **Global outbound**), then select **Apply**.
- A honk with runtime mode control switches at once, without writing the configuration or needing `config_write`. **Global** can target a group or a node.
- A honk without it, such as v0.1.0-beta.7, writes the mode into the main configuration as a routing rule and reloads. This needs `config_write: true`, credentials and a writable main file with a `routing` section ([configuration sources and forms](#req-config-edit)). **Global** can target a group only.
- **Read-only** opens the reason. **An ordinary rule comes before a must rule in the routing block** means: move the `must` rules to the top of that block.


## Configuration validation {#req-validation}

**Needs**

- `config_validate.available`, the advertised `full` mode, and an admitted control request.
- The complete effective source set must fit the validation limits, including locally resolved includes. You can validate main and included sources.

**Check in doona**

- Check the editor's Validate button and Configuration diagnostics.

**To enable**

1. If full validation is absent, use a backend that implements it.
2. Restore missing includes or geodata dependencies, then select Validate again.
3. Check that the result has no error diagnostics. Validation does not apply your draft.

**Errors**

- Request errors: `request_too_large`, `invalid_request`.
- For offline-dependency diagnostics, see [dependency failures](troubleshooting.md#offline-dependency).


## Configuration backups, export, and import {#req-revisions}

**Needs**

- honk v0.1.0-beta.8 or later.
- Saving, naming, switching and import need honk started with `--store db`, `config_write: true` and credentials. Without the database store you can still export.

**Check in doona**

- **Switch configuration** in the top bar: pick a backup, **Save current configuration as…**, or open **All backups**.
- Configuration → **Backups**: **Back up now**, **Switch**, **Rename**, **Export configuration** and **Import server files**. **Back up now** is hidden while the running configuration and the latest backup are not synchronized.

**To enable**

1. Start honk with `--store db` and enable configuration writes.
2. Select **Back up now**, enter a unique name, then switch to a backup and verify the active configuration.

**Errors**

- To remove the name of the running configuration, switch to another one first.
- If the result is unknown, select **Refresh** before retrying.
- For other refusals, see [read-only sources](troubleshooting.md#read-only).

**Details**

- Switching applies a backup at once and records it as a new backup. From the top bar it asks first only if the config file has unsaved changes or the running configuration is not backed up; otherwise the notification offers **Switch back to backup**.
- Only a limited number of backups is kept (see the help on the Backups tab); the oldest are removed first.
- Export omits listener secrets; other credentials may remain, so review before sharing. Import reads the file tree given by `-c` at startup and applies it at once; it does not upload a local file.
- You can restore the recorded head when a failed revision record blocks ordinary writes, provided you have configuration-write authority.
- See honk's [configuration database](/honk/reference/api#configuration-db-store-db) and [accepted operations](/honk/reference/api#accepted-configuration-and-reload-operations).


## System status and live metrics {#req-runtime-status}

**Needs**

- System status: `runtime`. Memory: `runtime_memory` and each advertised metric.
- Outbound counters: `runtime_outbounds`. Datapath details: `datapath` and the advertised detail kinds.

**Check in doona**

- Check the Engine, Memory, Datapath, and Backend features cards on System status. With TUN or XDP, the Datapath card shows what honk reports about that datapath instead of eBPF checks.

**To enable**

1. Use a compatible backend and resolve the degradation shown by the affected card.
2. Refresh and check that the expected readings appear. Do not treat a missing metric as zero.

**Errors**

- Counter reads: `temporarily_unavailable`. See [native API access](troubleshooting.md#no-native-api) and [state database failures](troubleshooting.md#state-db).
- Authentication failures use the [common sign-in codes](troubleshooting.md#sign-in).

**Details**

- Your backend can provide basic runtime status while some measurements are unavailable.


## Exit IP lookup {#req-exit-ip}

- Needs honk v0.1.0-beta.8 or later.
- In the **Exit IP** row of the **Outbound** card, select **Look up**. It asks for the **Global outbound** in Global mode, otherwise the followed policy group's node.
- Select an address to copy it, open a lookup site or **Look up again**. A failed address family shows its reason on hover.
- A dash means the backend does not offer the lookup, or there is no target yet.


## Traffic usage {#req-traffic-usage}

- Needs honk v0.1.0-beta.8 or later; otherwise the cards say **Not provided by the backend**.
- **Today's usage** compares today with yesterday by the same time, **Daily usage** shows 30 days with this week's and this month's totals, and **Usage by hour** shows the last 7 days hour by hour, all in this browser's time zone.
- Add the cards in **Edit dashboard** from the **Widget gallery**, or choose the **Usage** layout.


## Traffic and memory history {#req-traffic-history}

**Needs**

- Traffic history: `traffic_history.available` and `record_traffic: true` in `experimental.native_api`.
- Memory history: `memory_history.available` and `record_memory: true` in `experimental.native_api`.

**Check in doona**

- Check the traffic and memory charts on Activity and System status, and their entries in Backend features.

**To enable**

1. Enable the corresponding recorder in `experimental.native_api` outside doona, then restart honk.
2. Allow samples to accumulate and verify that the chart gains samples.

**Errors**

- An unavailable history endpoint returns [`capability_not_supported`](troubleshooting.md#no-native-api). See [backend compatibility](troubleshooting.md#no-native-api).

**Details**

- The recorders are independent startup settings, not runtime switches.
- The backend advertises maximum windows and sample counts. A bounded ring can retain less than the maximum window.


## Nodes and subscription declarations {#req-nodes}

**Needs**

- Lists: `nodes.available` and `providers.available`. Managed creation and deletion: the corresponding `can_manage` and a writable or [listener-secret](what-doona-can-change.md#why-a-source-is-read-only) main source.
- Subscription editing: a unique declaration, honk source syntax, and a complete, writable owning source.
- Creation options such as update interval, User-Agent, and cache must appear in `providers.create_options`.
- Proxy chains: honk and a writable main source. honk's node API accepts only share links, so doona edits chains in the configuration text.

**Check in doona**

- On Nodes, inspect the Add, Edit, and Delete explanations.

**To enable**

1. Resolve [source permissions](what-doona-can-change.md). For write permission, enable `config_write: true` and credentials in `experimental.native_api` outside doona, then restart honk.
2. Apply your change and verify the resulting entry.
3. Refresh a newly created honk provider to load its nodes; it starts unfetched.

**Errors**

- [`capability_not_supported`](troubleshooting.md#no-native-api), [`state_conflict`](troubleshooting.md#read-only), `unsupported_value`. See [write refusals](troubleshooting.md#read-only).

**Details**

- Managed deletion excludes built-in nodes, provider-derived nodes, and declarations owned by includes.
- You also cannot delete a node referenced as a group's final outbound through managed deletion.


## Node share links and pasted-link previews {#req-node-share-links}

- Needs honk v0.1.0-beta.8 or later.
- **Copy share link** is in a node's **⋯** menu on Nodes. Built-in nodes have no link, and a node honk cannot write as a link is refused. A share link contains the node's credentials.
- **Add node** → **Link** previews pasted links without writing or connecting: each line's name and protocol, or why it is skipped. Text over 1024 lines or 65536 bytes gets no preview. Adding them needs the [node creation conditions](#req-nodes).


## WireGuard nodes {#req-wireguard-nodes}

- Needs honk v0.1.0-beta.8 or later and the [node creation conditions](#req-nodes).
- **Nodes** → **Add node** → **Manual**, **Protocol** **WireGuard**: paste a `.conf` file into **WireGuard configuration** or fill the fields. For lite, see [add or edit a WireGuard node](lite-tasks.md#lite-task-wireguard).
- One peer; no AmneziaWG. DNS and other `.conf` settings are not used.
- Tunnel address: at most one IPv4 and one IPv6, separated by a comma. MTU 576–65472 (at least 1280 with IPv6), default 1420. `PersistentKeepalive` 0–65535 seconds; empty or 0 sends none. `Reserved` is three bytes, as `1,2,3` or base64. **Congestion control** is `cubic` (default) or `bbr`.


## Subscription refresh {#req-subscription-refresh}

**Needs**

- `providers.can_refresh`, `operations.available`, and a refreshable provider.
- In honk, a running subscription supervisor and an enabled subscription. The backend must be running when it admits the operation.

**Check in doona**

- Nodes shows the refresh action, provider status, node count, and last error.

**To enable**

1. Enable the subscription and check its URL and download route.
2. Refresh it, wait for the operation, and verify its updated status and nodes.

**Errors**

- [`capability_not_supported`](troubleshooting.md#no-native-api), [`state_conflict`](troubleshooting.md#read-only), `temporarily_unavailable`, `resource_not_found`. For an unavailable backend, see [native API access](troubleshooting.md#no-native-api).
- Provider error `route_unavailable`: its selected route has no usable node.
- For activation dependency failures, see [offline dependencies](troubleshooting.md#offline-dependency).

**Details**

- The built-in inline provider is not a subscription to download.


## Group listing, selection, and pins {#req-group-selection}

**Needs**

- Policies: `groups.available`. Selection: the group selection capability and `can_select`.
- Pinning or clearing an automatic-policy override: `can_override`.
- A running backend. These actions do not require `config_write` or edit the source.

**Check in doona**

- Check the group's controls on Policies.

**To enable**

1. Choose a selectable group or a policy that allows overrides.
2. Select or clear a member and verify the selected member or override indicator.

**Errors**

- [`state_conflict`](troubleshooting.md#read-only), `resource_not_found`. For API access failures, see [sign-in failures](troubleshooting.md#sign-in).
- If the selection disappears after restart, check [persistence requirements](#req-persistence).


## Group creation, editing, and check settings {#req-group-edit}

**Needs**

- Creation, either:
  - a complete, writable main source;
  - a [listener-secret](what-doona-can-change.md#why-a-source-is-read-only) main source, `groups.can_create` and the groups list.
- Editing: loaded configuration and exactly one declaration, in either:
  - a complete, writable source;
  - a listener-secret source, with `policy` in `mutable_config`.
- Missing or duplicate declarations disable Edit. An incomplete declaration disables source-text editing.
- Group check settings: `groups.config_patch` and the requested field in `mutable_config`. See the field list in [What doona can change](what-doona-can-change.md).
- Rename: `name` in `mutable_config` (honk v0.1.0-beta.8 or later).
- Deletion: `groups.can_delete`, one declaration, and no rule or other reference.
- Exit node: honk. Other backends do not show the field.

**Check in doona**

- Policies explains why Edit or a field is unavailable.

**To enable**

1. Resolve duplicate declarations outside the group editor or restore complete source readback.
2. If configuration writes are off, enable `config_write: true` and credentials in `experimental.native_api` outside doona, then restart honk.
3. Apply your change and verify the group's configuration after activation.

**Errors**

- Revision conflicts: [`stale_revision`](troubleshooting.md#read-only), [`state_conflict`](troubleshooting.md#read-only). For source refusals, see [read-only sources](troubleshooting.md#read-only).

**Details**

- Source editing and the restricted group PATCH controls have different prerequisites.


## Latency probes {#req-probes}

**Needs**

- `probes.available` and a compatible intersection of advertised target types, probe kinds, transports, and IP families.
- Your group must support every requested transport. Each selected node's protocol must support the probe kind and transport, including in a mixed selection.

**Check in doona**

- Check Settings → Latency probes and the probe controls on Nodes or Policies.

**To enable**

1. Choose an offered probe and IP family.
2. Run the probe and check its per-kind result.

**Errors**

- Request refusals: `unsupported_value`, `rate_limited`, `temporarily_unavailable`. Transport failures appear in the probe result.
- For missing probe support, see [native API compatibility](troubleshooting.md#no-native-api).

**Details**

- If your saved choice no longer fits the target, doona selects HTTP if available, otherwise the first compatible choice.
- doona cannot offer a probe when the intersection is empty.


## Connections and closing traffic {#req-connections}

**Needs**

- Listing: `connections.available`. Closing: `can_close`, an admitted control request, and a connection whose transfer belongs to userspace.
- Bulk close must fit the advertised maximum number of matching entries.

**Check in doona**

- Check Connections and its close-action explanations.

**To enable**

1. Generate traffic through the configured interface and verify an entry appears.
2. Close an eligible connection and confirm it leaves the live list.

**Errors**

- [`state_conflict`](troubleshooting.md#read-only), `resource_not_found`, `request_too_large`.
- See [Connections or Rules stay empty](troubleshooting.md#connections-or-rules-stay-empty).

**Details**

- The list shows connections that honk handles in userspace. Traffic the kernel forwards directly, such as `direct` traffic, does not appear.
- A backend that reports source MAC addresses lets doona [group and name devices](observe.md#connections).


## Flows and recorded rule hits {#req-flows}

**Needs**

- `flows.available`, `record_flows: true` in `experimental.native_api`, and an active recording policy.
- Check `recording.flows.active` in runtime settings. Availability alone does not mean capture is active.

**Check in doona**

- Check Routing log, Rules' recorded hits, and Settings → Temporary runtime overrides.
- **System status** → **Features that are off** names the state: **Flows are recorded only while viewed** in demand mode, **Flow recording is set to Off in Settings** when the runtime mode is Off, and **Flow recording is off** when the configuration prohibits recording.

**To enable**

1. If configuration prohibits recording, enable `record_flows: true` in `experimental.native_api` outside doona and restart honk.
2. Choose an offered runtime mode.
3. Generate new traffic and verify a recorded flow. Existing traffic does not prove that the recorder captured it.

**Errors**

- Reads: `snapshot_expired`, `snapshot_unavailable`, `flow_expired`. Refresh the view for a new snapshot.
- For an empty view, see [empty connection and rule lists](troubleshooting.md#troubleshooting).

**Details**

- Connections, Rules and Routing log ask for flows while they are open.
- A flow's detail also explains each group's choice when the backend reports it; see [routing log](observe.md#flows).
- See honk's [shared sampling and optional history](/honk/reference/experimental#shared-sampling-and-optional-history) for the recording modes, demand behavior and activation reset.


## Routing rules, DNS rules, and templates {#req-rules}

**Needs**

- Lists: `rules.available` or `dns_rules.available`. Adding, editing, or holding a rule: source permission and a locatable rule or insertion position.
- Routing templates: honk syntax, a complete writable target, routing confined to one source, valid referenced groups, and valid local geodata dependencies.
- Service rules: `rules.available`, `config.available` and a writable fallback rule. The rules go into the fallback's file.
- Device proxy scope:
  - `rules.available` and `config.available`;
  - a writable fallback rule;
  - the first listed routing rule first in the fallback's file.

**Check in doona**

- Rules and DNS rules show unavailable actions and dependency explanations.

**To enable**

1. Resolve the owning source. If configuration writes are off, enable `config_write: true` and credentials in `experimental.native_api` outside doona, then restart honk.
2. Use a single routing source before applying a template.
3. After activation, check the rule list and trace a matching destination.

**Errors**

- Source write refusals: see [read-only sources](troubleshooting.md#read-only).
- Dependency diagnostics: [`missing-offline-dependency`](troubleshooting.md#offline-dependency), [`unreadable-offline-dependency`](troubleshooting.md#offline-dependency), [`invalid-offline-dependency`](troubleshooting.md#offline-dependency). See [offline dependencies](troubleshooting.md#offline-dependency).

**Details**

- A [listener-secret file](what-doona-can-change.md#why-a-source-is-read-only) takes no rule, template or device proxy scope write.


## Routing trace {#req-routing-trace}

**Needs**

- `routing_trace.available`, a supported resolution mode, and valid query inputs.
- The backend must advertise live resolution in `resolve_modes`. Your trace must fit backend request and time limits.

**Check in doona**

- Open the trace panel on Rules.

**To enable**

1. Install a compatible backend if the trace capability is absent.
2. Choose an offered resolution mode and supply the destination and other requested fields.
3. Run the trace and check its matched steps and final outbound.

**Errors**

- `invalid_request`, `unsupported_value`, `request_too_large`, `temporarily_unavailable`.
- For missing backend support, see [native API compatibility](troubleshooting.md#no-native-api).


## Events {#req-events}

**Needs**

- `events.available`.

**Check in doona**

- Check Events and its connection state.

**To enable**

1. Connect to a backend that advertises the resource.
2. Perform an action such as a reload and verify that its event appears.

**Errors**

- An old resume cursor can return [`event_cursor_expired`](troubleshooting.md#troubleshooting). See [missing startup messages](troubleshooting.md#troubleshooting).

**Details**

- The backend advertises event kinds, retention, and client limits. The stream only provides retained events.
- Reconnecting cannot recover events already evicted from the buffer.


## Logs {#req-logs}

**Needs**

- `logs.available`, `record_logs: true` in `experimental.native_api`, an active recording mode, and a level that includes your messages.
- The backend must advertise the filters.

**Check in doona**

- Check Logs and Settings → Temporary runtime overrides.

**To enable**

1. If necessary, enable `record_logs: true` in `experimental.native_api` outside doona and restart honk.
2. Choose an offered recording mode and level.
3. Generate a new event at that level and verify its log entry.

**Errors**

- [`capability_not_supported`](troubleshooting.md#no-native-api), `unsupported_value`, [`event_cursor_expired`](troubleshooting.md#troubleshooting). See [startup messages and recorder limits](troubleshooting.md#troubleshooting).

**Details**

- Buffer capacity and retention limit replay.
- Use the service log for messages from before the API recorder's installation.


## DNS queries and upstream selection {#req-dns-query}

**Needs**

- `dns_query.available` and an advertised record type.
- Selecting a named upstream needs honk's effective upstream list, or readable configuration that defines the upstream.

**Check in doona**

- DNS → Query shows the offered types and upstreams; **Automatic** follows DNS routing.

**To enable**

1. To select an upstream explicitly, define it in the `dns` configuration block, apply, and reopen Query.
2. Choose an offered type and upstream, run a query, and check the response and reported result.

**Errors**

- Invalid or unsupported requests: `invalid_request`, `unsupported_value`.
- For access failures, see [native API access](troubleshooting.md#no-native-api).

**Details**

- If your selected upstream is missing or removed, doona returns the selection to Automatic.
- honk v0.1.0-beta.8 or later lists the upstreams in effect; earlier versions list those in the configuration.


## DNS counters and upstream servers {#req-dns-counters}

- Needs honk v0.1.0-beta.8 or later for the **Counters** card on DNS → **Statistics** and the list of upstreams in effect. Without a resolution log, cache hit rate, failure rate and outcomes come from the counters; latency and rankings need the log.
- DNS → **Upstream servers** has **Add server**, **Edit server** and **Remove server**; **Provider** fills in AliDNS, DNSPod or Cloudflare. Saving applies at once. Editing needs a writable configuration ([configuration sources and forms](#req-config-edit)).
- An address starts with `udp://`, `tcp://`, `tcp+udp://`, `tls://`, `https://`, `quic://` or `h3://`. A name uses letters, digits, underscores, periods and hyphens, is unique, and is not `asis`, `reject` or `accept`.
- A server that a DNS rule, fallback or resolver still names cannot be renamed or removed; the dialog lists those lines.
- While no request fallback is written, the first server must be named `default`, and it cannot be renamed or removed. See honk's [DNS reference](/honk/reference/dns).


## DNS cache actions {#req-dns-cache}

**Needs**

- Listing: `dns_cache.available` and `read`.
- Deleting one entry, deleting a name, and flushing: `delete_entry`, `delete_name`, and `flush` respectively. These are independent capabilities.

**Check in doona**

- DNS → Cache shows supported controls.

**To enable**

1. Use a backend that advertises the action you need. Enabling DNS logging does not enable cache actions.
2. Delete or flush, then refresh the list and check the result. New DNS traffic can populate it again.

**Errors**

- Reads: `snapshot_expired`, `snapshot_unavailable`. Malformed requests: `invalid_request`.
- For compatibility and access, see [native API access](troubleshooting.md#no-native-api).


## DNS log {#req-dns-log}

**Needs**

- `dns_log.available`, `record_dns_log: true` in `experimental.native_api`, and an active recorder mode.
- Query, cache and counter capabilities are separate.

**Check in doona**

- Check DNS → **Resolution log** and **Statistics**, plus Settings → Temporary runtime overrides.
- Without a resolution log, **Statistics** still shows the cache and honk's [counters](#req-dns-counters).

**To enable**

1. If configuration prohibits recording, enable `record_dns_log: true` in `experimental.native_api` outside doona and restart honk.
2. Select an offered mode, generate DNS traffic, and verify new log entries and statistics.

**Errors**

- [`capability_not_supported`](troubleshooting.md#no-native-api), `temporarily_unavailable`. See [recording and startup messages](troubleshooting.md#troubleshooting).

**Details**

- A permitted but inactive recorder produces no new samples.


## Runtime overrides {#req-runtime-options}

**Needs**

- `runtime_settings.available` and the requested field in `fields`. You do not need `config_write`.
- Recorder permissions and value bounds must allow your value, even when the backend advertises the recorder-mode field.

**Check in doona**

- Settings → Temporary runtime overrides shows available controls and recording state.

**To enable**

1. If necessary, enable the corresponding startup recorder in `experimental.native_api` outside doona and restart honk.
2. Adjust the runtime value and verify the returned setting.

**Errors**

- Invalid values: `invalid_request`. Unadvertised or prohibited values: `unsupported_value`.
- See [write boundaries](what-doona-can-change.md) and [backend access failures](troubleshooting.md#sign-in).

**Details**

- See honk's [native logs and runtime settings](/honk/reference/api#native-logs-and-runtime-settings) for field bounds and reset behavior.


## Geodata availability {#req-geodata}

**Needs**

- `geodata.available` and a consistent set of loaded assets across the traffic and DNS routers.

**Check in doona**

- Settings → Geodata shows loaded assets and status. An asset mismatch can make the resource unavailable.

**To enable**

1. Install the assets your rules require.
2. Reload or restart honk and check the list.

**Errors**

- An unavailable loaded set can return [`capability_not_supported`](troubleshooting.md#no-native-api). See [offline dependency failures](troubleshooting.md#offline-dependency).

**Details**

- Update now updates loaded assets; it does not install missing dependencies.


## Manual geodata updates {#req-geodata-update}

**Needs**

- `geodata.can_update`, configuration-write authority, credentials, and at least one loaded asset.
- Every loaded asset needs a disk path and a usable URL. Use a final HTTP or HTTPS URL; honk rejects redirects.
- The service user must be able to stage, replace, and sync files in the destination.

**Check in doona**

- Settings → Geodata shows Update now, asset details, and the operation result.
- Update now remains disabled until geodata status loads and the current action finishes.

**To enable**

1. Enable `config_write: true` and credentials in `experimental.native_api` outside doona if necessary.
2. Set `geosite` and `geoip` in `assets.geodata` for loaded assets. With a working state database, you can set sources through Settings instead.
3. Set `route` in `assets.geodata` if needed; it inherits `assets.route` when unset. For direct hostname downloads, configure a usable `bootstrap_resolver` in `global`. Restart honk after editing these startup settings.
4. In Settings → Geodata, select Update now, wait for completion, and check asset details and the operation result.

**Errors**

- See honk's [managed entries and geodata](/honk/reference/api#managed-entries-and-geodata) for the download, checksum and replacement stages.
- Before retrying, select **Copy error** on the failure notice. The copied `details.assets` lists each asset's `written` and `durability_confirmed` values; the asset details in Settings do not show them. Check these values and the destination filesystem.

**Details**

- Manual updates do not need the state database if configuration supplies every loaded asset's URL; without it, honk cannot use stored or built-in URL lists.
- See honk's [managed entries and geodata](/honk/reference/api#managed-entries-and-geodata) for deadlines, checksum handling, asset lookup and replacement behavior.


## Geodata sources, route, checksum, schedule, and reset {#req-geodata-settings}

**Needs**

- Credentials and a working state database for every settings write: source URL lists, download route, checksum verification, automatic-update schedule, and reset. You do not need `config_write`.
- `geodata.configurable_sources` and `geodata` in `runtime_settings.fields`.
- Route and checksum controls also need their corresponding returned settings. Selecting a group route needs the groups resource and a current group.
- Automatic downloads still need the [update prerequisites](#req-geodata-update).

**Check in doona**

- Check Settings → Geodata. If source and schedule controls are absent, inspect the persistence warning on System status.

**To enable**

1. Repair [state database access](troubleshooting.md#state-db), restart honk, and verify that the controls appear.
2. Save your change and confirm the returned setting.
3. When you change source URLs and updates are available, check the separate update operation that doona starts after saving.

**Errors**

- Settings failures: [`permission_denied`](troubleshooting.md#sign-in), [`capability_not_supported`](troubleshooting.md#no-native-api), [`state_conflict`](troubleshooting.md#read-only) for a stale group, `temporarily_unavailable` when storage fails.
- See [unavailable geodata controls](troubleshooting.md#geodata-sources) and [unsafe database paths](troubleshooting.md#state-unsafe).

**Details**

- The settings request only stores values. Reset is also a database write, not an edit to your configuration file.
- See honk's [geodata sources and automatic updates](/honk/reference/api#geodata-sources-and-automatic-updates) for stored-setting precedence and startup reseeding.


## Operations, reload, suspend, and resume {#req-reload-suspend}

**Needs**

- Tracking accepted actions: `operations.available`. Reload: also `reload.available`.
- Suspend: `suspend.available` and a running backend. Resume: `resume.available` and a suspended backend.
- The inspected honk revision advertises Suspend and Resume as unavailable. No configuration switch enables them there.

**Check in doona**

- Check Settings → Backend and the action's progress or failure notice.

**To enable**

1. Use a compatible backend's supported action, or use [Service management](service-management.md) for process control.
2. After reload, verify the accepted configuration and runtime state.

**Errors**

- Operation failures: [`state_conflict`](troubleshooting.md#read-only), configuration diagnostics, `temporarily_unavailable`. See [write and operation failures](troubleshooting.md#read-only).

**Details**

- An accepted request does not prove that the operation succeeded.
- If the result is unknown, read it back before another write.
- See honk's [accepted configuration and reload operations](/honk/reference/api#accepted-configuration-and-reload-operations) for capability and operation semantics.


## Process-name routing and UDP trace details {#req-process-routing}

**Needs**

- Process-name routing: cgroup v2 socket identity capture. Full names: kernel argument capture.
- UDP trace details separately need kernel tracing support.

**Check in doona**

- System status → Datapath shows reduced-support explanations.

**To enable**

1. Use a kernel and cgroup setup that supports the required hooks. See [kernel requirements](requirements.md#requirements).
2. Restart honk and verify that the relevant warning clears. A UI setting cannot add a missing kernel hook.

**Errors**

- Runtime degradation codes: [`pname_routing_reduced`](troubleshooting.md#troubleshooting), [`pname_routing_disabled`](troubleshooting.md#troubleshooting), [`udp_trace_unavailable`](troubleshooting.md#troubleshooting). See [kernel failures](troubleshooting.md#troubleshooting).
- These report reduced support; they are not configuration-write errors.
- See honk's [runtime degradations](/honk/reference/api#runtime-degradations) and [`pname`](/honk/reference/routing#pname).

**Details**

- See honk's [`pname`](/honk/reference/routing#pname) for the name source when kernel argument capture is unavailable.


## Keeping selections and probe history {#req-persistence}

**Needs**

- A working state cache, with `enabled` in `experimental.cache_file` not set to `false`, to keep Selector choices and latency history across restarts.
- This honk revision uses the state database for persistence. Password authentication also needs that database at startup.

**Check in doona**

- Check the persistence explanation on System status.

**To enable**

1. Leave `enabled` in `experimental.cache_file` unset to keep Selector choices and delay samples.
2. Resolve ownership, permissions, unsafe paths, locks, or corruption as described in [State database problems](troubleshooting.md#state-db).
3. Restart honk and check that the warning is gone before relying on saved state.

**Errors**

- Runtime degradation codes: [`state_cache_unavailable`](troubleshooting.md#state-db), which the UI recognizes, and [`persistence_unavailable`](troubleshooting.md#state-db), which honk reports with a reason when it continues without its database. See [state database failures](troubleshooting.md#state-db) and honk's [persisted state](/honk/reference/experimental#persisted-state).


## Appearance and browser storage {#req-browser-settings}

**Needs**

- Browser settings do not need configuration-write permission.
- Liquid Glass needs Chromium with support for SVG-backed `backdrop-filter`.
- Wallpaper persistence needs working IndexedDB. Flag overrides need a node name without an embedded flag.

**Check in doona**

- Check Settings → Appearance and the flag picker.

**To enable**

1. Use a supported browser for Liquid Glass and allow browser storage for persistence.
2. Choose a wallpaper and reopen the page to verify that it persists.
3. To change an embedded flag, change the node's actual name. The browser override cannot replace it.

**Errors**

- Browser storage failures show local explanations instead of honk API codes.
- For stale UI assets after an upgrade, see [browser refresh](troubleshooting.md#troubleshooting).

**Details**

- Without persistence, doona can keep the wallpaper for your current session.
- Device names and closed page notices are kept in this browser per backend. A closed notice returns when its cause changes.

</div>
