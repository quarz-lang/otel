# otel

OpenTelemetry for [Quarz](https://quarz.dev): a subscriber of the standard `Trace` module that exports traces over OTLP/HTTP as protobuf (the default) or JSON (quarz-lang/quarz#1213). It depends on the protobuf cog (quarz-lang/protobuf), which a program using otel fetches with it.

Libraries report what they do through `Trace`: the standard `HTTP::Server`, `HTTP::Client` and `HTTP::Router`, and the cogs that do (pg's queries, connections and transactions; bezel's routes and actions; divider's enqueues and attempts, as messaging spans). `OTel::Subscriber` records those operations as OpenTelemetry spans and sends them to a collector:

```quarz
otel = OTel::Subscriber.from_env || OTel::Subscriber.new(service_name: "shop")
Trace.subscribe(otel)
Task.scope do |s|
  s.spawn { otel.run }        # the batch task
  # ... the application ...
  otel.shutdown(5.seconds)   # sends what is left
end
```

- **Configuration:** `OTel::Subscriber.from_env` reads the specification's `OTEL_*` variables: the service name and the resource, the endpoint, headers and timeout, the sampler, and the batch's sizes and delay. Each can be given as a keyword instead, and the keyword wins. `OTEL_SDK_DISABLED=true` gives nil.
- **Protocol:** `http/protobuf` by default (`application/x-protobuf`). For JSON, set `OTEL_EXPORTER_OTLP_PROTOCOL=http/json` (or `_TRACES_PROTOCOL`), or pass `protocol: :json`. gRPC isn't spoken; `grpc` raises `ArgumentError`.
  - **Changed (otel#20, breaking on the wire):** the default was `http/json`. An application that sets no protocol now sends protobuf with no change of its code. Its endpoint must take `application/x-protobuf`, as OTLP/HTTP endpoints do (the Collector, AWS's below); set `http/json` to keep JSON.
  - The protobuf messages are written by hand with the protobuf cog (`OTel::OTLPProtobuf`). No `.proto` is compiled. A real Collector read them as it read the JSON (`test/collector_oracle_test.qz`, opt-in).
  - For a batch of 512 HTTP server spans, the protobuf request is 42% of the JSON one's size (116,668 bytes against 276,012) and takes 0.80× its instructions to encode (33.2M against 41.4M, compiled, quarz main 530ce76f).
  - `max_export_bytes` counts the bytes of the protocol in use.
  - The oracle runs weekly in CI (`.github/workflows/collector.yml`), by hand, and on a pull request labelled `collector`, against the release pinned there and checked against `test/otelcol.sha256`. It isn't a check on every pull request.
- **Partial success:** a server that accepts a request but rejects some of its spans says so in its answer (`partial_success`, read in either protocol).
  - Those spans are counted in `counts.rejected`, and `counts.exported` is what was sent less them.
  - The first such answer is warned about once, with the server's message on one line. So is the first one that only warns (no span rejected, a message).
  - An answer that doesn't parse, or is over 64 KiB, counts nothing: the export succeeded.
- **Sampling:** `parentbased_always_on` by default (`OTel::Sampler`). An unsampled operation records nothing but passes its decision on in `traceparent`.
- **Propagation:** `traceparent`, and a `tracestate` received beside a valid `traceparent`, carried unchanged to the children. With `OTEL_PROPAGATORS=tracecontext,xray` (or `propagators: [:tracecontext, :xray]`), AWS's `X-Amzn-Trace-Id` is read too when no valid `traceparent` came (see "Exporting to AWS"); it is never written, so `xray` alone propagates nothing onward: set `tracecontext,xray`. The default is `tracecontext` alone, as before; `none` turns propagation off, and other values (`baggage`, `b3`) are warned about once and left out. A `tracestate` that does not parse, or has more than 32 members, is dropped whole; one over 512 characters loses whole entries, those over 128 characters first, then from the end (W3C Trace Context's limits).
- **What is exported:** the semantic conventions' attributes (v1.45.0), from one table (`src/mapping.qz`). An error is exported as its class (`error.type`), never its message; a server span whose request bezel answered with a 5xx error page takes the class bezel reports (`bezel.error`), and the status code only when no class is known. A PostgreSQL statement's text is exported for the extended protocol only, since the simple protocol's text may hold values; `OTel::Subscriber.new(simple_statements: true)` exports it for both.
- **Nothing waits:** finished spans go on a bounded queue (2048 by default). A full queue drops spans and counts them (`counts`). The exporter's own requests are not traced.
- **Not tracing some requests:** a load balancer's health check, say, with `OTel::Subscriber.from_env(exclude_paths: ["/healthz"])`, or `OTEL_QUARZ_EXCLUDED_PATHS=/healthz`.
  - An entry is a server request's path, matched exactly, without the query and not normalized. An entry ending in `/*` (`/internal/*`) matches every path below it.
  - Nothing under such a request is recorded, whatever the sampler and whatever `traceparent` came with it: not its queries, not its calls, not the tasks it spawns. A call it makes carries `traceparent` with the trace unsampled.
  - An excluded request still costs what an unsampled one does: the server's payload, a span id, the subscriber's start and finish. It is not counted as dropped.
  - It is hidden from this subscriber only: another subscriber attached to `Trace` still sees it.
  - The mark is in-process: a job enqueued under an excluded request reaches its worker as an unsampled parent, which a sampler there that is not `ParentBased` samples again.
  - `OTEL_QUARZ_EXCLUDED_PATHS` is Quarz's own variable, not the specification's: a comma-separated list of the same entries, matched against a server request's path only. An entry that is not a path is warned about and left out, and the keyword replaces the variable.
- **Trace context only to your own services:** `OTel::Subscriber.from_env(propagate_to: ["*.example.internal"])`, or `OTEL_QUARZ_PROPAGATE_TO=*.example.internal`.
  - An HTTP client call is given `traceparent` and `tracestate` only for those hosts. An entry is an exact host or `*.suffix`: `*.example.internal` covers `a.example.internal`, not `example.internal` itself. Hosts are compared case-insensitively, with no port.
  - A call to another host is recorded as any; its request just carries no trace headers. Each redirect hop is decided by its own host.
  - `[]` sends them to no host; nil (the default) to every host, as before.
  - This follows W3C Trace Context's "Security Considerations" ("Information Exposure": keep `tracestate` out of requests to external systems) and its privacy section's trust boundaries. Incoming trace context is the listener's to refuse: `HTTP::Server.new(…, trust_trace_context: false)` (std, quarz-lang/quarz#1289; bezel passes it as `trust_trace_context:` on `Bezel.server`), with which the requests start traces of their own.
  - `OTEL_QUARZ_PROPAGATE_TO` is Quarz's own variable, comma-separated. Unset or empty means every host, so "no host" needs the keyword. A bad entry is warned about and left out, so a set variable with no valid entry propagates to no host. The keyword replaces the variable.
  - An IPv6 literal cannot be listed, since `:` is refused (no port); name such a host by its name.
- **Trace ids in log records:** `Logger.new(STDOUT).with_fields { otel.log_fields }` gives a logger whose every record, written inside an operation, ends with `trace_id=… span_id=…` (lowercase hex). A trace viewer then shows a trace beside its log lines. An unsampled operation gives its ids too; an excluded request, or no operation, gives none.
- **No flush at exit:** call `shutdown(grace)`, or run the subscriber as a service of the application.

## Exporting to AWS (CloudWatch and X-Ray)

AWS takes OTLP/HTTP traces at `https://xray.REGION.amazonaws.com/v1/traces` ([OTLP Endpoints](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-OTLPEndpoint.html)), with either of two kinds of authentication.

**With SigV4 and short-term credentials** (what AWS recommends): sign each attempt in `prepare:` with the [aws](https://github.com/quarz-lang/aws) cog. otel does not depend on aws; the application wires them together:

```quarz
region = ENV["AWS_REGION"]
signer = AWS::SigV4::Signer.new("xray", region, AWS::Credentials.default)
otel = OTel::Subscriber.from_env(endpoint: "https://xray.#{region}.amazonaws.com/v1/traces",
                                 max_export_bytes: 5_000_000,
                                 prepare: ->(r: HTTP::Client::Request) { signer.sign(r) })
```

`prepare` is called on each attempt, a retry included, over the same body, in the batch task (never in the application's tasks), so a signature is fresh each time and the credentials are fetched (and refreshed) there. A `prepare` that raises (no credentials) fails that export without a retry: its spans are counted (`counts.dropped_export_failed`) and warned about once, with the exception's class only.

**With an X-Ray API key** (a bearer token): no code, only the headers:

```sh
OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=https://xray.REGION.amazonaws.com/v1/traces
OTEL_EXPORTER_OTLP_TRACES_HEADERS=Authorization=Bearer%20SECRET
```

`SECRET` is the key's `ServiceCredentialSecret`. AWS says to "Prefer SigV4 with short-term credentials" and to use API keys "only where short-term credentials aren't practical", and lists the Regions where bearer tokens work ([Setting up bearer token authentication for traces](https://docs.aws.amazon.com/xray/latest/devguide/xray-opentelemetry-bearer-token.html)).

In the account:

- **Transaction Search** must be enabled first ([Transaction Search](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Transaction-Search.html)). Otherwise the export fails with "The OTLP API is supported with CloudWatch Logs as a Trace Segment Destination", and spans sent before it is on are not searchable.
- **IAM:** the endpoint "is authorized as `xray:PutTraceSegments`". An API key's user also needs `xray:CallWithBearerToken` (the managed policy `AWSXRayAPIKeyAccess` has both).

What the endpoint takes:

- `application/x-protobuf` (otel's default) or `application/json`: "The endpoint accepts `application/x-protobuf` and `application/json` payloads". Uncompressed: gzip is not supported here yet.
- Per request, at most 5 MB uncompressed and 10,000 spans.
  - `max_export_bytes: 5_000_000` splits a larger batch and drops (and counts, `counts.dropped_too_large`) a span that alone is larger.
  - `OTEL_BSP_MAX_EXPORT_BATCH_SIZE` (512 by default) must stay at 10,000 or below; otel does not clamp it.
- 200 KB per span, 16 KB per resource with its scope.
- Span times at most 2 hours ahead and 14 days back.

The resource attributes AWS reads ([Application Signals on EC2](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Application-Signals-Enable-EC2Main.html)) are given in `OTEL_RESOURCE_ATTRIBUTES`:

- `service.name`;
- `deployment.environment`;
- `aws.log.group.names`, the application's log groups, for log correlation.

For example, `OTEL_RESOURCE_ATTRIBUTES=service.name=shop,deployment.environment=prod,aws.log.group.names=/shop/app`.

Spans go to the `aws/spans` log group; the `x-aws-log-group` and `x-aws-log-stream` headers send them to others (put them in `headers:` or the variable). That needs `logs:PutLogEvents` and `logs:CreateLogStream` there.

**Joining AWS's traces** (`OTEL_PROPAGATORS=tracecontext,xray`): a request that comes through an Application Load Balancer, API Gateway or Lambda carries `X-Amzn-Trace-Id`. It is read when no valid `traceparent` came (`OTel::XRay.parse?`):

- A load balancer's header has a `Root` and no `Parent`, since the load balancer sends no spans of its own ([Request tracing for your Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-request-tracing.html)). The server span is then a root span with the header's trace id, the one the load balancer logs ("If you enable access logs, the contents of the X-Amzn-Trace-Id header are logged"); the sampler decides as for a new trace.
- An X-Ray SDK's has a `Parent` and `Sampled` too, and they become the span's parent and its decision. `Sampled` without a `Parent` is not followed.
- A malformed header, or one with two `Root`s, is ignored whole.

The header is trusted as `traceparent` is: a client can send either, and a load balancer keeps a client's `Root`, adding its own `Self`. AWS's advice: "Your application can remove `X-Amzn-Trace-Id` from incoming requests to avoid issues caused by users adding trace IDs or sampling decisions to their requests" ([X-Ray concepts](https://docs.aws.amazon.com/xray/latest/devguide/xray-concepts.html)).

When it fails, the warning says what the endpoint answered: `otel: an export failed (status 400: <the start of its body>)`, at most 512 bytes of it on one line (AWS answers its errors as a binary `google.rpc.Status`, whose message is quoted).

| Answer | Meaning |
| --- | --- |
| 403 "Missing Authentication Token" | Nothing signed the request: `prepare:` is not wired, or no `Authorization` header. |
| 403 "The security token included in the request is invalid" | The credentials are expired or wrong ([Troubleshooting](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-OTLPTroubleshooting.html)). |
| 400 "The OTLP API is supported with CloudWatch Logs as a Trace Segment Destination…" | Transaction Search is not enabled in this Region. |
| 403 "Authentication failed: invalid API key." | The API key is wrong. |
| 400 "No segments could be converted to log events for account: …" | Every span of the request is outside the time window (14 days back, 2 hours ahead). |
| 503 | Temporary; retried with backoff, as 429, 502 and 504 are. |

What the endpoint accepts may differ from its documented limits, and what it accepts is not always reported back. Seen on a real account, and in its `aws/spans` log group:

- **Spans are stored as sent.** The W3C trace and span ids, the parent link, the kind and the attributes are kept as otel exports them.
- **AWS adds attributes of its own** to stored spans:
  - `aws.local.service` (the `service.name`);
  - `aws.local.environment` (`generic:default` without `deployment.environment`);
  - `PlatformType`;
  - on a root, `aws.local.operation` and `aws.span.kind`.
- **A span over the documented 200 KB** was answered 200 and stored. Don't rely on either the limit or that.
- **A request holding a stale span beside a valid one** is answered 200 with an empty body, and the valid span is stored. Whether the stale one was kept was not seen; a stale span alone is refused (400, above).
- **No partial-success report and no `Retry-After`** came with any answer.

So `counts.exported` says what the endpoint accepted (`counts.rejected` stays 0 there); the log group shows what it kept.

A refused answer's text is AWS's own, quoted in the warning as it is. One of them names the account id (`… for account: N`), so a program's log may carry it. An account id is not a credential, and otel does not try to guess which part of a server's message to hide.
