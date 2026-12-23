# connectrpc

> [!WARNING]
> **Early pre-alpha and unaudited. Do not use it in production.** APIs will change.

`connectrpc` makes and serves [Connect](https://connectrpc.com/docs/protocol) RPC calls over HTTP. `bproto --connect` generates a typed client and server for each service in a schema, and this package is what they run on.

It covers unary calls with binary Protobuf or JSON messages. Streaming, compression and GET requests aren't supported yet; the generated file names each streaming method it leaves out.

## Generate

```sh
blood build bproto.main -o target/bproto
target/bproto generate --connect --proto-path schema --out src/generated acme/v1/pet.proto
```

This writes the messages to `pet.pb.blood` and the services to `pet.connect.blood`, whose namespace is the schema's package plus `.connect`. Generated code depends on `connectrpc`, `http` and `proto`.

## Server

Each service in the schema is a Blood `service` to write a layer of. The layer declares what its methods need, such as a database, so handlers can use it.

```blood
layer Pets: acme.v1.connect.PetService {
    fn get_pet(mut call: connectrpc.ServerCall, request: acme.v1.GetPetRequest) -> acme.v1.GetPetResponse fails { connectrpc.Error } {
        if request.id == 0 { fail connectrpc.Error.new(.NotFound, "no such pet") }
        acme.v1.GetPetResponse { name: "Rex" }
    }
}

layer PetApp: http.App needs { acme.v1.connect.PetService, std.sys.Clock } {
    fn routes(mut b: http.RouterBuilder) fails { http.RouteConflict } {
        let _ = acme.v1.connect.add_pet_service_routes(mut b, 0)?
    }

    fn handle(mut req: http.Request) -> http.Response {
        if http.unmatched_response(req) is .Some(res) { return res }
        acme.v1.connect.serve_pet_service(req) ?? http.Response.status(404)
    }
}
```

`add_pet_service_routes` returns the next free route id, for the next service or your own routes. `serve_pet_service` returns `None` for a request to anything else.

- **Metadata.** Read `call.request_headers`; write `call.response_headers` and `call.response_trailers`. Both are sent whether the handler returns or fails.
- **Timeouts.** A handler runs to completion on the server's thread. If the client's timeout has passed by then, the client gets `deadline_exceeded` instead of the result. Between slow steps, `call.check_deadline()?` stops early.
- **Size limit.** `max_request_bytes` (4 MiB) answers `resource_exhausted`. `http.Config.max_body` (1 MiB by default) applies first and answers a plain 413, so raise it above `max_request_bytes`.
- **JSON.** A generated server answers `application/json` requests in JSON, so `curl` and browsers can call it. Fields and enum names the schema doesn't have are ignored.

## Client

```blood
let pets = acme.v1.connect.PetServiceClient { base_url: "https://api.example.com" }
let reply = pets.get_pet(acme.v1.GetPetRequest { id: 7 }, connectrpc.CallOptions { timeout_ms: .Some(2_000) })?
let name = reply.message.name
```

The options may be left out. `reply` also has the response's `headers` and `trailers`.

A failed call raises `connectrpc.CallFailure`: an `error` with a code, message and details, plus any response headers and trailers. When a proxy or another server answers instead, the code comes from the HTTP status.

- **JSON.** `CallOptions { codec: .Json }` sends and asks for JSON instead of binary Protobuf.
- **Cancelling.** Cancelling the enclosing task scope ends the call with `Canceled`.
- **No timeout.** Without `timeout_ms`, `http.ClientTimeout`'s defaults still end a stalled call.

## Without generated code

`connectrpc.serve_unary` and `connectrpc.unary` are what the generated code calls. They take and return binary message bytes, and the procedure's name is yours to spell. JSON needs the tables that `bproto --connect` writes from the schema.

## Binary metadata

Header names ending in `-bin` carry unpadded base64. This package passes the text through: use `std.enc.base64_str(bytes, .StandardNoPad)` to write one, and `std.enc.base64_decode_vec_with(text, .Standard, .Lenient)` to read one, since a peer may pad it.
