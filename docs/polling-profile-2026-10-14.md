# Indevolt Modbus polling profile — 14 October 2026

All times below use Europe/Brussels (UTC+02:00). Measurements were obtained
through Home Assistant MCP. No battery controls or polling settings were changed
during profiling; temporary DEBUG logging was restored to INFO.

## Baseline: HTTP pollers still enabled

History window: **00:20:00–00:38:28**. A subsequent short debug capture covered
approximately **00:39:07–00:40:03**.

| Configuration | Value |
| --- | --- |
| Installed integration | Indevolt Modbus 0.2.0 |
| Home Assistant | 2026.10.1 |
| Device protocol | V2.4 |
| Regular polling interval | 30 seconds |
| Fast battery power target | 5 seconds |
| Minimum request spacing | 5 seconds |

| Measurement | Result |
| --- | --- |
| Battery power state-change gaps between adjacent numeric states | Median 19.171s; minimum 10.844s; maximum 56.398s |
| Battery power unavailable episodes in history window | 3 |
| SOC state-change gaps, excluding the window's initial state | 279.414–333.300s; median 316.461s |
| Last 100 read-operation durations, including pacing/recovery | Mean 8.834s; median approximately 8.5s; p95 approximately 13.55s; maximum 14.905s |
| Successful battery read-completion gaps in short debug capture | Approximately 13–21s |
| Successful battery wire-response times in short capture | Approximately 0.32–1.20s |

Diagnostics showed timeout failures for discharge limit (1142) and bypass enable
(7266). Logs showed repeated remote TCP closures, a connection reset, and late
responses discarded as unexpected transaction IDs. Many regular fields had data
ages of several minutes. For comparison, before 0.2.0, battery state changes were
approximately eight minutes apart.

State-change gaps are **not** a count of every successful poll: unchanged values
need not produce recorder entries. Diagnostic operation durations include pacing
and connection recovery; they are **not** wire-response latency. The short capture
provides separate evidence of actual completed reads. Raw captures are not stored
here; these are summarized observations from this chat's MCP inspection.

The observed behavior is consistent with a saturated shared scheduler: fast and
regular reads alternate under load, and operations averaging roughly nine seconds
leave battery updates around eighteen seconds apart. Reconnection/recovery costs
are a likely contributor; the root cause of disconnections is not yet established.

## Intervention and planned comparison

At approximately **07:55–08:00**, the user reported having disabled **two HTTP
integrations that also polled this device**. Their identities and exact disable
times have not yet been verified. This is a potential reduction in concurrent
device traffic, not proof that HTTP polling caused the Modbus issues.

Repeat profiling around **09:30**, using a comparable recent 18-minute window.
Verify installed version, current polling settings and which integrations are
disabled before comparing. Measure battery/SOC state changes, unavailable episodes,
field ages, read-duration distributions, timeouts and reconnects. If needed, take
a bounded debug capture, then restore the previous log level. Do not alter modes,
power setpoints, polling settings or integration enablement for this comparison.

Record changes in settings, workload or device behavior as confounders. Append
the follow-up results here, including whether reduced HTTP traffic correlates with
improved latency and reliability. Do not infer causation from a single comparison.

## Follow-up after disabling HTTP pollers — 09:30

History window: **09:12:00–09:30:28** (18m 28s, matching the baseline).
Debug read completions sampled **09:31:05–09:32:14**. Installed integration 0.2.0,
HA 2026.10.1 and protocol V2.4 were unchanged. Options remained regular 30s,
fast battery 5s, request spacing 5s. No operating or polling settings were changed;
temporary debug logging was restored to INFO.

### Intervention verification

The built-in `indevolt` integration (INDEVOLT CMS-SF2000) was confirmed
`not_loaded`, disabled by the user. The registry contained only one Indevolt HTTP
entry and one active Indevolt Modbus entry. The second reported HTTP poller could
not be identified from the complete HA integration listing. `evcc_intg` remained
loaded, but that does not establish whether the EVCC backend still polls this
battery. The exact intervention and disable times therefore remain only partially
verified; no integrations were enabled or disabled during this check.

### Measurements

| Measurement | Earlier baseline | Follow-up |
| --- | --- | --- |
| Mean of last 100 read operations, including pacing/recovery | 8.834s | 8.846s |
| Median operation duration | Approximately 8.5s | 10.289s |
| p95 operation duration | Approximately 13.55s | 10.593s (nearest rank) |
| Maximum operation duration | 14.905s | 13.309s |
| Battery unavailable episodes in history window | 3 | 0 recorded |
| Diagnostic failed-register snapshot | 1142 and 7266 timeouts | Empty |
| Battery state-change cadence | Median 19.171s | Not measurable: constant 0 W |
| SOC state-change cadence | 279–333s | Not measurable: only one change, 3.6% to 3.5% |
| Battery read-completion gaps in bounded debug capture | Approximately 13–21s | 10.506, 10.653, 15.809 and 20.587s |
| Successful battery wire-response times in capture | Approximately 0.32–1.20s | 0.160–0.405s (5 reads) |

The 11 successful paired Modbus reads in the debug capture had wire-response times
of 0.160–0.487s. No failed reads appeared among those 11 coordinator completions.
The diagnostics snapshot still showed regular data ages up to **322.430s** (SOC);
battery power age was 14.359s. Unchanged recorder values must not be mistaken for
missing polls. The diagnostic rolling sample and short debug capture are separate
samples, not measurements of the entire history window.

### Connection behavior and interpretation

Repeated remote TCP closes and reconnects persisted. One illustrative sequence:

- Battery read completed at 09:31:48.277.
- Remote closed the connection at 09:31:53.293, about five seconds later.
- Reconnected at 09:31:58.316; the next read completed at 09:31:58.619.
- Remote closed again at 09:32:03.640; reconnection at 09:32:08.657 preceded a
  successful battery response at 09:32:08.862.

This is consistent with an approximately five-second idle timeout competing with
the configured five-second request spacing, followed by the recovery wrapper's
additional pacing wait. This is a strong diagnostic hypothesis, not a confirmed
firmware root cause. Current operations cluster near five or ten seconds even
though successful responses themselves take fractions of a second.

There is **no material improvement in mean operation time** after the reported
HTTP-poller reduction. Reliability indicators are better in these samples (no
recorded unavailable states, no current failed registers, smaller latency tail),
but the battery is now idle at 0 W and about 3.5% SOC, unlike the earlier active
battery. Combined with incomplete verification of the second poller and small
wire samples, this prevents attributing the differences solely to HTTP traffic.

Next investigation should focus on the connection-idle/pacing interaction. A
separately authorized trial with shorter request spacing could test that hypothesis
while holding other settings constant and measuring reconnect counts, completed
read cadence and error rates. Do not simply equate the 5s battery target with
achievable cadence: regular reads share the connection. No further follow-up was
scheduled by this one-time inspection.

## Authorized 2-second spacing experiment — 0.2.1

Released commit `420ceef` as 0.2.1 after 56 integration tests, Ruff checks and
GitHub Tests/Lint/Validate passed. Changed the default spacing to 2s and explicitly
changed this device's saved spacing from 5s to 2s. Regular interval 30s and fast
battery target 5s were preserved. Saved overrides remain preserved on upgrade.
HACS installed 0.2.1; Home Assistant Core restart was initiated around
2026-10-14T09:44:40+02:00 (not an OS reboot). Live diagnostics confirmed 0.2.1,
protocol 24 and 30/5/2 settings after recovery. No battery mode or setpoint was
changed by this experiment. The built-in HTTP Indevolt entry remained disabled.
The second reported HTTP poller remains independently unverified.

