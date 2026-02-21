# Logservers and External SIEM

DomNexDomain can forward audit/security events to external log systems from the Web UI.

Path: `Settings -> Logservers`

## Supported Delivery Targets

- Syslog (`UDP` or `TCP`)
- HTTP JSON (`POST`)
- TCP JSON (`NDJSON over TCP`)

All targets can be enabled independently.

## Event Model

Forwarded entries are normalized from DomNex audit events and include fields like:

- `ts`
- `host`
- `service`
- `level`
- `actor`
- `action`
- `target`
- `meta`
- `sourceIp`

`level` is derived from event type (`info`, `warn`, `error`) and filtered per target by `Minimum Level`.

## Syslog Configuration

Fields:

- `Enabled`
- `Protocol` (`udp` or `tcp`)
- `Address` (`host:port`, example: `192.168.1.224:514`)
- `Minimum Level`
- `App Name`

Use Syslog when your collector or NAS already supports RFC5424-style ingestion.

## HTTP JSON Configuration

Fields:

- `Enabled`
- `Endpoint URL`
- `Timeout (seconds)`
- `Minimum Level`
- `TLS Verify`
- `Bearer Token (optional)`

Notes:

- Bearer token is stored encrypted in DomNex keystore.
- Leave token empty to keep the existing stored token unchanged.

## TCP JSON Configuration

Fields:

- `Enabled`
- `Address` (`host:port`)
- `Timeout (seconds)`
- `Minimum Level`

This mode sends line-delimited JSON records and is useful for direct ingestion pipelines.

## Practical Validation

1. Enable one target.
2. Save settings.
3. Trigger a known audit event (for example service reload or login).
4. Confirm event arrival in your external collector.

## Security Recommendations

- Keep collector endpoints on trusted LAN/VPN segments.
- Use `TLS Verify` for HTTPS collectors whenever possible.
- Restrict who can modify `Settings` (global admins only).
- Prefer dedicated ingest tokens with minimal privileges.

## Troubleshooting

If external logs do not arrive:

- Confirm network reachability from DomNex host to collector (`host:port`).
- Re-check target address/protocol and minimum level.
- Verify collector-side parser expects the selected format.
- Check DomNex local logs for send warnings (`remote syslog/http/tcp-json send failed`).
