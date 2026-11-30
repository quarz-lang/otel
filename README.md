# otel

OpenTelemetry for [Quarz](https://quarz.dev): a subscriber of the standard `Trace` module that exports traces over OTLP/HTTP as JSON (quarz-lang/quarz#1213).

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

- **Configuration:** `OTel::Subscriber.from_env` reads the specification's `OTEL_*` variables: the service name and the resource, the endpoint, headers and timeout, the sampler, and the batch's sizes and delay. Each can be given as a keyword instead, and the keyword wins. `OTEL_SDK_DISABLED=true` gives nil. Only `http/json` is supported.
- **Sampling:** `parentbased_always_on` by default (`OTel::Sampler`). An unsampled operation records nothing but passes its decision on in `traceparent`.
- **Propagation:** `traceparent`, and a `tracestate` received beside a valid `traceparent`, carried unchanged to the children. A `tracestate` that does not parse, or has more than 32 members, is dropped whole; one over 512 characters loses whole entries, those over 128 characters first, then from the end (W3C Trace Context's limits).
- **What is exported:** the semantic conventions' attributes (v1.45.0), from one table (`src/mapping.qz`). An error is exported as its class (`error.type`), never its message. A PostgreSQL statement's text is exported for the extended protocol only, since the simple protocol's text may hold values; `OTel::Subscriber.new(simple_statements: true)` exports it for both.
- **Nothing waits:** finished spans go on a bounded queue (2048 by default). A full queue drops spans and counts them (`counts`). The exporter's own requests are not traced.
- **No flush at exit:** call `shutdown(grace)`, or run the subscriber as a service of the application.
