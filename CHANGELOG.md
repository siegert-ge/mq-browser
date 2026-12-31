# Changelog

## 1.2.0 – 2026-12

- **Dead-letter overview**: all messages with a dead-letter header grouped by reason, destination and
  application, with a short explanation of common reason codes; a click shows the messages of a group
- **Compare two messages** field by field (MQMD, headers, payload); indentation, namespace prefixes and
  the order of JSON keys do not count; editable list of ignored fields
- **Export to CSV, JSON and a lossless capture format** (`.mqcap`) in addition to text; CSV with
  selectable columns and protection against formulas; asks before replacing a file
- Version number in the window title
- Fixed: extremely deeply nested JSON could end the display of a message with an error
- Configuration and routes of earlier versions can be used unchanged

## 1.1.0 – 2026-11

- TLS for SVRCONN channels with SSLCIPH: CipherSpec, trust store (Windows certificate store or
  .p12/.jks file), client certificate for SSLCAUTH(REQUIRED), peer name check – globally or per
  queue manager
- Store passwords from the configuration, an environment variable ("env:NAME") or asked once per session
- Clearer messages for TLS errors (MQRC 2393, 2397, 2399, 2400) including the cause from Java

## 1.0.0 – 2026-10

First public release.

- Browse-only access to IBM MQ queues on several queue managers at once
- Time-range filter, full-text search (AND, phrases, exclusions, regex), histogram
- Decoding of MQMD, RFH2, embedded Hex/Base64, dead-letter (MQDLH), transmission (MQXQH) and PCF messages
- Fixed-length and delimited records with record layouts, EBCDIC, zoned and packed decimals
- Header mode and early stop for deep queues
- Routes (saved queue filters), export to text, open in editor
- Trial edition: 14 days full, then Lite (10 messages per browse, no export)