### Initial trace after startup

Explicit retained trace window: 2026-10-14T09:48:46+02:00 through
2026-10-14T09:50:04+02:00, several minutes after restart.

- 32 completed reads, all successful in this trace.
- Nine battery completions: eight gaps, median 8.761s, mean 8.685s,
  range 7.373–10.034s. The 5s target is still not achieved.
- SOC reads completed at 09:48:46.996 and 09:49:46.999: 60.003s apart.
- Matched unit-1 TCP requests/responses: 32 pairs, median wire latency 0.410s,
  mean 0.451s, range 0.199–1.427s. Battery-only wire latency: nine pairs,
  median 0.352s, range 0.208–0.920s. Other Modbus units were excluded.
- Remote closes persisted. Examples: read completion 09:49:18.185, close
  09:49:18.203, reconnect 09:49:20.226; completion 09:49:42.185, close
  09:49:42.192, reconnect 09:49:44.195. These closes immediately after successful
  responses do not fit a simple five-second idle-timeout explanation. In these
  examples reconnects fit into normal 2s pacing instead of adding a 5s recovery.

### Resumed inspection later the same day

The work was interrupted and resumed on the user's request; this is not one
continuous debug capture. At 2026-10-14T13:37:52+02:00, diagnostics still showed
0.2.1, 30/5/2 settings, no current failed fields and 100 recent read durations.
Logging was explicitly restored to INFO and verified. Continuous DEBUG logging
coverage across the interruption was not established; the later retained logs
contain INFO reconnects rather than a complete per-read trace.

| Read operation duration, including pacing/recovery | Prior 5s spacing | 2s spacing, latest 100 |
| --- | ---: | ---: |
| Mean | 8.846s | 2.427s |
| Median | 10.289s | 2.357s |
| p95, nearest rank | 10.593s | 3.068s |
| Maximum | 13.309s | 3.632s |

Mean duration is approximately 72.6% lower (3.65 times the operation throughput
if continuously busy). These durations are not wire response latency.
Snapshot battery age was 6.382s, SOC age 32.245s, and maximum field age 57.685s,
compared with SOC age 322.430s in the earlier follow-up.

Recorder window: 2026-10-14T13:19:30+02:00 through
2026-10-14T13:37:50+02:00 (18m20s). Synthetic window-start states were excluded
from cadence calculations; no pagination remained.

- Battery: 119 numeric changes, 118 gaps, median 9.348s, mean 9.264s,
  p95 10.137s, range 7.281–18.646s; no unavailable state. Values ranged
  from -1837 to 2349 W. These are state-change gaps, not every successful poll.
- SOC: 19 numeric changes, 18 gaps, median 57.181s, mean 58.117s,
  range 55.855–65.183s; no unavailable state. SOC ranged 52.7–55.4%.
- The same time window contains 46 connection-established lines explicitly
  identifying the Indevolt endpoint, with median spacing 23.807s
  (range 22.738–25.247s). Remote-close lines precede these by mostly about 2s.
  Reconnection churn therefore persists despite better throughput.

### Interpretation and next steps

The shorter pacing substantially improves operation duration and battery/SOC
freshness in both available samples. Battery updates are now roughly 8–10s,
versus the prior short trace's 10.5–20.6s and the much earlier approximately
8-minute cadence. It is not yet a reliable 5s feedback source. The serial worker
and regular requests still delay fast reads; regular polling is also closer to
one minute than its configured 30s target under this workload.

This supports keeping the authorized 2s trial in place, but does not prove the
firmware's connection-close mechanism. The later battery workload is active,
unlike the earlier 0W/3.5% SOC baseline; restart, workload, time of day and the
unverified second HTTP poller are confounders. No current failures and no recorder
unavailability do not prove that no transient read failures occurred between
samples. Recommended next work: investigate the repeatable roughly ten-request
connection lifetime using a bounded transaction trace, then evaluate scheduler
priority/regular workload before pursuing tighter battery control-loop cadence.
Do not infer control-loop stability or write latency from these read measurements.

## Connection-lifetime and scheduler investigation — 13:42–13:43

Read-only investigation of runtime behavior; settings stayed 30/5/2. Temporarily
enabled DEBUG from INFO and restored INFO after fetching the trace. Retained
window: 2026-10-14T13:42:39+02:00 through 2026-10-14T13:43:38+02:00.
25 reads completed successfully, including seven battery reads. Battery completion
gaps were 9.314, 9.214, 10.497, 9.626, 9.509 and 9.543 seconds.

### Connection closures: strong ten-response pattern

Two fully captured connections each delivered transaction IDs 1 through 10,
then closed immediately after response 10:

| Connection established | Tenth response | Register | Remote-close log | Next connection |
| --- | --- | --- | --- | --- |
| 13:42:39.930 | 13:43:01.097 | 1150 | 13:43:01.109 | 13:43:03.122 |
| 13:43:03.122 | 13:43:25.949 | 7266 | 13:43:25.958 | 13:43:28.063 |

Closure followed response completion by 12ms and 9ms, on different registers.
The next requests succeeded; neither closure caused a failed read in this trace.
The response-to-next-send gaps were 2.028s and 2.117s, close to normal 2s pacing.
This is strong evidence for a device-side ten-request connection lifetime, not
proof of the firmware mechanism or a universal guarantee. A packet capture or
firmware documentation would be needed to establish TCP initiator/policy fully.
The tmodbus log label alone is not sufficient: its clean connection_lost callback
uses the same remote-close wording even for local teardown. However, the inspected
integration only closes on unload/shutdown/probe cleanup, and the inspected client
code has no ten-request close policy. No local teardown/retry warnings appeared
in the retained trace. Local dependency source versions may differ from HA's
installed transitive dependencies; the live transaction pattern is primary evidence.

Do not proactively disconnect after nine reads or replay writes to address this:
that would add churn without evidence of a benefit. Existing reconnect handling
is effective in this sample. Monitor disconnects separately from failed operations.

### Scheduler: deadline semantics and head-of-line blocking

In coordinator.py, _read sets group.due to completion + interval (line 172),
and _run considers a fast read only once this deadline has passed (line 189).
It then enters the transport's pacing gate. Thus the fast interval represents a
wait before starting a read operation, not a completion-to-completion target.
The worker also starts a regular read even when that operation will cross the
upcoming fast deadline. A regular read cannot be preempted once started.

Concrete timeline:

- Battery completes 13:42:40.290; next eligibility is 13:42:45.290.
- Regular reads complete 13:42:42.592 and 13:42:44.946.
- Since fast is not eligible yet, a third regular read starts and completes
  13:42:47.443, already 2.153s past the fast deadline.
- Battery request sends 13:42:49.444 after transport pacing and completes
  13:42:49.604. Total battery gap: 9.314s.

There is no closure during this gap. The scheduling policy, rather than reconnect
cost, explains it directly. The fairness rule requiring at least one regular read
between battery reads is not the immediate cause here: three regular reads run.

The observed ~2.43s average operation duration permits about 0.41 requests/s.
Even the enabled regular groups alone cannot all recur every 30s at that rate;
adding battery reads every 5s requires 0.20 requests/s by itself. Increasing fast
priority necessarily slows regular fields unless fewer requests are needed.
A rough budget with 18 regular groups leaves ~0.21 requests/s for regular work,
or about 85s per regular round before reserving capacity for writes/recovery.
This is a capacity estimate, not a measured guarantee.

### Recommended implementation

