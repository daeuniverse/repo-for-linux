---
editLink: false
lastUpdated: false
---

<div v-pre lang="en-US">

# Watching traffic {#observe}

Choose a monitoring view and check what its data covers in the standard edition. For step-by-step checks, see [common tasks](common-tasks.md); for the smaller edition, see [doona lite](lite.md).

| What you need | Where to look |
| --- | --- |
| Current traffic and engine health | [Activity](#activity) |
| Backend version, warnings or a missing feature | [System status](#overview) |
| A live connection's route | [Connections](#connections) |
| Recorded routing decisions | [Routing log](#flows) |
| DNS answers, cache, upstream servers or resolution history | [DNS](#dns) |
| Engine messages | [Logs](#logs) |
| Configuration and runtime events | [Events](#events) |


## Activity {#activity}

**Activity** combines traffic, connection, latency and system cards. If setup is incomplete, **Getting started** links to the remaining setup tasks; use [the tutorial](tutorial.md) to complete them.

Each step completes automatically when its condition is met:

- A subscription or proxy node exists.
- Routing has been chosen.
- A group's selected proxy node has a successful latency result.

Completing all steps or dismissing the card hides it; this browser remembers that state.

![Activity dashboard](/doona/screenshots/en/activity-light.webp)

| Card or control | How to read it |
| --- | --- |
| **Outbound** | Shows **Outbound mode**, the Global target or current node, **Exit IP**, and the two busiest rule groups. Follow [switching mode](common-tasks.md#global-mode) to change the mode. |
| **Exit IP** | On the **Outbound** card, select **Look up** to get the current target's IPv4 and IPv6 addresses. A failed family shows its reason. Needs honk v0.1.0-beta.8 or later. |
| **Download** and **Upload** | Open the traffic view on Connections. Read any coverage warning before treating the values as totals for the gateway. |
| **Active connections** | Opens the connection list. |
| **Current node** | Follows a policy group's selected node and shows its latency and recent samples. |
| **Resources** | Shows **CPU usage**, memory and cgroup readings; open System status for details. |
| **Today's usage**, **Daily usage** and **Usage by hour** | Show honk's traffic usage by local day and hour. Needs honk v0.1.0-beta.8 or later. |
| **Top downloads** | Ranks devices or domains from the returned connection sample; a named device shows its name. |
| **Recent notices** | Combines repeated notices and shows their repeat count. |

Unavailable history or metrics depend on [runtime status](feature-requirements.md#req-runtime-status) and [history recording](feature-requirements.md#req-traffic-history).

Select the node on **Current node** to open it on Nodes. **Automatic** follows the policy group with the most active connections; a manual group choice is kept in this browser and affects only this card.

CPU and latency trends need two samples. Failed latency probes leave gaps, and changing the selection restarts its series. Muted runtime figures retain the last successful reading while a read is failing.

The notification badge counts distinct folded notices, not their repeat counts. **Stream ready** remains on Events. A flow gap with reason `recording_changed` and no specific record marks a recording-history boundary; it does not necessarily mean records were lost.

Change the startup page under [Appearance](config-and-settings.md#settings-page); **Show trends on activity cards** there controls activity-card trends.

Use **Edit dashboard** to add, move, resize or remove cards. **Done** saves the layout. To discard edits, select **Cancel** and confirm. Layout storage has [browser requirements](feature-requirements.md#req-browser-settings).

Many cards can switch their **Display** view, such as chart, table, list or value, and their **Size**. The **Widget gallery** previews a card before you select **Add** and says how many copies are placed. The floating panel's gallery works the same way.

On a full chart, select a sample or press Enter on it to pin it; other samples are then compared with it. Select it again or press `Esc` to unpin. Sparklines do not pin.

You can place each widget at most three times. Available views and sizes depend on the widget, and resizing one card does not resize its neighbors. Removing a card offers **Undo** while the editor remains open.

A card without a value shows a dash whose tooltip says why. A card whose data the backend does not provide says so in its body.

![Dashboard editor](/doona/screenshots/en/dashboard-settings.webp)


## System status {#overview}

Check the backend on **System status** before diagnosing an unavailable feature.

The header shows engine state, **Config version**, **Uptime**, **CPU usage** and **Last reload**. Config version identifies the active configuration revision, not its `generation` number.

| Section | What to check |
| --- | --- |
| **Engine** | Engine version and build, API and instance information. Also shows start and configuration activation times and the **Base** or **Full observability** profile. |
| **Traffic counters** | Counter start time and coverage, as well as upload, download and connection counts. TCP and UDP counts are separate; the rate interval gives the measurement period. |
| **Memory** | Reported process and cgroup memory. The cgroup meter compares usage with a nonzero limit; a zero or missing limit shows no meter. |
| **Datapath** | Degradation warnings, including state database failures. With eBPF: program, hook and map checks and an attachments table. With TUN or XDP: what honk reports, such as routing state, dropped writes, XDP state and receive queues. |
| **Backend features** | Features advertised by this backend. Select an entry to open its corresponding page. |
| **Features that are off** | Each limitation's cause, the setting or startup option needed to enable it, and a link to its requirements. Includes rule and group editing, import and revision history, and geodata settings. Appears only when limitations exist. |

**Features that are off** names the cause, not only the feature. Flow recording appears as **Flows are recorded only while viewed** in demand mode, as **Flow recording is set to Off in Settings** when the runtime mode is Off, and as **Flow recording is off** when the configuration prohibits recording. **How to turn on** describes the change and links to Settings → **Temporary runtime overrides** when that switch exists.

Select **Export state JSON** to save the reported state. For absent fields or actions, see [status requirements](feature-requirements.md#req-runtime-status) and [reload, suspend and resume requirements](feature-requirements.md#req-reload-suspend).

Status cards retain their space with placeholders while loading. Loading notices show progress indicators, and meters expose their names and value text to assistive technology.

![System status](/doona/screenshots/en/system-status-meters.webp)


## Connections {#connections}

**Connections** opens on **Traffic**. Choose **List** to inspect individual connections; links to a connection or a filtered list open that tab directly.

![Traffic view](/doona/screenshots/en/connections-traffic.webp)

Select a chart point or list row to inspect the connection. Its details show the outbound, chain and matched rule when reported. In the list, select a row's rule to open **Why this route**, where you can add a rule or show the matched one. See [the outbound investigation steps](common-tasks.md#why-outbound).

When the backend reports source MAC addresses, **Group by** → **By device**, the device filter and **Top downloads** count a device's IPv4 and IPv6 connections together. In the details, select the **MAC** address to open **Name device**. The name is kept in this browser only; leave it empty to show the address again.

![Connection list](/doona/screenshots/en/connections-list.webp)

Filters also search the outbound, chain and rule. **Export CSV** exports the filtered list. Read truncation and visibility notices before interpreting an empty list; the [connection requirements](feature-requirements.md#req-connections) explain coverage and which connections you can close.

A row's add-rule icon is unavailable when the connection has no usable address or domain. **More actions** also offers **Edit matched rule's outbound settings**, **View flow**, **Only this device** and **Close connection** when supported.

**Close all** with only device and network filters targets every matching live connection, including connections opened after confirmation. An outbound, rule or text filter, a truncated list, or an exceeded bulk limit restricts closing to the listed IDs. The action skips kernel-direct connections.


## Routing log {#flows}

**Routing log** shows recorded flows in **Map** and **Records**. It depends on [flow recording](feature-requirements.md#req-flows).

![Routing map](/doona/screenshots/en/routing.webp)

Select a path in **Map**, then use its flow-count button to open the matching records. In **Records**, select a row to read its routing trace. Read the reason when a trace is incomplete. **View connection** opens the associated live connection if it still exists.

A flow's detail explains each group's choice when the backend reports it: **Member**, **Reason**, **Previous member**, **Tolerance** and the **Candidates** with their latency or score.

Select **Clear path filter** to remove the pinned path. To create a rule from a recorded flow, use the add-rule icon on its record row; the detail panel does not contain that icon.

**Recording settings** opens the recording controls. See [runtime changes](what-doona-can-change.md#change-runtime) for their scope and lifetime.


## DNS {#dns}

The available tabs depend on the backend's [query](feature-requirements.md#req-dns-query), [cache](feature-requirements.md#req-dns-cache), [recording](feature-requirements.md#req-dns-log) and configuration support. honk's [counters and list of upstreams in effect](feature-requirements.md#req-dns-counters) need honk v0.1.0-beta.8 or later.

![DNS statistics](/doona/screenshots/en/dns.webp)

| Tab | Data and actions |
| --- | --- |
| **Statistics** | Cache information, honk's **Counters** and charts of the resolution log. Without a log, cache hit rate, failure rate and outcomes come from the counters and cover everything since honk started. Select a ranked domain to filter the log. |
| **Resolution log** | Select a row for the recorded request and answer. **Export CSV** exports loaded records, not the full history. |
| **Cache** | Filter cached entries by name and record type. **Show expired** includes expired entries. Read the confirmation before deleting matches or clearing the cache. |
| **Query** | Runs a diagnostic lookup. **Automatic** under **Upstream** follows DNS routing. Follow [the query steps](common-tasks.md#dns-resolution). These lookups do not appear in the resolution log. |
| **Upstream servers** | The servers in the configuration. **Add server**, **Edit server** and **Remove server** write and apply the change; **Provider** fills the name and address. |

To create a rule from **Resolution log**, use a row's add-rule icon to create a DNS request rule for the exact domain. If DNS rules are unavailable, it opens a routing rule instead. Choose **Domain suffix** to include subdomains.

A server that a DNS rule, fallback or resolver still names cannot be renamed or removed; see the [limits](feature-requirements.md#req-dns-counters).

Cache filters support full names, suffixes, keywords and regular expressions, combined with a record type. A keyword matches anywhere: `cdn` matches `cdn.example.com`. The suffix `cdn` matches only `cdn` and names ending in `.cdn`.

Filtering also works without deletion support. **Clear filters** resets the criteria and removes the domain filter from the page URL.

When the cache reports memory-only storage, restarting clears its entries. The deletion confirmation shows the matching count, or the domain name and record type for name-based deletion. You cannot undo **Clear all cache**. **No cache entries** means the cache is empty; **No matching cache entries** means the current filters matched nothing.

![DNS cache with expired entries](/doona/screenshots/en/dns-cache-expired.webp)


## Logs {#logs}

**Logs** displays engine log records. Check [log recording requirements](feature-requirements.md#req-logs) if no records arrive.

![Engine logs](/doona/screenshots/en/logs.webp)

Use **Level** and **Module** to narrow the stream. **Pause** pauses display updates while the buffer retains only the newest records up to the page limit. **Clear** clears this page's records; **Export** downloads the received records, and **Copy record** copies one row in the same format used by **Export**.

The page marks levels below the engine's recording level as not recorded. Change the engine level through **Recording settings**; selecting a lower display filter cannot recover unrecorded messages.

A gap marker means replay could not recover some records after reconnecting. For messages from before recording began, use the [service log](service-management.md).


## Events {#events}

**Events** displays backend events, newest first. Check [event requirements](feature-requirements.md#req-events) if the stream is unavailable.

**Kind** starts at **Exclude runtime updates**. Choose **All kinds** or a specific kind, then select a row for its details and related links. **Export JSON** exports the events currently shown; **Copy record** copies one event in the export format, without the surrounding array.

The list shows **Time**, **Kind** and **Summary**. Its toolbar reports connection state, retention limit and, when available, **Resumes from the last position**. **Configuration activated** offers **View configuration** when configuration is available; **Flow records lost** can offer **View flow record** and **Recording settings**.

After reconnecting, replay can recover retained events. A gap marker means the earlier events are no longer available for replay.

</div>
