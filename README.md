# questcorpus

Security-questionnaire corpus: published answer guidance, standards and statistics. questcorpus is a local forwarding client for the hosted MCP service at www.filltrust.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`search_questions`** — Find guidance on how to answer a security questionnaire question. Required: `query`.
- **`get_question`** — The complete published guidance for one questionnaire question: what it is really asking, which of your documents answers it, what evidence to attach, a model answer with the specifics left blank, the ways it usually goes wrong, and the standards that ask it with their verified control references. Required: `slug`.
- **`list_standards`** — Which questionnaire standards this corpus answers questions from, how many questions each has, and which controls are cited.
- **`get_filltrust_posture`** — FillTrust's own answers to the questions it exists to answer, for anyone assessing it as a vendor.
- **`get_questionnaire_statistics`** — Measured counts from 146 real vendor security questionnaires (17,697 questions) published by universities, purchasing consortia and companies: which topics are asked most, and detailed profiles of the questionnaires that have a name people use, such as HECVAT and CAIQ.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/questcorpus mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "questcorpus": {
      "command": "npx",
      "args": ["-y", "@reneturcios/questcorpus", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/questcorpus
docker run --rm ghcr.io/cloudcorprecords/questcorpus search_questions '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
questcorpus search_questions '{"query":"test query"}'
questcorpus get_question '{"slug":"example-slug"}'
questcorpus --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `QUESTCORPUS_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://www.filltrust.com/api/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so questcorpus sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `questcorpus error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 5 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