1. Give fast battery polling an explicit cadence target rather than a post-read
   delay: track the intended next sample deadline, account for expected pacing
   and read duration, and reserve the next request slot before it is missed.
   Skip missed slots instead of issuing catch-up bursts. Preserve write priority.
2. Before starting a regular read, check whether it would consume the next fast
   slot. Keep fairness and a bounded regular-work budget. Test slow reads, failures,
   writes/readbacks, cancellation and missed deadlines with a controlled clock.
3. Add diagnostics for selected-group counts, per-group successful-poll gaps,
   deadline lateness, queue wait, operation duration and disconnect counts. Keep
   wire latency separate from application timing and state-change history.
4. Budget regular telemetry realistically: approximately 90–120s for the present
   workload if pursuing ~5s battery cadence at 2s spacing, with SOC optionally on
   an intermediate schedule. Reducing selected requests is another option.
   Changing regular interval alone will not fix fast deadline semantics.

A ~5s battery cadence is plausible with two ~2.4s operations per cycle, but has
little headroom for writes or slow responses. This investigation does not validate
a closed-loop controller, write latency or guaranteed 5s updates. No scheduler
code, battery controls or polling settings were changed in this investigation.

## Deadline scheduler trial — 0.2.2, 14:04–14:09

Implemented and released commit `e6beee7` as 0.2.2. Fast polling now reserves a
completion deadline using an adaptive response estimate, holds regular work that
would consume that slot, skips missed/unreachable slots, and retains write
priority plus regular-read fairness. Diagnostics include per-group successful
poll gaps, completion lateness, success/failure counts, queued explicit-job waits
and disconnect counts since worker start. The settings default remains 30s for
regular polling; saved settings are preserved on upgrade.

Validation: 58 integration tests and Ruff lint/format passed locally; GitHub
Tests, Lint and Validate all passed. Controlled-clock tests exercise paced
five-second cadence with regular progress, skipped slots after a slow read,
failure backoff and connection-loss subscription cleanup. Existing tests cover
write priority, readback, no write replay and shutdown cancellation.

HACS installed 0.2.2 and Home Assistant Core was restarted around
2026-10-14T14:03:52+02:00. At 14:06:50, diagnostics confirmed loaded 0.2.2 and
**120s regular / 5s battery target / 2s spacing**. Only the regular polling option
was changed for this trial. No battery mode or setpoints were changed. No DEBUG
logging was needed; INFO was verified in the final diagnostic snapshot.

### Successful-poll measurements

Snapshot: 2026-10-14T14:09:29+02:00, after several minutes of polling. This is a
short startup/settling trial, not a long-term reliability test. There are 19
selected read groups: one battery group and 18 regular groups.

| Metric | Result |
| --- | ---: |
| Battery successful reads | 44 |
| Measured battery gaps | 43 |
| Battery gap median | 5.083s |
| Battery gap mean | 5.231s |
| Battery gap p95 (nearest rank) | 6.228s |
| Battery gap range | 2.509–6.975s |
| Fast completion lateness median / p95 / max | 0.381 / 2.435 / 3.740s |
| Successful reads, all groups | 79 |
| Failed operations, all groups | 1 |
| Disconnect notifications since worker start | 8 |
| Current failed fields | none |

These are successful-poll gaps measured by the coordinator, including unchanged
values. They improve substantially on the 0.2.1 trace's 9.2–10.5s gaps. The target
is approximate: a delayed sample may be followed by a shorter gap to the next
scheduled slot, subject to request pacing and regular-work fairness.

All regular groups were sampled. Seventeen groups have a second successful read,
with gaps between 120.263 and 124.830s. SOC's measured gap was 124.679s. The charge
speed field (1138) timed out once during startup and then succeeded on its next
scheduled retry. Its timeout remained visible for approximately the regular retry
interval; it has only one success and therefore no successful-poll gap yet.
Battery age at the snapshot was 1.993s and SOC age 19.806s. No explicit writes or
refresh jobs were observed in the queue metrics, so command latency remains
untested on hardware.

Recorder query: 2026-10-14T14:07:30+02:00 through
2026-10-14T14:09:29+02:00. Battery returned 24 state records and SOC two, with no
unavailable states or remaining pagination. These state records are not used as
the primary cadence measurement.

### Timing interpretation and limitations

The 80 read operations had mean 1.462s, median 1.336s, p95 2.966s and maximum
4.007s. This does **not** imply a faster wire response: the scheduler now spends
some idle time waiting for a reserved slot before entering the measured read
operation, so less pacing occurs inside that operation. Successful-poll cadence
is the appropriate before/after metric. No new wire trace was collected.

The eight disconnect notifications show that the scheduler change does not remove
connection churn. Their count is not a count of failed reads: only one failed
read was recorded. This supports retaining reconnect handling rather than adding
proactive connection cycling. Firmware-level close policy remains unproven.

The live result supports the combined scheduler and 120s workload-budget change.
Because both changed together, it does not isolate their individual contribution.
The controlled-clock test independently demonstrates the deadline behavior.
Regular telemetry, including SOC, is deliberately slower. A separate SOC cadence
can be considered later if a concrete control requirement needs it; no extra
SOC polling was introduced here. Five-second feedback is still best-effort, and
this short read-only trial does not establish closed-loop stability or behavior
under sustained writes. The authorized 120/5/2 settings remain active.

## One-second spacing / three-second battery trial — 18:46–18:49

User authorized the next timing experiment. On 2026-10-14 at approximately
18:45:58+02:00, changed saved options to **120s regular / 3s battery / 1s spacing**
through the official options flow, which reloads the integration. Version remains
0.2.2; no code release or HA restart was needed. Battery mode and setpoints were
not changed. Logging remained INFO and no control writes were tested.

The pre-change snapshot was taken around 18:07, before an interruption and the
user's request to continue. Its most recent 100 battery gaps had median 5.125s,
mean 5.013s, p95 7.008s and range 2.559–7.282s. Cumulative counters showed 2803
successful battery reads and 22 failed battery operations, with 37 failed reads
across all groups and 510 disconnect notifications over the longer prior run.
These cumulative counts cannot be directly compared with a three-minute trial.
The options change reset worker counters.

At approximately 18:49:18+02:00, the new worker reported:

| Metric | Result |
| --- | ---: |
| Successful battery reads | 66 |
| Battery successful-poll gaps | 65 |
| Gap median / mean | 3.014s / 2.999s |
| Gap p95 / maximum | 3.332s / 3.584s |
| Minimum gap | 2.611s |
| Completion lateness median / p95 / maximum | 0.012s / 0.304s / 0.539s |
| Successful reads across all groups | 102 |
| Failed reads across all groups | 0 |
| Disconnect notifications | 10 |
| Current failed fields | none |

All 18 regular groups completed two successful reads. Their 18 measured gaps
ranged from 120.173 to 120.598s (median 120.313s). Battery data age was 1.061s;
SOC age was 29.270s. No explicit-job queue waits or pending control workload were
observed. The last 100 operations averaged 0.555s, median 0.407s, p95 1.415s,
maximum 1.486s. These durations exclude scheduler waiting before each operation
and include any pacing/recovery inside it; they are not wire latency.

Recorder query used the explicit window 2026-10-14T18:46:10+02:00 through
2026-10-14T18:49:20+02:00. Battery had 56 state records and no unavailable state.
SOC's window-start record was unavailable while awaiting its initial read after
reload, then became available at 18:46:48.030 and updated at 18:48:48.321.
There was no subsequent SOC unavailability in this window. Neither history
query required pagination. Successful-poll counters, not state changes, supply
the cadence figures above.

