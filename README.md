# gb28181

English | [简体中文](README.zh-CN.md)

Pure-Lin GB/T 28181-2016/2022 and GB 35114 video surveillance signaling and media protocol library. Built with a strict Sans-IO core and a target-gated (`BuildTarget.HAS_NET`) `smart-socket` TCP/TLS/TLCP transport adapter, directly reusing the Lin community protocol ecosystem with zero duplicated XML, RTP/SDP, GM, ASN.1, TLS, or socket stacks.

- Requires **Lin `>=0.22.0`** ([`github.com/linlang-dev/lin`](https://github.com/linlang-dev/lin))
- 100% pure memory-safe Lin (zero native FFI or external C bindings, `0 unsafe`)
- Reuses `lin-community/rtsp` (RTP/SDP), `lin-community/xml` (XXE-safe MANSCDP XML), `lin-community/gm` (SM2/SM3/SM4), `lin-community/asn1` (X.509/DER), `lin-community/bytes`, `lin-community/smart-socket`, `lin-community/tls`, and `lin-community/tlcp`
- Cross-target clean (`0` warnings, `--include-tests`): `native`, `x86_64-linux`, `x86_64-windows`, `wasm32-wasi`, and `js-none` (Sans-IO core)

## Features

1. **Sans-IO SIP Signaling Core (`sip.lin`, `sip_message.lin`, `sip_parse.lin`, `state*.lin`)**:
   - Strict RFC 3261 / GB/T 28181 parser & encoder (`REGISTER`, `INVITE`, `ACK`, `BYE`, `MESSAGE`, `SUBSCRIBE`, `NOTIFY`, `CANCEL`, `OPTIONS`) with compact header expansion, CRLF framing safety, duplicate `Content-Length` smuggling defense, and configurable header/body size caps.
   - `GbServer` & `GbDeviceClient` Sans-IO state machines for device registration, expiry & Keepalive heartbeat timeout sweeps, multi-channel Catalog registry, PTZ control, and `INVITE`/`ACK`/`BYE` media dialogs.
2. **Authentication & Security (`auth.lin`, `auth_digest.lin`, `auth_nonce.lin`, `auth_gb35114.lin`)**:
   - RFC 2617 / RFC 7616 HTTP Digest (`MD5`, `SHA-256`, and GB/T 28181-2022 `SM3` via `gm`) with constant-time digest comparison (`std.crypto.ConstantTimeEq`), nonce expiry, and strictly monotonic `nc` replay protection (`DigestNonceStore`).
   - GB 35114 SM2/SM3/SM4 hooks (`ParseGb35114DeviceCert`, `VerifyGb35114CertSignature`, `SignGb35114Challenge`, `VerifyGb35114Challenge`, `EncryptGb35114MediaKey`, `DecryptGb35114MediaKey`) powered by `gm` and `asn1`.
3. **MANSCDP XML & 8-Byte PTZ Codec (`ptz.lin`, `manscdp*.lin`)**:
   - Strict XML builder & parser backed by `xml.XmlWriter` and `xml.ParseWith` (DTD/ENTITY XXE disabled) covering `Keepalive`, `Catalog`, `DeviceInfo`, `DeviceStatus`, `Alarm`, `RecordInfo`, and `DeviceControl`.
   - GB/T 28181 Appendix A 8-byte PTZ command encoder/decoder (`PtzCommand`) validating the `0xA5` sync byte, header check nibble, and byte-7 modulo-256 checksum.
4. **GB/T 28181 SDP & MPEG-PS over RTP (`sdp.lin`, `rtp_ps.lin`, `ps_mux.lin`, `ps_demux.lin`)**:
   - GB/T 28181 SDP builder & parser extending `rtsp.ParseSdp`/`rtsp.FormatSdp` with 10-digit `y=` SSRC validation, `f=` media format description, UDP, and TCP passive/active modes.
   - RFC 4571 TCP framing (`EncodeRfc4571Frame`, `Rfc4571Framer`) and ISO/IEC 13818-1 MPEG-PS muxer/demuxer (`Pack Header 0xBA`, `System Header 0xBB`, `PSM 0xBC`, `PES 0xE0/0xC0`) extracting H.264, H.265, G.711A/U, and AAC access units with strict bounds checks.
5. **`smart-socket` Transport Adapter (`transport.lin`, `udp_batch.lin`, `HAS_NET`)**:
   - `SipTcpProtocol` (`Protocol[SipMessage]`), `RtpTcpProtocol` (`Protocol[RtpPsPacket]`), `GbSipTcpServer`, and `GbRtpTcpReceiver` on `smart-socket`, with pluggable `ServerTransportSecurity` (`Plain`, `Tls13` via `tls`, `Tlcp11` via `tlcp`).

## Installation

Add `gb28181` to `lin.toml`:

```toml
[dependencies]
"lin-community/gb28181" = "^0.1.4"
```

## Quick Start

### Sans-IO SIP Registration (SM3 Digest), Catalog, and PTZ

```lin
import gb28181

var server = gb28181.GbServer.New(
	gb28181.GbServerConfig{
		serverId: "34020000002000000001"
		domain: "3402000000"
		realm: "3402000000"
		host: "127.0.0.1"
		port: 5060u16
		defaultPassword: "Password@28181"
		digestAlgorithm: .Sm3
	},
	"server-nonce-secret",
)

var device = gb28181.GbDeviceClient.New(
	"34020000001320000001",
	"34020000002000000001",
	"3402000000",
	"Password@28181",
	"127.0.0.1",
	15060u16,
	"127.0.0.1",
	5060u16,
)

// 1. Unauthenticated REGISTER -> 401 Unauthorized (SM3 Digest challenge)
let r1 = device.BuildRegister(3600, "call-reg-1")
let resp401 = match server.HandleRequest(r1, "127.0.0.1:15060", 1700000000) {
	.Ok(r) => r
	.Err(e) => panic e.ToString()
}

// 2. Authenticated REGISTER -> 200 OK (replay of the same nc is rejected with 403)
let r2 = match device.BuildRegisterWithAuth(resp401, 3600, "call-reg-1", "cnonce-01") {
	.Ok(req) => req
	.Err(e) => panic e.ToString()
}
let _ = server.HandleRequest(r2, "127.0.0.1:15060", 1700000001)

// 3. Encode an 8-byte GB/T 28181 PTZ command
let ptz = gb28181.PtzCommand.Move(1u16, gb28181.PTZ_CMD_RIGHT | gb28181.PTZ_CMD_ZOOM_IN, 0x80u8, 0u8, 5u8)
let _ = ptz.EncodeHex()
```

### Demuxing MPEG-PS over RTP

```lin
import gb28181

var demux = gb28181.PsDemuxer.New()
demux.WithExpectedSsrc(200000001u32)
let frames = List[gb28181.ElementaryFrame].New()
// Feed RFC 3550 RTP packets (from UDP or RFC 4571 TCP framing)
// _ = demux.FeedRtpPacket(rawRtpSlice, frames)
```

## API Overview

| File | Key Exports |
| --- | --- |
| `errors.lin` | `GbErrorKind`, `GbError` |
| `sip.lin`, `sip_message.lin`, `sip_parse.lin` | `SipLimits`, `SipMethod`, `SipUri`, `SipHeader`, `SipCSeq`, `SipRequest`, `SipResponse`, `SipMessage`, `TryParseSipFrame`, `ParseSipMessage`, `ParseSipRequest`, `ParseSipResponse`, `EncodeSipMessage` |
| `auth.lin`, `auth_digest.lin`, `auth_nonce.lin`, `auth_gb35114.lin` | `DigestAlgorithm` (`Md5`/`Sha256`/`Sm3`), `DigestChallenge`, `DigestCredentials`, `DigestNonceStore`, `ComputeDigestResponse`, `ConstantTimeCompareDigest`, `AnswerDigestChallenge`, `ParseGb35114DeviceCert`, `VerifyGb35114CertSignature`, `SignGb35114Challenge`, `VerifyGb35114Challenge`, `EncryptGb35114MediaKey`, `DecryptGb35114MediaKey` |
| `ptz.lin`, `manscdp.lin`, `manscdp_encode.lin`, `manscdp_parse.lin`, `manscdp_parse_lists.lin` | `PtzCommand` (`Move`/`Stop`/`Preset`/`EncodeBytes`/`EncodeHex`/`DecodeBytes`/`DecodeHex`), `KeepaliveNotify`, `CatalogQuery`, `CatalogResponse`, `CatalogItem`, `DeviceInfo*`, `DeviceStatus*`, `AlarmNotify`, `RecordInfo*`, `DeviceControlPtz`, `Build*Xml`, `ParseManscdpXml` |
| `sdp.lin` | `GbMediaTransport` (`Udp`/`TcpPassive`/`TcpActive`), `GbSessionType`, `GbSdp`, `ValidateGbSsrc10`, `BuildGbSdp`, `ParseGbSdp` |
| `rtp_ps.lin`, `ps_mux.lin`, `ps_demux.lin` | `ElementaryCodec`, `ElementaryFrame`, `RtpPsPacket`, `DecodeRtpPsPacket`, `EncodeRtpPsPacket`, `EncodeRfc4571Frame`, `Rfc4571Framer`, `MuxElementaryToPs`, `PacketizePsToRtp`, `PsDemuxer` |
| `state.lin`, `state_server.lin`, `state_server_ops.lin`, `state_client.lin` | `DeviceState`, `DeviceRecord`, `MediaDialogState`, `MediaDialog`, `GbServerConfig`, `GbServer`, `GbDeviceClient` |
| `transport.lin`, `udp_batch.lin` | (`HAS_NET`) `SipTcpProtocol`, `RtpTcpProtocol`, `ServerTransportSecurity`, `ClientTransportSecurity`, `WrapTlsCustomTransport`, `WrapTlcpCustomTransport`, `ConfigureServerSecurity`, `ConnectClientTransport`, `GbSipTcpServer`, `GbRtpTcpReceiver`, UDP batch receiver |

## Benchmarks

Measured on Apple Silicon (`aarch64-macos`) with `Lin 0.22.0` (`lin bench --opt speed --time 100ms --samples 3 .`, `gb28181 0.1.4`):

| Benchmark | Median (`0.1.4`) | Mean (`0.1.4`) | Throughput (`0.1.4`) | B/op | Allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchSipRequestParse` | `2.7 us` | `2.7 us` | `126.7 MB/s` | `825 B` | `3` |
| `BenchSm3DigestCompute` | `7.3 us` | `7.3 us` | `-` | `77 B` | `1` |
| `BenchManscdpCatalogXmlParse` | `18.4 us` | `18.3 us` | `35.4 MB/s` | `13.2 KB` | `16` |
| `BenchPtzCommandCodec` | `28.2 ns` | `28.1 ns` | `270.7 MB/s` | `0 B` | `0` |
| `BenchMpegPsRtpDemux4K` | `2.7 us` | `2.7 us` | `1.44 GB/s` | `12.2 KB` | `8` |

## License

Licensed under the [Apache License 2.0](LICENSE).
