# Boundless rustls patches

Base: upstream rustls v0.23.48
(`caa8b108a`, tag `v/0.23.48`). Keep upstream history and licenses.

## EMS-bound TLS 1.2 channel binding

Rebuild of `b179bd2117ae5d768d53558286e2c4eefa972e5a` (last carried as
`2bc9063fc`): upstream still does not expose `CommonState::tls_unique()`,
which Boundless needs for SASL channel binding. Retain the first Finished
value, including the server-first Finished on resumed sessions. The public
accessor returns it only after a completed TLS 1.2 handshake using Extended
Master Secret. TLS 1.3 and TLS 1.2 without EMS return no value. Boundless's
TLS 1.3 exporter path is unchanged.

The accessor is the check point for both client and server handshakes; its
retained state and handshake completion flags are private to rustls.
`runtime_tls_unique_matches_peer_and_changes_for_resumption` checks initial
absence, completed handshakes, resumption and TLS 1.3 absence. Boundless also
exercises independent OpenSSL peers.

Boundless reads the accessor in `ChannelBinding::from_tls`
(src/network/channel_binding.rs:27), which the shared Connector records for
each TLS client stream (src/network/stream.rs:1220). The SASL `-PLUS`
mechanisms of IMAP, SMTP, LDAP, AMQP 0-9-1, AMQP 1.0 and MQTT read that
binding; PostgreSQL uses `tls-server-end-point` instead. Boundless
regressions: `tls12_unique_matches_independent_openssl_peer`
(src/network/channel_binding.rs) and
`independent_dovecot_tls_starttls_mtls_and_sasl_channel_binding`
(src/protocols/imap/tests/tls.rs).

## Reject distrusted certificate paths (#312)

Raise the workspace rustls-webpki minimum to 0.103.16, the smallest release
for RUSTSEC-2026-0382: certificate verification must reject paths containing
the distrusted emSign intermediate public keys. v0.23.48 still requires only
0.103.14. The fuzz lockfile moves from 0.103.15 to 0.103.17; the workspace
lockfile already holds 0.103.17.

Boundless relies on it wherever its rustls configurations verify a peer's
certificate path. Both Boundless lockfiles hold rustls-webpki 0.103.16, which
this floor keeps from moving below the fixed release.

## Retired: TLS 1.2 record exhaustion

The fork carried `191863d77` and `149581f3f`, which reported the accepted
plaintext prefix of a TLS 1.2 write crossing the record confidentiality limit
and kept the exhaustion error for later writes. Upstream `ee887feed`
(released in v0.23.47) fixes the same defect: the crossing write fails with
`EncryptError` before sending any of its bytes, every later write fails the
same way, and reads stay alive. Boundless takes upstream's behaviour; its
answer code is unchanged.