Conclusion: the 120/3/1 trial achieved roughly three-second feedback, about 40%
shorter mean gaps than the latest five-second baseline, without failed reads in
this short sample. Disconnects persist and were recovered without failed reads.
Startup SOC availability and the much shorter observation window must be kept
separate from steady-state reliability. This does not validate sustained control
writes or long-term device tolerance. The authorized **120/3/1 settings remain
active**; no further timing reduction or ongoing monitor was configured.

## Next-morning follow-up — 15 October, 09:30

Read-only MCP inspection on 2026-10-15. History window:
**2026-10-15T09:12:00+02:00 through 2026-10-15T09:30:28+02:00** (18m28s).
Diagnostics and bounded logs were fetched around 09:30:35. Version remains 0.2.2,
HA 2026.10.1; settings remain **120s regular / 3s battery / 1s spacing**.
No settings, enablement, modes, setpoints or logging levels were changed. INFO
logging was sufficient; no new wire-latency capture was taken.

The built-in Indevolt HTTP integration remains user-disabled/not_loaded. Only
one HTTP Indevolt entry and one active Modbus entry match the integration search.
EVCC remains loaded; this does not establish whether its backend polls the battery.
The second reported HTTP poller is still unverified.

### Current cadence and freshness

| Measurement | Result |
| --- | ---: |
| Latest 100 successful battery-poll gaps: mean / median | 2.999 / 3.020s |
| Battery poll gaps: p95 / maximum / minimum | 3.689 / 4.053 / 1.585s |
| Latest 100 successful SOC-poll gaps: mean / median | 120.637 / 120.403s |
| SOC poll gaps: p95 / maximum | 121.779 / 123.688s |
| Battery / SOC data age at snapshot | 1.761 / 110.970s |
| Current failed fields | none |
| Last 100 operation durations: mean / median | 0.529 / 0.409s |
| Operation durations: p95 / maximum | 1.274 / 1.495s |

Successful-poll gaps include unchanged values. These rolling samples have
separate coverage: 100 battery gaps span about five minutes, whereas 100 SOC gaps
span several hours. Read-operation durations include pacing/recovery inside the
operation, exclude scheduler waiting before it, and are not wire latency.

Recorder returned 346 battery records, including the synthetic window-start
record; excluding that record leaves 345 numeric states and 344 gaps. State-change
gap median was 3.026s, mean 3.218s, p95 5.736s, range 1.585–8.959s. There were no
unavailable states. Power ranged from -790 to -532 W. Longer state-change gaps
can reflect unchanged readings and must not be labeled missed polls.

SOC returned ten records, including the synthetic initial record; nine numeric
changes yielded eight gaps, median 120.483s, range 120.196–121.813s. There were no
unavailable states. SOC ranged from 6.5% to 11.1%. Neither query had remaining
pagination.

### Failures and connection recovery

Current worker counters show 21,992 successful and 40 failed read operations
(0.182% failed), including 15,150 successful and 27 failed battery operations
(0.178% failed), and 2,207 disconnect notifications. These are cumulative worker
counters, not counts for the 18-minute history window or guaranteed counts since
yesterday's options change. A later bootstrap warning is present in system logs,
so worker lifetime must not be assumed continuous across yesterday and today.
No explicit-job queue waits were recorded; hardware control-write behavior remains
untested by this inspection.

Within the explicit history window, the retained INFO logs contain 53 connection
establishments identifying the Indevolt endpoint. Their 52 gaps have median
19.554s, mean 20.768s, range 16.212–30.109s. Reconnect count is not failed-read
count. At 09:23:43.741, tmodbus logged one unexpected transaction-ID-8 response
and discarded it. The warning lacks an endpoint identifier; the raw MBAP header
identifies unit 1, consistent with Indevolt, but endpoint attribution is not
conclusive without a paired request trace. This bounded log window does not prove
the absence of other errors. System-log search found a bootstrap warning rather
than a current Indevolt-specific error.

### Comparison and recommendation

The roughly three-second successful polling achieved in yesterday's short trial
is still present this morning: mean 2.999s versus 2.999s then; p95 is now 3.689s
versus 3.332s. The longer run reveals occasional failures that the initial short
trial did not capture. No recorded unavailability occurred in this morning's
18-minute window, compared with three episodes in the original 0.2.0 baseline.
Original battery state-change median was 19.171s, versus 3.026s now; SOC changes
were 279–333s apart, versus about 120s now. The much earlier approximately
eight-minute battery cadence has not returned in the measured sample.

This is not an isolated test of disabling HTTP pollers: integration version,
scheduler, regular interval, fast target, request spacing and workload all changed.
The second HTTP poller remains unverified. Do not attribute the improvement solely
to reduced HTTP traffic. Retain the current timing for now; the next useful
validation is bounded control-write responsiveness with agreed operating limits,
not further read-speed reduction. Connection-loss/late-response diagnosis remains
worthwhile, but does not currently prevent near-three-second telemetry. No new
monitor was scheduled by this follow-up.

## 2026-10-15: 0.2.3 signed ACOutW and fast inverter AC power

Released integration 0.2.3 from `520c697` with vendored library correction
`199cdaf`. Both repositories were pushed and all GitHub checks passed;
local validation passed 40 library and 59 integration tests. HACS installed
0.2.3 and Home Assistant Core restarted successfully. Runtime diagnostics
confirmed version 0.2.3, loaded state, and preserved settings: regular 120 s,
fast AC power 3 s, request spacing 1 s. Register 174 is the sole fast group;
6564, SOC and 1284 are regular groups. There are 21 selected groups.

The existing entity ID `sensor.indevolt_inv_input_power` remains unchanged,
with display name “Indevolt Inverter AC power”. ACOutW reported -1176 W at
19:46:30, confirming negative values now reach HA. The live sample also showed
negative inverter AC power and positive battery discharge power. These are
asynchronous readings of different quantities, not an equality check. No raw
wire capture was taken to reproduce the exact 63609 example during this run;
that conversion and all requested int16 boundaries are covered by tests.

### Successful polls and timing

Worker startup was approximately 2026-10-15T19:45:50+02:00. The final diagnostics
snapshot was taken around 2026-10-15T19:50:48+02:00. Cumulative counters showed
156 successful group reads, zero failures and 15 disconnects. Between diagnostic
snapshots at approximately 19:47:09 and 19:50:48, counters increased by 109
successful reads, zero failures and 11 disconnects.

| Metric | Result (seconds) |
| --- | --- |
| AC successful-poll gaps, 98 gaps / 99 successes | mean 3.030, median 2.973, p95 4.147, range 1.588–4.542 |
| AC completion lateness, 98 samples | median 0.041, p95 1.191, max 1.542 |
| Battery successful-poll gaps, 2 gaps | 122.745–123.403 |
| ACOutW successful-poll gaps, 2 gaps | 123.112–123.392 |
| SOC successful-poll gap, 1 gap | 123.043 |
| Last 100 read-operation durations including pacing/recovery | mean 0.731, median 0.483, p95 1.440, max 2.913 |

At the final snapshot AC age was 1.309 s, battery 2.742 s, ACOutW 11.448 s,
and SOC 122.868 s; the current failed-field map was empty. Regular telemetry
runs a few seconds beyond the configured interval in this sample. Operation
durations are not wire response times; successful-poll gaps include scheduling
and recovery. INFO logs show repeated remote closures followed by connections
to the Indevolt endpoint. The connection issue persists despite zero failed
reads during this short observation. Logging levels were not changed.

### Recorder history versus polls

