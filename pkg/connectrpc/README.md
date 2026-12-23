# connectrpc

> [!WARNING]
> **Early pre-alpha and unaudited. Do not use it in production.** APIs will change.

`connectrpc` makes and serves [Connect](https://connectrpc.com/docs/protocol) RPC calls over HTTP. The server side is a function you call from an ordinary `http.App`; the client side is a function over any `http.Client`. Both move message bytes, so your code encodes and decodes the messages, for example with `bproto`'s generated types.

It covers unary calls with binary Protobuf. Streaming, JSON messages, compression, GET requests and generated clients aren't supported yet.

## Server

```blood
priv layer PetApp: http.App needs { std.sys.Clock } {
    fn routes(mut b: http.RouterBuilder) fails { http.RouteConflict } {
        b.add(.Post, "/acme.v1.PetService/GetPet", 0)?
    }

    fn handle(mut req: http.Request) -> http.Response {
        if http.unmatched_response(req) is .Some(res) { return res }
        connectrpc.serve_unary(req, connectrpc.ServerOptions {}, { call, body => try get_pet(mut call, body) })
    }
}

priv fn get_pet(mut call: connectrpc.ServerCall, body: [u8]) -> Vec<u8> fails { connectrpc.Error } {
    let req = try { acme.v1.GetPetRequest.decode(body, proto.Options {})? } catch {
        _ => fail connectrpc.Error.new(.InvalidArgument, "malformed request"),
    }
    if req.id == 0 { fail connectrpc.Error.new(.NotFound, "no such pet") }
    acme.v1.GetPetResponse.encode(acme.v1.GetPetResponse { name: "Rex" })
}
```

- **Metadata.** Read `call.request_headers`; write `call.response_headers` and `call.response_trailers`. Both are sent whether the handler returns or fails.
- **Timeouts.** A handler runs to completion on the server's thread. If the client's timeout has passed by then, the client gets `deadline_exceeded` instead of the result. Between slow steps, `call.check_deadline()?` stops early.
- **Size limit.** `max_request_bytes` (4 MiB) answers `resource_exhausted`. `http.Config.max_body` (1 MiB by default) applies first and answers a plain 413, so raise it above `max_request_bytes`.

## Client

```blood
let options = connectrpc.CallOptions { timeout_ms: .Some(2_000) }
let reply = connectrpc.unary("https://api.example.com", "acme.v1.PetService/GetPet", move message, options)?
let pet = acme.v1.GetPetResponse.decode(reply.message, proto.Options {})?
```

A failed call raises `connectrpc.CallFailure`: an `error` with a code, message and details, plus any response headers and trailers. When a proxy or another server answers instead, the code comes from the HTTP status.

- **Cancelling.** Cancelling the enclosing task scope ends the call with `Canceled`.
- **No timeout.** Without `timeout_ms`, `http.ClientTimeout`'s defaults still end a stalled call.

## Binary metadata

Header names ending in `-bin` carry unpadded base64. This package passes the text through: use `std.enc.base64_str(bytes, .StandardNoPad)` to write one, and `std.enc.base64_decode_vec_with(text, .Standard, .Lenient)` to read one, since a peer may pad it.
