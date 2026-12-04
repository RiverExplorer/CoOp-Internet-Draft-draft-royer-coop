# CO-OP Internet-Drafts

Internet-Drafts for the CO-OP protocol, by RiverExplorer LLC.

**Work in progress.** These drafts are under active development and have not been submitted to the IETF. Their contents may change at any time.

## Documents

### draft-royer-coop-00 — the CO-OP protocol (wire format)

The main protocol specification. It defines how participants connect and share state over a network: the Hello handshake, Sync packets that carry records, the record envelope (dictionary ID, creator ID, instance ID, owner ID), presence masks, version counters, ownership transfer, tie-breaking, and liveness (Ping). It specifies the wire encoding — standard CBOR (RFC 8949) with a 128-bit float addition — and the transport considerations, including reliable and unreliable delivery.

Source: `draft-royer-coop-00/draft-royer-coop-00.xml`

### draft-royer-coop-fdl-00 — the Flow Definition Language (FDL)

The language for describing what a protocol is. It defines how an application declares its shared state: record and variable definitions (`<Record>` and `<V>`), the built-in data types, the data dictionary and dictionary ID numbers, and the Sync and Care attributes that say whether and how a variable is shared. It describes the definitions only, not the wire format or bits on the wire — that is in draft-royer-coop-00.

Source: `draft-royer-coop-fdl-00/draft-royer-coop-fdl-00.xml`

### draft-royer-coop-quic-00 — CO-OP over QUIC

How CO-OP runs over QUIC (RFC 9000) and the QUIC DATAGRAM extension (RFC 9221). It covers the transport mapping, stream and datagram use, and the open questions around running CO-OP on QUIC.

Source: `draft-royer-coop-quic-00/draft-royer-coop-quic-00.xml`

## Rendered copies

The `Current/` folder holds rendered HTML, PDF, and plain-text copies of the drafts for easy reading, plus an `index.html`.

## Building

The drafts are written in xml2rfc format (`.xml`). Render them with `xml2rfc` to produce HTML, PDF, or plain text.

Supporting files: each draft folder carries a `.dic` spell-check dictionary, and `draft-royer-coop-fdl-00/Examples/` holds example source referenced by the FDL draft.
