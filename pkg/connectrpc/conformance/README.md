# connectrpc.conformance

The client and server that [Connect's conformance suite](https://github.com/connectrpc/conformance) drives to check [`connectrpc`](../README.md). Both programs go through `bproto --connect`'s generated code, so the suite checks that too. `config.yaml` lists what `connectrpc` supports, so the suite runs only those cases: unary, binary Protobuf, HTTP/1.1, no compression.

Install the suite, then run it from the repo root in both directions:

```sh
go install connectrpc.com/conformance/cmd/connectconformance@v1.0.9
blood build connectrpc.conformance.main -o target/connect-conformance
connectconformance --conf pkg/connectrpc/conformance/config.yaml --mode server -- target/connect-conformance server
connectconformance --conf pkg/connectrpc/conformance/config.yaml --mode client -- target/connect-conformance client
```

`.github/workflows/connect.yml` runs both, once normally and once with AddressSanitizer. `lsan.supp` leaves out what Blood's thread pool allocates once at startup and never frees; any other leak fails the run.

## Generated code

`generated/` is `bproto --connect`'s output for the suite's `config`, `service`, `server_compat` and `client_compat` schemas, and the `google.protobuf` ones they import. `config.proto` has one change: `CODE_UNKNOWN` is renamed `CODE_UNKNOWN_ERROR`, because `bproto` refuses an enum value whose Blood name is `Unknown`. The number stays 2, so the wire format is the same.
