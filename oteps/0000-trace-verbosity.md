# Trace Verbosity

Introduce an optional `Verbosity` parameter on span creation and `Tracer.Enabled`, and a per-scope `TracerConfig.verbosity` threshold, so instrumentation can mark spans as more or less essential and Application Owners can choose how much detail their traces carry without breaking the trace tree.

## Motivation

Logs have severity and `LoggerConfig.minimum_severity` ([spec#4612](https://github.com/open-telemetry/opentelemetry-specification/pull/4612)). Metrics have the `OptIn` advisory parameter ([spec#4809](https://github.com/open-telemetry/opentelemetry-specification/pull/4809)). Events are moving towards severity-based opt-in ([spec#5345](https://github.com/open-telemetry/opentelemetry-specification/issues/5345), [semconv#4237](https://github.com/open-telemetry/semantic-conventions/issues/4237)). Traces only have `TracerConfig.enabled` ([spec#3877](https://github.com/open-telemetry/opentelemetry-specification/pull/3877)), which turns a whole instrumentation scope on or off.

As a result, default auto-instrumentation emits every span it can produce. A single `GET /orders` trace can contain the `SERVER` span, several middleware spans, `CLIENT` spans for calls to other services and the database, and DNS lookup and TCP connect spans for each of those calls. Each of those is useful in some situation, for example during an incident, but most of the time, engineers need the spans that show how the request moves between components: `SERVER`, `CLIENT`, `PRODUCER` and `CONSUMER`. The internal steps in between are detail.

Without a way to say "this span is detail", every ecosystem has invented its own switches, with different names, granularity and defaults. Users who run services in several languages have to learn each of them.

Semantic Conventions hit the same gap: they cannot mark a span as optional ([semconv#4236](https://github.com/open-telemetry/semantic-conventions/issues/4236)), because the Tracing API has nothing to map that to.

This has been proposed several times since 2021 ([OTEP #158](https://github.com/open-telemetry/oteps/pull/158), [spec#3205](https://github.com/open-telemetry/opentelemetry-specification/issues/3205), [spec#3983](https://github.com/open-telemetry/opentelemetry-specification/issues/3983), [semconv#4236](https://github.com/open-telemetry/semantic-conventions/issues/4236)). None of these were rejected on design; they went stale. A summary of those discussions is available at [julianocosta89/otel-span-verbosity](https://github.com/julianocosta89/otel-span-verbosity).

### Relationship to the Instrumentation Stability API

[OTEP #5399](https://github.com/open-telemetry/opentelemetry-specification/pull/5399) introduces a `Stability` parameter on spans, instruments and log records, and a `minimum_stability` threshold. Stability and verbosity describe two independent properties of a span:

* **Stability**: can the span's name and attributes change without a major version bump of the instrumentation?
* **Verbosity**: how much does an engineer need the span on an everyday trace?

A DNS lookup span can be `Stable` and still be detail. An experimental framework span can be `Development` and still be essential. Neither property can be derived from the other, and graduating a span from `Development` to `Stable` must not force a decision about its verbosity (and vice versa).

The two proposals SHOULD share a mechanism: both are metadata the instrumentation passes at span creation, both values come from Semantic Conventions, both are compared against a configured threshold, and both use the same suppression behavior. This OTEP is written so that it can land together with OTEP #5399 or on its own.

## Explanation

### For instrumentation authors

When starting a span, an instrumentation library MAY pass a `Verbosity`:

| Level        | Value   | Meaning                                                                                                               |
|--------------|---------|-----------------------------------------------------------------------------------------------------------------------|
| (unset)      | `0`     | The instrumentation did not declare a verbosity. The span is treated as `NORMAL`.                                     |
| `BASIC`      | `10`    | The span is needed to understand the shape of a request, such as each call it receives or makes to another component. |
| `NORMAL`     | `20`    | The span is useful on most traces.                                                                                    |
| `DETAILED`   | `30`    | The span gives low-level detail that is mostly useful when investigating a specific problem.                          |

```go
// Incoming call: always useful
ctx, span := tracer.Start(ctx, "GET /orders",
    trace.WithSpanKind(trace.SpanKindServer),
    trace.WithVerbosity(trace.VerbosityBasic),
)

// Middleware: useful on most traces
ctx, mw := tracer.Start(ctx, "middleware - auth",
    trace.WithVerbosity(trace.VerbosityNormal),
)

// Connection detail: only when asked for
if tracer.Enabled(ctx, trace.WithVerbosity(trace.VerbosityDetailed)) {
    ctx, dns := tracer.Start(ctx, "dns.lookup",
        trace.WithVerbosity(trace.VerbosityDetailed),
    )
    // ...
    dns.End()
}
```

Which level a span gets is decided by Semantic Conventions for spans they define, and by the instrumentation author for library-specific spans. This OTEP does not prescribe levels based on span kind, but the following non-normative guidance is meant to help ecosystems pick levels consistently:

* `BASIC`: spans for each call the request receives from, or makes to, another component. For example `SERVER` and `CONSUMER` spans, the outermost `CLIENT` or `PRODUCER` span for a call to another service, database or message broker, and the root span of a scheduled job.
* `NORMAL`: spans that show how the request moves inside the component. For example middleware, controller or handler spans, template rendering, and `CLIENT` spans nested below another `CLIENT` span for the same logical operation, such as the HTTP span of a database driver that talks HTTP, or one attempt of a retried call.
* `DETAILED`: connection and protocol detail. For example DNS lookup, TCP or TLS connect, waiting for a connection from a pool, and fetching individual rows or pages of a result.

### For Application Owners

Each `Tracer` has a `verbosity` threshold in its `TracerConfig`. Spans whose verbosity is above the threshold are not recorded. Spans that do not declare a verbosity are treated as `NORMAL`. The threshold defaults to `NORMAL`, so with the default configuration no span is suppressed unless its instrumentation marks it `DETAILED`.

Using an environment variable, applied to every `Tracer` (whether to add one is an [open question](#open-questions)):

```shell
OTEL_TRACES_VERBOSITY=detailed
```

Using declarative configuration, per instrumentation scope. This example lowers the threshold only for an instrumentation library that has adopted verbosity, and raises it for another:

```yaml
tracer_provider:
  tracer_configurator/development:
    tracers:
      - name: io.opentelemetry.spring-webmvc-6.0
        config:
          verbosity: basic
      - name: io.opentelemetry.netty-4.1
        config:
          verbosity: detailed
```

For the `GET /orders` example:

| Span                                       | Declared verbosity   | `basic`     | `normal`    | `detailed`   |
|--------------------------------------------|----------------------|-------------|-------------|--------------|
| `GET /orders` (SERVER)                     | `BASIC`              | recorded    | recorded    | recorded     |
| `middleware - auth`                        | `NORMAL`             | —           | recorded    | recorded     |
| `SELECT orders` (CLIENT)                   | `BASIC`              | recorded    | recorded    | recorded     |
| `dns.lookup`                               | `DETAILED`           | —           | —           | recorded     |
| `tcp.connect`                              | `DETAILED`           | —           | —           | recorded     |
| `calculateDiscount` (manual, no verbosity) | unset (as `NORMAL`)  | —           | recorded    | recorded     |

When `middleware - auth` is not recorded, `SELECT orders` becomes a child of `GET /orders`. The trace stays connected.

Spans that do not declare a verbosity, including spans created by application code, are suppressed at `basic`. Application Owners who lower the threshold for every `Tracer` and want to keep their own spans can keep the application's scope at `normal`, or mark the spans `BASIC` in their code.

While instrumentation libraries are adopting verbosity, Application Owners SHOULD lower the threshold to `basic` per scope, for the libraries that have adopted it, rather than for every `Tracer`. A threshold of `basic` on a library that has not adopted verbosity suppresses all of its spans, including its `SERVER` and `CLIENT` spans (see [Corner cases](#corner-cases)).

## Internal details

### API

#### `Verbosity`

`Verbosity` is an integer-backed value. The API MUST define the named values `BASIC` (`10`), `NORMAL` (`20`) and `DETAILED` (`30`). The value `0` means unspecified, and the SDK treats it as `NORMAL`. The gaps between named values leave room to define additional levels in the future without renumbering the existing ones.

#### Span creation

[Span creation](../specification/trace/api.md#span-creation) SHOULD accept an optional `Verbosity` parameter. If it is not provided, the verbosity is unspecified (`0`).

The verbosity is not recorded on the span and is not exported.

#### `Tracer.Enabled`

[`Tracer.Enabled`](../specification/trace/api.md#enabled) SHOULD accept an optional `Verbosity` parameter, so instrumentation can skip expensive work for spans that would not be recorded.

### SDK

#### `TracerConfig.verbosity`

[`TracerConfig`](../specification/trace/sdk.md#tracerconfig) gets a new parameter:

* `verbosity`: the highest `Verbosity` that is recorded by the `Tracer`.

  If not explicitly set, `verbosity` MUST default to `NORMAL` (`20`).

Because `TracerConfig` is computed per scope by the `TracerConfigurator`, Application Owners can set different thresholds for different instrumentation libraries.

#### Span creation

The effective verbosity of a span is the `Verbosity` passed at span creation, or `NORMAL` (`20`) if it is unspecified (`0`).

When asked to create a span whose effective verbosity is greater than `TracerConfig.verbosity`, the SDK MUST behave as a [No-op Tracer](../specification/trace/api.md#behavior-of-the-api-in-the-absence-of-an-installed-sdk) for that call. It returns a non-recording `Span` that wraps the `SpanContext` of the parent `Context` unchanged. It MUST NOT generate a new span ID, call the `Sampler`, or call any `SpanProcessor`.

Treating an unspecified verbosity as `NORMAL` follows how [OTEP #5399](https://github.com/open-telemetry/opentelemetry-specification/pull/5399) treats an unspecified `Stability` as `Stable`: telemetry that declares nothing gets the default level. Because the threshold also defaults to `NORMAL`, spans from instrumentation that has not adopted verbosity are recorded unless the Application Owner lowers the threshold to `BASIC`.

This is the same behavior as a disabled `Tracer` (`TracerConfig.enabled = false`), applied per span instead of per scope. Children of a suppressed span are parented to the nearest recorded ancestor, as described in [spec#3867](https://github.com/open-telemetry/opentelemetry-specification/issues/3867).

A suppressed span leaves no information behind: backends cannot tell that spans were skipped between a recorded child and its recorded ancestor. See [Future possibilities](#future-possibilities).

#### `Enabled`

[`Tracer.Enabled`](../specification/trace/sdk.md#enabled) is the API that instrumentation calls to ask whether the `Tracer` is enabled for the given arguments. It does not call the `Sampler`, so returning `true` does not guarantee that the span will be recorded. It already returns `false` when there are no registered `SpanProcessor`s or when `TracerConfig.enabled` is `false`. Those conditions are unchanged: a disabled `Tracer` returns `false` for every verbosity.

This OTEP adds one more condition. `Tracer.Enabled` MUST also return `false` when the effective verbosity of the call is greater than `TracerConfig.verbosity`. As for span creation, the effective verbosity is the `Verbosity` the caller passes, or `NORMAL` if the caller passes none.

#### Configuration

* Declarative configuration: add `verbosity` to the tracer config schema used by `tracer_configurator/development`.
* Configuration accepts the named values `basic`, `normal` and `detailed` only, not integers. This matches how `SeverityNumber` is represented in declarative configuration, and keeps configuration from depending on numeric gaps before levels are defined for them.
* Environment variable: see [Open questions](#open-questions).

### Interaction with other controls

* `TracerConfig.enabled = false` takes precedence: a disabled `Tracer` records nothing regardless of verbosity.
* Sampling happens after the verbosity check. A span suppressed by verbosity never reaches the `Sampler`.
* With OTEP #5399, a span is recorded only if it passes both checks:

| Span `Stability`   | Span `Verbosity` vs threshold   | Result        |
|--------------------|---------------------------------|---------------|
| meets minimum      | within threshold                | recorded      |
| meets minimum      | above threshold                 | suppressed    |
| below minimum      | within threshold                | suppressed    |
| below minimum      | above threshold                 | suppressed    |

### Corner cases

* **Suppressed root spans.** If a span with no valid parent is suppressed, its children each start a new trace. Semantic Conventions and instrumentation authors SHOULD NOT mark spans that commonly start a trace (for example `SERVER` and `CONSUMER` spans, or scheduled jobs) above `BASIC`. The SDK does not treat spans with no valid parent differently. Doing so would let background operations with no parent, such as connection pool keepalives, DNS cache refreshes or I/O after the response is sent, bypass suppression, and would require `Tracer.Enabled` to take a `Context` to stay consistent with span creation.
* **`basic` on instrumentation that has not adopted verbosity.** All spans from that instrumentation are treated as `NORMAL`, so a threshold of `basic` suppresses all of them, including `SERVER` and `CLIENT` spans. When a suppressed `SERVER` span has no remote parent, the `BASIC` spans below it from other instrumentation each start a new trace. Setting `basic` for every `Tracer` is therefore only safe once the instrumentation in use has adopted verbosity. Until then, Application Owners lower the threshold per scope.
* **Unknown values.** An instrumentation built against a newer API version may pass a level the SDK does not have a name for. The SDK compares the integer value, so the span is handled consistently.
* **Changing thresholds at runtime.** As with `enabled`, changes to `verbosity` MUST eventually be visible, but do not need to be visible immediately.

### Semantic Conventions

The Trace API mostly passes through what Semantic Conventions define for a span, so the API's `Verbosity` values SHOULD map 1:1 to the property Semantic Conventions adopt for spans. [semconv#4236](https://github.com/open-telemetry/semantic-conventions/issues/4236) is replacing signal-level `requirement_level` with signal-specific advisories, such as a `metric_advisory` with `opt_in` that matches the Metrics API. The final shape for spans is to be decided together with that issue.

This OTEP proposes that the span equivalent carries three levels, for example `span_advisory: { verbosity: basic | normal | detailed }`, independent of `stability`. A boolean `opt_in` would only express the boundary between `NORMAL` and `DETAILED` (on by default or opt-in). It could not express the main use case of this OTEP, which is letting users trim spans that are on by default (see [Alternatives considered](#alternatives-considered)). Many of the spans affected, such as middleware spans, are library-specific and not defined by Semantic Conventions, so instrumentation authors need the levels regardless. Weaver could generate helpers that pass the verbosity when starting the span.

## Trade-offs and mitigations

* **Default output changes when instrumentation adopts verbosity.** Spans that instrumentation marks as `DETAILED` stop being recorded under the default threshold. Users who rely on them need to raise the threshold.
  *Mitigation*: instrumentation documents newly marked spans in release notes, and the change is a one-line configuration (`verbosity: detailed`). Instrumentation that is already `1.x` would treat marking an existing span as `DETAILED` as a breaking change.
* **Partial adoption makes a global `basic` unsafe.** Unspecified verbosity is treated as `NORMAL`, so with the default threshold nothing changes until instrumentation libraries pass a verbosity. But a user who lowers the threshold to `basic` for every `Tracer` loses all spans from instrumentation that has not adopted verbosity, and from application code that does not declare one.
  *Mitigation*: during adoption, users lower the threshold per scope, only for libraries that have adopted verbosity, and keep the application's scope at `normal` (see [Corner cases](#corner-cases)). Per-scope `enabled = false` remains available for instrumentation that has not adopted verbosity yet. A permanent rule that never suppresses unspecified verbosity was rejected: it would only serve the adoption period, and would leave users with no way to drop spans that do not declare a level.
* **Span-derived metrics lose suppressed operations.** A span suppressed by verbosity is not sampled out: it is never created and has no adjusted count. Metrics derived from spans, in the SDK or in the Collector, cannot include or extrapolate suppressed spans, and lowering the threshold removes those operations from span-derived metrics.
  *Mitigation*: document that verbosity suppression is not sampling. Recorded spans keep their normal sampling information, so extrapolation for them is unaffected. Operations that need span-derived metrics should be marked at a level users keep, or covered by metrics emitted directly by the instrumentation.
* **Three levels may not fit every case.**
  *Mitigation*: the integer gaps allow levels to be added later without breaking existing configuration or instrumentation.

## Prior art and alternatives

### Prior art

* Logs: `SeverityNumber` and `LoggerConfig.minimum_severity` ([spec#4612](https://github.com/open-telemetry/opentelemetry-specification/pull/4612)). Unlike this OTEP, log records with an unspecified severity bypass `minimum_severity` filtering. [spec#5373](https://github.com/open-telemetry/opentelemetry-specification/issues/5373) proposes an instrumentation-supplied default.
* Metrics: the `OptIn` advisory parameter ([spec#4809](https://github.com/open-telemetry/opentelemetry-specification/pull/4809)), where the instrumentation declares and the SDK decides.
* Collector: `service::telemetry::metrics::level` (`none`, `basic`, `normal`, `detailed`), and per-metric `enabled` defaults in `metadata.yaml`.
* The level names match the Collector's internal telemetry levels, so the SDKs and the Collector share one vocabulary. An earlier suggestion on [spec#3205](https://github.com/open-telemetry/opentelemetry-specification/issues/3205#issuecomment-1431388771) used `quiet`, `minimal`, `normal` and `detailed`.
* Language-specific switches for reducing span volume. <!-- TODO: list the per-language knobs from the otel-span-verbosity page -->

### Alternatives considered

* **Filter by span kind (for example, drop `INTERNAL` spans).** `INTERNAL` does not mean low value: scheduled jobs and root work are often `INTERNAL` ([spec#4179](https://github.com/open-telemetry/opentelemetry-specification/issues/4179)), and some users want more `INTERNAL` spans ([java-instrumentation#6529](https://github.com/open-telemetry/opentelemetry-java-instrumentation/issues/6529)). Middleware spans and DNS spans are both `INTERNAL` but belong to different levels.
* **Span processors or tail sampling.** By the time a processor or tail sampler sees the span, it has been created. Dropping it breaks the tree unless children are re-parented, which adds cost in the application, and no tail sampler re-parents spans today.
* **Verbosity as a sampling hint only.** In the Sampling SIG ([2026-11-19](https://otelminutes.jcosta.dev/?sig=Sampling-SIG&date=2026-11-19&from=2026-11-01&to=2026-12-04#transcript-L278-L302)), instrumentation passing a hint at span start that the head sampler interprets, for example a lower sampling rate for less important spans, was discussed as a more flexible knob than all-or-nothing. This is complementary to this OTEP rather than an alternative: sampling a span in the middle of a trace only keeps the tree intact if a dropped span is transparent, so its children see the nearest recorded ancestor as their parent. This OTEP defines that behavior and the deterministic threshold first. Per-level sampling rates can build on it (see [Future possibilities](#future-possibilities)).
* **Reuse `Stability`.** Stability and verbosity are independent (see [Relationship to the Instrumentation Stability API](#relationship-to-the-instrumentation-stability-api)).
* **A boolean opt-in flag on spans.** A boolean gives two levels: on by default and opt-in. It can keep new noisy spans off by default, but it cannot let users drop spans that are on by default, such as middleware, while keeping `SERVER` and `CLIENT` spans, short of disabling a whole scope. It also cannot distinguish "middleware" from "DNS lookup", which is the main use case.
* **Reuse `SeverityNumber`.** Severity describes how serious an event is. Verbosity describes how much detail a span adds to a trace. Using severity names (`DEBUG`, `INFO`) for spans would be confusing.
* **Verbosity on `GetTracer`.** A single level per scope is too coarse: one instrumentation library usually emits spans at several levels.
* **Per-language flags.** This is what exists today, and it is the problem this OTEP addresses.

## Open questions

* Should there be an environment variable, such as `OTEL_TRACES_VERBOSITY` accepting `basic`, `normal` or `detailed`, that sets `verbosity` in the default `TracerConfig`? `LoggerConfig.minimum_severity` has no environment variable, which argues against one. But SDKs that do not support declarative configuration yet (for example .NET) would then have no portable way to set the threshold, which matters for users with services in several languages, as was raised for `minimum_stability` on [OTEP #5399](https://github.com/open-telemetry/opentelemetry-specification/pull/5399). If one is added, a trace-specific name fits, since `minimum_stability` in OTEP #5399 applies to all signals.

## Prototypes

<!-- TODO: link prototypes (for example Go SDK + one instrumentation, Java SDK + agent) -->

## Future possibilities

* **Per-level sampling rates**: pass the span's verbosity to the `Sampler`, so users can keep a fraction of spans at a level instead of all or none, for example 1% of `DETAILED` spans. Passing the value is not enough: when a `Sampler` returns `DROP`, the SDK still generates a new span ID, and `ParentBased` samplers then drop the span's descendants. Transparent per-level head sampling would need a new `SamplingDecision` that behaves like verbosity suppression. Tail samplers outside the process cannot see the verbosity, because it is not exported. Per-level tail sampling, for example to stay within a budget, would need the verbosity to be exported over OTLP or derived from other span data.
* **Information about skipped spans**: record which ancestor was last recorded and how many spans were skipped in between, for example in `tracestate`, so backends can show that a trace was simplified.
* **Attribute verbosity**: an `AttributeEnabled(key, verbosity)` check, following OTEP #5399, for attributes that are expensive or detailed (for example full query text).
* **Other signals**: describe how verbosity relates to log `SeverityNumber` and metric `OptIn`, and whether one user-facing setting should control all three.
* **Additional levels**: for example a level above `DETAILED` for debugging instrumentation itself.
