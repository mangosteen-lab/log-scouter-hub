# log-scouter-hub

The official **hub** for [log-scouter](https://github.com/mangosteen-lab/log-scouter): a
shared library of log schemas, filters and saved searches that `logscout` syncs into
`~/.log-scouter/hubs/official/`.

Nothing here needs installing. A recent `logscout` is configured with this hub out of the
box and refreshes it in the background at most once a day, so a schema merged here reaches
users without waiting for a release.

## Layout

A hub is an ordinary GitHub repo with up to three folders. Everything else — this README,
CI config — is ignored by the sync.

```text
schemas/*.json      one log format per file
filters/*.json      one include/exclude rule per file
searches/*.json     one saved query per file
```

## What's in it

| Folder | Contents |
|---|---|
| `schemas/` | `Spring Boot`, `Spring Boot 3`, `Tomcat Catalina`, `Tomcat Access Log`, `Log4j2 Default` |
| `filters/` | Level noise (hide `TRACE`/`DEBUG`, errors only) and the Spring Boot startup banner |
| `searches/` | Auth failures, DB pool exhaustion, Kubernetes restarts, Java exception chains, request-ID tracing |

The schemas here are the same ones compiled into the `logscout` binary. The binary's copies
are the offline floor — they work with no network and on a first run — and the copies here
take precedence once synced, which is what lets a fix ship ahead of a release.

## Contributing a schema

Export one from log-scouter (`X` on the schema library) and open a PR adding the JSON to
`schemas/`. A schema file looks like:

```json
{
  "name": "My Format",
  "description": "What it reads, and where it comes from.",
  "schema": {
    "name": "My Format",
    "format": "<timestamp> <level> <message>",
    "timestamp_field": "timestamp",
    "timestamp_format": "%Y-%m-%d %H:%M:%S",
    "samples": [{ "line": "2026-07-16 10:00:01 INFO started", "level": "INFO" }]
  }
}
```

Please include `samples`: log-scouter checks that a schema matching a sample also extracts
the right values from it, so a format that quietly mis-parses is caught rather than shipped.
Names are shared across everyone who syncs this hub, so prefer the format's real-world name
(`Tomcat Access Log`, not `tomcat2`).

## Using another hub

Any repo in this layout works. In log-scouter, open the palette (`Ctrl+P`) → **Hubs**:

```text
add your-org/your-hub        # add and sync
sync                         # refresh every hub
remove your-hub              # forget it and delete its cache
```

Third-party hub items are namespaced `<hub>/<name>`, so they never collide with these or
with each other.