Explicit history range: `2026-10-15T19:47:09+02:00` through
`2026-10-15T19:50:48+02:00`, excluding synthetic start-boundary records.
There were 62 numeric AC state changes (-808 to -509 W), no unavailable states,
and 61 state-change gaps: median 3.021 s, mean 3.541 s, p95 6.042 s, maximum
13.108 s. That longer state-change gap does not imply missing polls: equal
consecutive values do not produce recorder state changes. Diagnostics measured
a maximum successful-poll gap of 4.542 s over the larger startup window.
ACOutW had two changes (-656 and -649 W), battery two (681 and 712 W), and SOC
one (42.8%). None became unavailable in this history window; all history results
were unpaginated/complete.

### Comparison and limitations

Immediately before deployment, 0.2.2's last 100 fast battery poll gaps averaged
3.032 s (median 3.021, p95 3.928, maximum 4.416). Its last 100 operation durations
averaged 0.599 s (median 0.407, p95 1.398, maximum 2.103). The new AC target thus
retains roughly three-second polling, with modestly greater tail latency in this
short sample. This is not evidence of a performance regression: target register,
startup workload, device load and observation windows differ. Both are much
faster than the original 0.2.0 state-change median of 19.171 s and the earlier
approximately eight-minute battery updates, but those are different metrics and
configurations. This run does not establish long-term reliability or a causal
change from disabling HTTP integrations.

Use `sensor.indevolt_inv_input_power` for the fast feedback signal, retaining
positive = AC input/charging and negative = AC output/discharging. Battery power
now intentionally updates on the regular interval. A control loop should handle
stale/unavailable feedback and tolerate the observed polling jitter. Further
connection work should measure device closures separately from scheduler delay;
this release changes decoding and the fast target, not connection recovery.
Battery mode, setpoints, timing options and integration enablement were not changed.

## 2026-10-15: 0.2.4 selectable fast polling, ACOutW benchmark

Released 0.2.4 from `c3e63ab`; all 66 local tests, lint and GitHub validation
checks passed. Installed through HACS and restarted Home Assistant. Runtime
confirmed 0.2.4 loaded and legacy settings preserved. The options schema exposed
the device sensor dropdown and collapsed Advanced polling section. Changed only
`fast_poll_sensor` to `acout_w_1284` via the official options flow. The saved
intervals remained fast 3 s, regular 120 s and request spacing 1 s. ACOutW was
already enabled. No entity IDs, battery modes or power setpoints were changed.

Diagnostics confirmed ACOutW as the sole fast group and inverter AC power (174),
battery power (6564) and SOC as regular groups. ACOutW remains selected after
this benchmark. To return to the prior target, select Inverter AC power in options.

Explicit comparison window: `2026-10-15T20:39:04+02:00` through
`2026-10-15T20:44:29+02:00` (325 seconds). Between diagnostic snapshots, counters
increased by 160 successful group reads, zero failed reads and 16 disconnects.
Since the options-triggered worker restart, totals were 175 successes, zero
failures and 17 disconnects; ACOutW accounted for 115 successes. Its last 100
gaps are a rolling subset of the worker lifetime, not every gap in the window.

| Measurement | Seconds |
| --- | --- |
| ACOutW successful-poll gaps, latest 100 | mean 3.026, median 3.020, p95 3.376, min 2.610, max 4.096 |
| ACOutW completion lateness, latest 100 | median 0.034, p95 0.618, max 1.702 |
| Inverter AC power, two regular gaps | 120.364–120.829 |
| Battery power, two regular gaps | 120.440–122.193 |
| SOC, two regular gaps | 120.675–122.402 |
| Read-operation durations including pacing/recovery, latest 100 | mean 0.607, median 0.432, p95 1.470, max 1.532 |

At the final snapshot ACOutW age was 1.877 s, inverter AC 101.153 s, battery
54.306 s and SOC 51.187 s. The current failed-field map was empty. Operation
durations include pacing/recovery and are not measured wire latency. INFO logs
still show remote closures followed by new connections to the Indevolt endpoint;
the bounded inspected Modbus log window had no WARNING/ERROR lines from
20:40 through 20:44. No debug logging was enabled.

Recorder history over the explicit window, excluding synthetic boundary records:
ACOutW had 100 numeric changes (-750 to -294 W), with median change gap 3.024 s,
p95 4.096 s and maximum 11.889 s. Repeated equal readings can explain longer
state-change gaps; these are not successful-poll gaps. Inverter AC had two numeric
changes, battery three (448–555 W), and SOC three (29.2–30.1%). None of these
entities became unavailable in the window. History returned no further pages.

Immediately before deployment, 0.2.3's last 100 fast inverter AC gaps had mean
3.069 s, median 2.969 s, p95 3.680 s and maximum 10.083 s. The earlier short
0.2.3 startup benchmark had mean 3.030 s and maximum 4.542 s. ACOutW retains
approximately the same three-second cadence. Different registers, workloads and
rolling windows prevent attributing the lower maximum to this release. This short
sample verifies target selection and cadence, not long-term reliability. Connection
closures remain a separate issue; none caused a counted read failure in this run.

## 2026-10-16 morning follow-up: sustained ACOutW polling

Read-only follow-up at approximately 09:30 Europe/Brussels. Runtime version is
0.2.4, loaded, with ACOutW (`acout_w_1284`) selected at 3 s, regular interval
120 s and request spacing 1 s. There are 21 selected groups and no pending writes
or explicit refresh reads. The built-in Indevolt HTTP entry remains user-disabled
and not loaded. The second previously reported HTTP poller could not be identified
from the available entries; EVCC remains loaded, which alone does not establish
whether its backend is polling this device. No settings or logging levels changed.

Explicit history window: `2026-10-16T09:12:00+02:00` to
`2026-10-16T09:30:00+02:00`. All results were complete without pagination; synthetic
start-boundary records were excluded from change counts and gap calculations.

| Metric | Result |
| --- | --- |
| ACOutW latest 100 successful-poll gaps | mean 3.007 s, median 3.020 s, p95 3.894 s, range 1.438–4.301 s |
| ACOutW latest 100 completion lateness samples | median 0.116 s, p95 1.022 s, max 1.364 s |
| Battery latest 100 successful-poll gaps | mean 120.644 s, median 120.425 s, p95 121.753 s, max 121.965 s |
| SOC latest 100 successful-poll gaps | mean 120.645 s, median 120.422 s, p95 121.855 s, max 122.060 s |
| Last 100 read-operation durations including pacing/recovery | mean 0.531 s, median 0.404 s, p95 1.327 s, max 1.493 s |
| ACOutW recorder changes | 258 numeric changes; 257 gaps: median 3.071 s, mean 3.537 s, p95 6.859 s, max 10.338 s |
| Battery recorder changes | 9 numeric changes; median gap 120.450 s, range 120.167–121.849 s |
| SOC recorder changes | 8 numeric changes; median gap 120.427 s, range 120.259–121.795 s |

No unavailable/unknown states were returned for these three entities in the
history window. ACOutW's final recorded change was to 0 W at 09:27:11; its remaining
unchanged tail to 09:30 is not an outage or included in numeric change-gap
statistics. Successful polls can return identical values without recorder changes.

Snapshot ages: ACOutW 0.112 s, battery power 55.319 s, SOC 51.906 s. Current
failed-field map is empty. Diagnostics also retain a 40150-second-old cached value
for register 196, which is not in any selected polling group; this does not mean
an active selected field has stalled.

