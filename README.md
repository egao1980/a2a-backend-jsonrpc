# a2a-backend-jsonrpc

JSON-RPC 2.0 + SSE binding for [`a2a-protocol`](https://github.com/egao1980/a2a-protocol) (A2A **1.0**).

```lisp
(asdf:load-system "a2a-backend-jsonrpc")

(let* ((agent (a2a-protocol:make-a2a-agent :name "echo"))
       (app (a2a-backend-jsonrpc:make-a2a-app agent)))
  ;; GET  /.well-known/agent-card.json  (alias: agent.json)
  ;; POST JSON-RPC  SendMessage / GetTask / …
  ;; SendStreamingMessage / SubscribeToTask → text/event-stream
  app)
```

Client GFs (`send-message`, `get-task`, …) talk JSON-RPC over `rpc-protocol` (`:transport` or HTTP `:url` + `A2A-Version`). `stream-message` / `resubscribe-task` use `rpc-call-stream` over HTTP (SSE). Push-notification methods stay refused (`-32003`).

Callers (0.3.0): `make-a2a-app :authenticate`, a function of the Clack env → principal or `NIL`, called once per POST. The call runs as that principal (`dispatch-a2a-method :principal`, `rpc-protocol:*rpc-principal*` bound too), so a task is seen only by the caller that created it. `NIL` or no `:authenticate` = the anonymous caller (served; anonymous callers share anonymous tasks). Clients send credentials with `make-jsonrpc-a2a-transport :headers`.

```lisp
(a2a-backend-jsonrpc:make-a2a-app agent
  :authenticate (lambda (env) (my-token-owner env)))   ; never the raw token
```

Part of [cl-stack](https://github.com/egao1980/cl-stack) agent-wire. Tracks [#186](https://github.com/egao1980/cl-stack/issues/186).

CI: canned [`cl-repository`](https://github.com/egao1980/cl-repository) (`test-system.yml` / `setup-client` + `ci`). Deps from `ghcr.io/egao1980/cl-systems`.

## Changes

- 0.3.2: needs a2a-protocol 0.8.0; lock refreshed, tests pass unchanged (#19).
- 0.3.1: skip empty-data SSE events (`data:` with no payload) before JSON decoding, in the unary SSE response decoder and in `stream-message`/`resubscribe-task` event streams (#12).
- 0.3.0: `make-a2a-app :authenticate` passes the caller to `dispatch-a2a-method` (#14); `make-jsonrpc-a2a-transport :headers`. Needs rpc-protocol 0.3.0.

## License

MIT