Cumulative worker counters: 22099 successful group reads and 10 failures
(approximately 0.045% of attempts), with 2216 disconnects. ACOutW accounts for
14740 successes and 5 failures; battery 368 successes/0 failures; SOC 367
successes/1 failure. These are worker-lifetime totals, not failure counts for the
18-minute history window. Worker lifetime was not independently established in
this follow-up. The bounded INFO log fetch covers the entire requested window:
54 connection-establishment lines identify the Indevolt endpoint, with repeated
remote-closure lines and no Modbus WARNING/ERROR lines within the window. Generic
closure lines do not carry endpoint identity, so they are not independently counted
as exact device-specific failures. Wire latency was not measured; operation
durations include pacing/recovery and scheduler gaps are a separate metric.

Compared with the original 0.2.0 baseline, read-operation median has fallen from
approximately 8.5 s to 0.404 s, and no unavailability was observed here versus
three episodes then. Battery now deliberately runs on the 120-second regular
schedule, so its state-change cadence must not be compared as the same fast-target
metric with the original 19.171-second median (or earlier eight-minute updates).
SOC changes are around 120 seconds versus the original 279–333 seconds. ACOutW's
successful-poll cadence remains similar to the 0.2.4 installation benchmark
(median 3.020 s then and now; maximum 4.096 s then versus 4.301 s now).

The changed release, scheduler, target register, timing settings and workload all
confound attribution to removing HTTP pollers. Current performance supports keeping
the selected three-second target; remaining connection closures and rare read
failures deserve separate investigation before claiming long-term fault-free
operation. No control changes were made.

## 2026-10-17 morning follow-up: 0.2.7 after entity audit

Read-only MCP inspection around 09:30 Europe/Brussels. Runtime diagnostics confirm
0.2.7 loaded, 21 selected groups, ACOutW (`acout_w_1284`) fast target 3 s,
regular target 120 s and request spacing 1 s. No pending writes or explicit refresh
reads. Logging remains INFO; no settings, entity enablement or battery controls
were changed. The prior all-entity audit's temporary workload has ended.

The built-in Indevolt HTTP integration is still user-disabled and not loaded.
The Indevolt integration search returns only that entry and the active Modbus
entry. The second previously reported HTTP poller remains unidentified; EVCC's
HA integration is loaded, which does not prove its backend polls this battery.
The intervention therefore cannot be independently verified in full.

History range: **2026-10-17T09:12:00+02:00–2026-10-17T09:30:00+02:00**.
All three histories were complete without pagination. Synthetic window-start
records were excluded from change counts and gaps.

| Diagnostic rolling sample | Result |
| --- | --- |
| ACOutW latest 100 successful-poll gaps | mean 3.054 s, median 3.068 s, p95 4.201 s, range 1.498–4.867 s |
| ACOutW latest 100 completion-lateness samples | median 0.088 s, p95 1.166 s, maximum 2.191 s |
| Battery latest 100 successful-poll gaps | mean 120.638 s, median 120.381 s, p95 121.744 s, maximum 121.968 s |
| SOC latest 100 successful-poll gaps | mean 120.609 s, median 120.376 s, p95 121.746 s, maximum 122.114 s |
| Last 100 read-operation durations including pacing/recovery | mean 0.583 s, median 0.378 s, p95 1.421 s, range 0.161–1.737 s |

These rolling samples span different periods: 100 fast gaps cover roughly five
minutes, while 100 regular gaps cover over three hours. They are not all confined
to the 18-minute recorder window. Wire response latency was not measured; operation
durations include pacing/recovery, and poll-completion gaps also include scheduling.

Recorder observations:

- ACOutW started at 0 W and changed five times (-2, 81, 0, 74, 0 W), all between
  09:24:05 and 09:24:41. Four change gaps: median 3.278 s, maximum 26.978 s.
  The long unchanged periods do not imply missed polls.
- Battery power started at 0 W and changed three times (17, 14, 0 W). Two change
  gaps were 120.171 and 121.948 s.
- SOC started at 4.4%, then changed to 4.3% and 4.2%, 482.553 s apart. Diagnostics
  show successful polling around 120 s, so this sparse state-change cadence is
  not a scheduler delay.
- No unavailable or unknown states occurred for these entities in the window.

Snapshot ages: ACOutW 0.102 s, battery power 94.789 s, SOC 91.705 s; maximum
selected-field age 120.327 s. The current failed-field map is empty. Worker-lifetime
counters show 22646 successful group reads and 16 failures (about 0.071% of
attempts), with 2270 disconnects. ACOutW has 15101 successes / 10 failures;
battery and SOC each have 377 successes / zero failures. These cumulative counters
are not failure counts for the 18-minute window and do not establish continuous
fault-free operation.

The bounded INFO log fetch spans 08:34:53–09:30:32 and covers the requested window.
Within 09:12–09:30 there are 54 connection-establishment lines naming the Indevolt
endpoint and 54 generic remote-closure lines. Closure messages lack endpoint
identity, so they cannot independently prove an exact device-specific count.
No Modbus WARNING/ERROR, reset or timeout lines were present in that window;
the integration-specific system-log query also returned no entries. Closures and
reconnections persist even though current selected fields are healthy.

Compared with the 0.2.0 baseline, median operation duration is 0.378 s versus
approximately 8.5 s and no unavailability was recorded versus three episodes.
The current fast target is ACOutW, not battery power. Battery deliberately runs
near 120 s, so its cadence is not directly comparable with the original fast-battery
19.171 s state-change median or the earlier approximately eight-minute updates.
Current regular polling is much more timely than that eight-minute observation,
but the metrics and configuration differ. Fast ACOutW polling remains broadly
similar to yesterday's 3.020 s median; today's 3.068 s median and 4.867 s maximum
do not alone establish a regression.

Release, scheduler, spacing, fast target, enabled workload and battery operating
conditions have all changed since the baseline. The battery was mostly idle near
4% SOC today. These confounders prevent attributing improvements to removal of
HTTP pollers. Keep the current timing settings; investigate remote closures and
occasional cumulative failures separately if further reliability work is needed.
No debug logging or new follow-up was enabled by this inspection.

## 2026-10-18 morning follow-up: stable configured cadence

Read-only MCP inspection around 09:30 Europe/Brussels. Runtime 0.2.7 is loaded;
ACOutW remains the fast target at 3 s, regular polling 120 s and request spacing
1 s. There are 21 selected groups, no pending writes/explicit refresh reads, and
logging remains INFO. No controls, polling settings, integration enablement or
logging levels were changed.

The official Indevolt HTTP entry remains user-disabled/not loaded. The Indevolt
search returns only that entry and the active Modbus entry. The second reported
HTTP poller is still unidentified. EVCC's HA entry remains loaded, which does not
establish whether its backend polls this device.

Explicit recorder range: `2026-10-18T09:12:00+02:00` through
`2026-10-18T09:30:00+02:00`. All three responses were complete, without pagination.
Synthetic start-boundary states were excluded from change counts and gaps.

| Diagnostic metric, latest 100 samples | Result |
| --- | --- |
| ACOutW successful-poll gaps | mean 2.993 s; median 3.021 s; p95 3.830 s; range 1.433–4.258 s |
| ACOutW completion lateness | median 0.104 s; p95 1.134 s; maximum 1.547 s |
| Battery successful-poll gaps | mean 120.652 s; median 120.383 s; p95 121.861 s; maximum 123.332 s |
| SOC successful-poll gaps | mean 120.631 s; median 120.377 s; p95 121.759 s; maximum 123.336 s |
| Read-operation duration including pacing/recovery | mean 0.602 s; median 0.416 s; p95 1.431 s; range 0.185–1.699 s |

The fast rolling sample spans about five minutes; regular samples span over
three hours. They are not identical to the recorder window. Wire latency was not
measured. Operation durations include pacing/recovery, whereas completion gaps
also reflect scheduling; neither should be relabeled as wire-response latency.

Recorder findings:

- ACOutW: 74 numeric changes, -22 to 248 W; 73 gaps with median 3.063 s,
  p95 6.391 s and maximum 55.090 s. The final change was to 0 W at 09:17:02;
  the unchanged tail to 09:30 is not evidence of an outage.
- Battery: five numeric changes, -169 to 23 W; four gaps with median 120.535 s
  and range 120.228–121.452 s. Last change to 0 W at 09:20:28.
- SOC: three changes within 3.8–4.0%; two gaps of 120.370 and 121.598 s.
  Last change was to 4.0% at 09:16:31.
- No unavailable or unknown states appeared for these three entities.

Unchanged successful readings need not create recorder changes. In particular,
55-second change gaps and long constant tails do not establish missing polls.
Snapshot ages were ACOutW 2.610 s, battery 3.891 s and SOC 0.409 s; maximum
selected-field age 117.039 s. The current failed-field map is empty.

Worker counters: 24889 successful reads, nine failures (about 0.036% of attempts)
and 2492 disconnects. ACOutW accounts for 16593 successes/seven failures;
battery and SOC each have 415 successes/zero failures. Today's failure counter
is lower than yesterday's 16, so these counters must not be subtracted across
snapshots or interpreted as a continuous worker lifetime. A reset/reload/restart
or equivalent counter reset occurred; its timing was not independently verified.
These totals cannot identify failures within the 18-minute recorder window.

The bounded INFO log sample spans 08:34:55–09:30:23, covering the requested window.
Within 09:12–09:30 it contains 54 connection-establishment lines identifying the
Indevolt endpoint and 54 generic remote-closure lines. Generic closure messages
lack endpoint identity, so their device-specific count is not independently
confirmed. No Modbus WARNING/ERROR, reset or timeout lines appeared in this window.
Closures therefore persist despite healthy current reads.

The 3.021 s fast median and approximately 120.4 s regular medians remain close
to configured targets and yesterday's results. Median read-operation duration
is 0.416 s versus the original approximately 8.5 s, with no observed unavailability
versus three baseline episodes. However, ACOutW is now fast and battery is regular:
the original battery state-change median of 19.171 s and earlier approximately
eight-minute updates are different metrics/configurations, not direct fast-target
comparisons. Current regular completed reads are around two minutes.

Changed software, scheduler, timing settings, selected register and mostly idle
low-SOC workload prevent causal attribution to the HTTP-poller reduction. Keep the
current timing settings; investigate recurrent closures and occasional failures
separately if more reliability work is desired. No new monitoring was scheduled.

## 2026-10-19 morning follow-up: idle battery, polls still current

Read-only MCP check around 09:30 Europe/Brussels. Runtime 0.2.7 remains loaded,
with ACOutW fast target 3 s, regular target 120 s, spacing 1 s and 21 groups.
No queued writes/explicit refresh reads. Logging remains INFO. The official
Indevolt HTTP entry remains user-disabled/not loaded. Only that entry and Modbus
appear in the Indevolt integration search; the second reported HTTP poller remains
unidentified. EVCC's HA entry is loaded, which does not verify backend polling.
No controls, settings, enablement or logging levels were changed.

Explicit history range: `2026-10-19T09:12:00+02:00` through
`2026-10-19T09:30:00+02:00`. Responses were complete without pagination. ACOutW
and battery power remained at 0 W throughout; SOC changed once from 4.7% to 4.6%
at 09:22:36. No unavailable/unknown states occurred. Excluding the synthetic
start-boundary records leaves no pair of changes for any entity, so state-change
cadence cannot be measured today. Constant state is not evidence of missed polls.

| Diagnostic rolling sample, latest 100 | Result |
| --- | --- |
| ACOutW successful-poll gaps | mean 3.012 s; median 3.016 s; p95 3.896 s; range 1.574–4.399 s |
| ACOutW completion lateness | median 0.096 s; p95 1.170 s; maximum 1.441 s |
| Battery successful-poll gaps | mean 120.615 s; median 120.379 s; p95 121.857 s; maximum 122.098 s |
| SOC successful-poll gaps | mean 120.600 s; median 120.369 s; p95 121.660 s; maximum 121.901 s |
| Read-operation durations including pacing/recovery | mean 0.590 s; median 0.435 s; p95 1.441 s; range 0.155–1.585 s |

The fast rolling sample spans about five minutes and regular samples over three
hours; these are not the same window as recorder history. Wire latency was not
measured. Operation duration includes pacing/recovery, and successful completion
gaps include scheduling. Neither is a wire-response measurement.

Snapshot ages: ACOutW 2.396 s, battery 0.757 s, SOC 116.086 s, maximum selected
field 116.086 s. Current failed-field map is empty. Worker counters: 24147
successes, 39 failures (about 0.161% of attempts), 2419 disconnects. ACOutW has
16095 successes/14 failures; battery 403/1; SOC 402/1. Success and disconnect
counts are lower than yesterday, indicating a counter-lifetime discontinuity;
do not subtract across days or attribute all 39 failures to this 18-minute window.
A retained HA bootstrap warning also mentions this integration among many entries
awaiting setup; it is not a current Modbus-specific error.

The INFO log fetch spans 08:35:36–09:30:21. Within 09:12–09:30, 54 connection
establishments name the Indevolt endpoint and 53 generic remote-closure lines
appear. Generic closures do not identify the endpoint independently. No Modbus
WARNING/ERROR, reset or timeout lines appeared in the requested window.

Fast and regular successful-poll medians remain close to their configured targets
and yesterday's 3.021 s / approximately 120.4 s results. Median operation duration
is 0.435 s versus the original approximately 8.5 s; no unavailability was recorded
versus three baseline episodes. Battery is now deliberately regular, so its
120-second completed polls are not a direct comparison with the original fast
battery's 19.171-second state-change median or earlier approximately eight-minute
updates. Software, scheduler, spacing, target register and operating workload
have changed; the idle low-SOC battery is another confounder. Improvements cannot
be attributed solely to disabling HTTP pollers.

Keep current polling settings. Recurrent closures and worker-lifetime failures
remain worth investigating separately; today's window does not establish
long-term fault-free behavior. No new follow-up was scheduled by this inspection.

## 2026-10-20 midday follow-up

Read-only MCP inspection around 12:03 Europe/Brussels. Runtime 0.2.7 loaded;
ACOutW fast target 3 s, regular target 120 s, spacing 1 s, 21 selected groups,
no pending writes/explicit refresh reads, logging INFO. No settings, controls,
entity/integration enablement or logging levels were changed. The official HTTP
Indevolt entry remains user-disabled/not loaded. The second reported HTTP poller
is still unidentified; EVCC's HA entry remains loaded, which does not establish
backend battery polling.

Explicit history window: `2026-10-20T11:45:00+02:00` through
`2026-10-20T12:03:00+02:00`. All three results were complete without pagination;
synthetic window-start records were excluded from change/gap calculations.

| Latest 100 diagnostic samples | Result |
| --- | --- |
| ACOutW successful-poll gaps | mean 3.032 s; median 3.021 s; p95 4.034 s; range 1.587–4.709 s |
| ACOutW completion lateness | median 0.103 s; p95 1.134 s; maximum 1.794 s |
| Battery successful-poll gaps | mean 120.616 s; median 120.419 s; p95 121.699 s; maximum 121.909 s |
| SOC successful-poll gaps | mean 120.605 s; median 120.371 s; p95 121.704 s; maximum 122.499 s |
| Read-operation durations including pacing/recovery | mean 0.578 s; median 0.419 s; p95 1.429 s; range 0.170–1.637 s |

Fast-gap samples cover roughly five minutes; regular samples span more than three
hours. They do not share the recorder window. Operation duration includes pacing
and recovery; successful-poll gaps also include scheduling. Wire-response latency
was not measured and cannot be inferred directly from these durations.

Recorder: ACOutW changed 186 times (-235 to 60 W), with 185 change gaps: median
3.084 s, p95 6.703 s, maximum 176.802 s. Its final change was to 0 W at 12:00:37.
Battery changed nine times (0–229 W), with eight gaps: median 120.394 s, range
120.173–121.699 s. SOC started at 7.4% and changed five times through 7.3–6.6%,
with four gaps: median 120.370 s, range 120.214–121.292 s. No unavailable or
unknown states were returned. Identical successful readings need not produce
recorder changes, so the long ACOutW change gap alone does not demonstrate an
outage. The rolling diagnostic sample does not reconstruct every poll throughout
the entire history window.

Snapshot ages: ACOutW 2.834 s, battery 0.326 s, SOC 117.985 s; maximum selected
field age 117.985 s. Current failed-field map is empty. Worker totals: 28336
successful reads, 58 failures (about 0.204% of attempts), 2841 disconnects.
ACOutW has 18862 successes/35 failures; battery 474/1; SOC 473/1. These totals
are not failures within the 18-minute window. Daily worker continuity was not
verified, so cross-day subtraction is inappropriate. A retained HA bootstrap
warning includes Indevolt among many integrations awaiting setup; it does not
establish a current Modbus-specific failure.

The INFO log fetch covers 11:07:52–12:03:22. Within the requested window there
are 53 connection-establishment lines identifying the Indevolt endpoint and 53
generic remote-closure lines. Generic closure messages lack endpoint identity.
No Modbus WARNING/ERROR, reset or timeout lines appeared in the window. Repeated
connection closures therefore remain observable despite healthy current reads.

Cadence remains broadly stable versus yesterday (fast median 3.016 s, regular
approximately 120.4 s). Median operation duration is 0.419 s versus the original
approximately 8.5 s; no unavailability was recorded versus three baseline episodes.
Battery now intentionally runs on the regular 120-second schedule, so this is not
a like-for-like comparison with the original fast-battery state-change median of
19.171 s or the earlier approximately eight-minute updates. Current regular
successful reads are around two minutes. Unlike yesterday's idle battery, today
included low-SOC discharge. Changes in workload, release, scheduler, fast target
and timing settings prevent attributing improvements solely to HTTP-poller removal.

Recommendation: retain current timing settings. Investigate recurrent closures
and cumulative failures separately before claiming long-term fault-free operation.
No debug logging or new follow-up was enabled by this inspection.

## 2026-10-21 morning follow-up: brief ACOutW unavailability

Read-only MCP inspection around 09:30 Europe/Brussels. Runtime 0.2.7 remains
loaded with ACOutW fast target 3 s, regular target 120 s, request spacing 1 s,
21 groups, no queued writes/explicit refresh reads, and INFO logging. Official
Indevolt HTTP remains user-disabled/not loaded; only it and Modbus appear in the
Indevolt integration search. The second reported HTTP poller remains unidentified.
EVCC's HA entry is loaded, which does not establish backend device polling.
No controls, settings, enablement or logging levels were changed.

Explicit recorder range: `2026-10-21T09:12:00+02:00` through
`2026-10-21T09:30:00+02:00`. All responses were complete without pagination.
Synthetic start-boundary records were excluded from change/gap calculations.

**One ACOutW unavailable episode:** numeric 63 W at 09:13:05.684, unavailable at
09:13:10.440, then 66 W at 09:13:16.025. Recorded unavailable duration was
**5.585 seconds**, with automatic recovery. At 09:13:11.209, tmodbus warned that
it discarded an unexpected transaction-ID-2 response (unit 1, function 3, value
0x0041). This is temporally consistent with a delayed/unmatched response, but
without paired request timing it does not establish wire latency or root cause.
Battery power and SOC had no unavailable or unknown states.

| Latest 100 diagnostic samples | Result |
| --- | --- |
| ACOutW successful-poll gaps | mean 3.021 s; median 3.020 s; p95 3.953 s; range 1.687–4.588 s |
| ACOutW completion lateness | median 0.116 s; p95 1.130 s; maximum 1.562 s |
| Battery successful-poll gaps | mean 120.578 s; median 120.372 s; p95 121.741 s; maximum 122.415 s |
| SOC successful-poll gaps | mean 120.609 s; median 120.414 s; p95 121.744 s; maximum 122.010 s |
| Read-operation durations including pacing/recovery | mean 0.627 s; median 0.452 s; p95 1.440 s; range 0.150–1.593 s |

Fast rolling samples cover roughly five minutes and therefore do not include the
09:13 incident. Regular samples cover over three hours. Operation durations
include pacing/recovery; poll-completion gaps include scheduling. Wire-response
latency was not measured. The recent fast maximum is not the worst gap across
the entire recorder window.

ACOutW had 191 numeric changes (0–197 W), plus the unavailable transition.
There were 189 gaps between adjacent numeric changes, excluding transitions into
and out of unavailable: median 3.078 s, p95 8.191 s, maximum 11.324 s. Final
change was to 0 W at 09:24:09. Battery had nine numeric changes (-131 to 23 W),
eight gaps with median 120.316 s and range 120.178–121.605 s. SOC started at
3.8%, changed six times within 3.9–4.3%, and ended at 4.2%; five gaps had median
120.504 s and maximum 240.944 s. Unchanged successful values need not create
recorder changes, so state-change gaps are not a count of every successful poll.

Snapshot ages: ACOutW 0.586 s, battery 16.471 s, SOC 10.430 s; maximum selected
field age 120.763 s. Current failed-field map is empty. Worker totals: 18032
successful group reads, 15 failures (about 0.083% of attempts), 1806 disconnects.
ACOutW has 12017 successes/11 failures; battery 301/0; SOC 300/1. Counters are
lower than yesterday, so worker continuity is broken; do not subtract across
snapshots or treat these as counts within the 18-minute window. A retained HA
bootstrap warning mentions this integration among many others awaiting setup;
it is not evidence of a current Modbus-specific setup failure.

The bounded INFO log fetch spans 08:34:59–09:30:21 and covers the requested
window. It contains 53 connection-establishment lines naming the Indevolt endpoint,
53 generic remote-closure lines, and the unexpected-response warning above.
Generic closure messages lack independent endpoint identification. No other
Modbus WARNING/ERROR, reset or timeout lines appeared in the requested window.

Current successful-poll cadence remains near the configured targets and recent
checks, but this window is not fault-free: one brief ACOutW outage occurred versus
none in the previous daily samples and three in the original baseline. Median
operation duration is 0.452 s versus approximately 8.5 s in 0.2.0. Current battery
polls intentionally run around 120 s; this is not a like-for-like comparison with
the original fast-battery state-change median of 19.171 s or the earlier roughly
eight-minute updates. Release, scheduler, selected target, timing settings and
low-SOC charging workload differ. Improvements cannot be attributed solely to
removal of HTTP pollers.

Keep current timing settings. The observed dropout makes stale/unavailable
feedback handling important for control consumers; a separate targeted request/
response capture during a recurrence would help distinguish device delay from
transaction/recovery handling. No new follow-up or debug logging was enabled.
