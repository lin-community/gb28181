# gb28181

[English](README.md) | 简体中文

纯 Lin 实现的 GB/T 28181-2016/2022 与 GB 35114 视频监控信令与媒体协议库。采用严格的 Sans-IO 协议核心与按目标条件编译（`BuildTarget.HAS_NET`）的 `smart-socket` TCP/TLS/TLCP 传输适配器，全面复用 Lin 社区既有协议库，零重复实现 XML、RTP/SDP、国密、ASN.1、TLS 或 Socket 引擎。

- 最低要求：**Lin `>=0.22.0-rc.1`**（[`github.com/linlang-dev/lin`](https://github.com/linlang-dev/lin)）
- 100% 纯 Lin 内存安全实现（零原生 FFI 或外部 C 绑定，`0 unsafe`）
- 直接复用 `lin-community/rtsp`（RTP/SDP）、`lin-community/xml`（禁 XXE 的 MANSCDP XML）、`lin-community/gm`（SM2/SM3/SM4）、`lin-community/asn1`（X.509/DER）、`lin-community/bytes`、`lin-community/smart-socket`、`lin-community/tls` 与 `lin-community/tlcp`
- 跨目标零告警通过（`--include-tests`）：`native`、`x86_64-linux`、`x86_64-windows`、`wasm32-wasi`、`js-none`（Sans-IO 核心）

## 核心特性

1. **Sans-IO SIP 信令核心（`sip.lin`、`state.lin`）**：
   - 严格 RFC 3261 / GB/T 28181 请求与响应编解码（`REGISTER`、`INVITE`、`ACK`、`BYE`、`MESSAGE`、`SUBSCRIBE`、`NOTIFY`、`CANCEL`、`OPTIONS`），支持紧凑头展开、CRLF 帧安全校验、重复 `Content-Length` 走私防护以及头/体字节上限控制。
   - 提供 `GbServer` 与 `GbDeviceClient` Sans-IO 状态机，覆盖设备注册与过期、Keepalive 心跳超时扫描、多通道 Catalog 目录表、PTZ 云台控制以及 `INVITE`/`ACK`/`BYE` 媒体会话管理。
2. **认证与国密安全（`auth.lin`）**：
   - 支持 RFC 2617 / RFC 7616 HTTP Digest 认证（`MD5`、`SHA-256` 与 **GB/T 28181-2022 国密 `SM3`**），通过 `std.crypto.ConstantTimeEq` 实现常量时间比对，内置 `DigestNonceStore` 强制执行 Nonce 过期与严格递增 `nc` 防重放。
   - 提供 GB 35114 SM2/SM3/SM4 安全凭据校验钩子（`ParseGb35114DeviceCert`、`VerifyGb35114CertSignature`、`SignGb35114Challenge`、`VerifyGb35114Challenge`、`EncryptGb35114MediaKey`、`DecryptGb35114MediaKey`），完全基于 `gm` 与 `asn1`。
3. **MANSCDP XML 与 8 字节 PTZ 编解码（`manscdp.lin`）**：
   - 基于 `xml.XmlWriter` 与 `xml.ParseWith`（默认彻底禁用 DTD/ENTITY XXE 展开），覆盖 `Keepalive`、`Catalog`、`DeviceInfo`、`DeviceStatus`、`Alarm`、`RecordInfo` 与 `DeviceControl`。
   - 完整实现 GB/T 28181 附录 A 8 字节 PTZ 控制指令编解码器（`PtzCommand`），严格校验首字节 `0xA5`、字节 1 校验半字节及字节 7 模 256 校验和。
4. **GB/T 28181 SDP 与 MPEG-PS over RTP（`sdp.lin`、`rtp_ps.lin`）**：
   - 基于 `rtsp.ParseSdp`/`rtsp.FormatSdp` 扩展 GB/T 28181 SDP：10 位数字 `y=` SSRC 校验、`f=` 媒体格式描述、UDP 以及 TCP 被动/主动模式。
   - 实现 RFC 4571 TCP 分帧（`EncodeRfc4571Frame`、`Rfc4571Framer`）与 ISO/IEC 13818-1 MPEG-PS 复用/解复用（`Pack Header 0xBA`、`System Header 0xBB`、`PSM 0xBC`、`PES 0xE0/0xC0`），提取 H.264、H.265、G.711A/U、AAC 基本流帧，对畸形/截断/超长包具备严格边界检查。
5. **`smart-socket` 传输适配器（`transport.lin`，`HAS_NET`）**：
   - 提供 `SipTcpProtocol`（`Protocol[SipMessage]`）、`RtpTcpProtocol`（`Protocol[RtpPsPacket]`）、`GbSipTcpServer` 与 `GbRtpTcpReceiver`，并通过 `ServerTransportSecurity`（`Plain`、`Tls13`、`Tlcp11`）无缝接入 `tls` 与 `tlcp`。

## 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/gb28181" = "^0.1.2"
```

## 快速上手

### Sans-IO SIP 注册（国密 SM3 Digest）、目录查询与 PTZ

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

// 1. 首次 REGISTER -> 401 Unauthorized（下发 SM3 Digest 挑战）
let r1 = device.BuildRegister(3600, "call-reg-1")
let resp401 = match server.HandleRequest(r1, "127.0.0.1:15060", 1700000000) {
	.Ok(r) => r
	.Err(e) => panic e.ToString()
}

// 2. 携带 SM3 Digest 凭据再次 REGISTER -> 200 OK（重复提交同一 nc 将返回 403 拒绝）
let r2 = match device.BuildRegisterWithAuth(resp401, 3600, "call-reg-1", "cnonce-01") {
	.Ok(req) => req
	.Err(e) => panic e.ToString()
}
let _ = server.HandleRequest(r2, "127.0.0.1:15060", 1700000001)

// 3. 编码 8 字节 GB/T 28181 PTZ 云台控制指令
let ptz = gb28181.PtzCommand.Move(1u16, gb28181.PTZ_CMD_RIGHT | gb28181.PTZ_CMD_ZOOM_IN, 0x80u8, 0u8, 5u8)
let _ = ptz.EncodeHex()
```

### 解复用 MPEG-PS over RTP 流

```lin
import gb28181

var demux = gb28181.PsDemuxer.New()
demux.WithExpectedSsrc(200000001u32)
let frames = List[gb28181.ElementaryFrame].New()
// 送入来自 UDP 或 RFC 4571 TCP 帧的 RFC 3550 RTP 包
// _ = demux.FeedRtpPacket(rawRtpSlice, frames)
```

## API 概览

| 文件 | 主要导出 |
| --- | --- |
| `errors.lin` | `GbErrorKind`、`GbError` |
| `sip.lin` | `SipLimits`、`SipMethod`、`SipUri`、`SipHeader`、`SipCSeq`、`SipRequest`、`SipResponse`、`SipMessage`、`TryParseSipFrame`、`ParseSipMessage`、`ParseSipRequest`、`ParseSipResponse`、`EncodeSipMessage` |
| `auth.lin` | `DigestAlgorithm`（`Md5`/`Sha256`/`Sm3`）、`DigestChallenge`、`DigestCredentials`、`DigestNonceStore`、`ComputeDigestResponse`、`ConstantTimeCompareDigest`、`AnswerDigestChallenge`、`ParseGb35114DeviceCert`、`VerifyGb35114CertSignature`、`SignGb35114Challenge`、`VerifyGb35114Challenge`、`EncryptGb35114MediaKey`、`DecryptGb35114MediaKey` |
| `manscdp.lin` | `PtzCommand`（`Move`/`Stop`/`Preset`/`EncodeBytes`/`EncodeHex`/`DecodeBytes`/`DecodeHex`）、`KeepaliveNotify`、`CatalogQuery`、`CatalogResponse`、`CatalogItem`、`DeviceInfo*`、`DeviceStatus*`、`AlarmNotify`、`RecordInfo*`、`DeviceControlPtz`、`Build*Xml`、`ParseManscdpXml` |
| `sdp.lin` | `GbMediaTransport`（`Udp`/`TcpPassive`/`TcpActive`）、`GbSessionType`、`GbSdp`、`ValidateGbSsrc10`、`BuildGbSdp`、`ParseGbSdp` |
| `rtp_ps.lin` | `ElementaryCodec`、`ElementaryFrame`、`RtpPsPacket`、`DecodeRtpPsPacket`、`EncodeRtpPsPacket`、`EncodeRfc4571Frame`、`Rfc4571Framer`、`MuxElementaryToPs`、`PacketizePsToRtp`、`PsDemuxer` |
| `state.lin` | `DeviceState`、`DeviceRecord`、`MediaDialogState`、`MediaDialog`、`GbServerConfig`、`GbServer`、`GbDeviceClient` |
| `transport.lin` | （`HAS_NET`）`SipTcpProtocol`、`RtpTcpProtocol`、`ServerTransportSecurity`、`ClientTransportSecurity`、`WrapTlsCustomTransport`、`WrapTlcpCustomTransport`、`ConfigureServerSecurity`、`ConnectClientTransport`、`GbSipTcpServer`、`GbRtpTcpReceiver` |

## 基准测试

实测环境：Apple Silicon（`aarch64-macos`），`Lin 0.22.0-rc.1`（`lin bench --opt speed --samples 5 --time 200ms .`）：

| 基准项 | `0.1.1` | `0.1.2` | 加速比 | 吞吐（`0.1.2`） | 分配次数/次 |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchSipRequestParse` | `6.0 us` | `2.6 us` | `2.31x` | `131.6 MB/s` | `39 -> 3` |
| `BenchSm3DigestCompute` | `12.7 us` | `9.8 us` | `1.30x` | `-` | `19 -> 1` |
| `BenchManscdpCatalogXmlParse` | `74.6 us` | `18.3 us` | `4.08x` | `35.6 MB/s` | `334 -> 16` |
| `BenchPtzCommandCodec` | `28.4 ns` | `27.7 ns` | `1.03x` | `275.1 MB/s` | `0 -> 0` |
| `BenchMpegPsRtpDemux4K` | `6.0 us` | `2.9 us` | `2.07x` | `1.34 GB/s` | `19 -> 9` |

## 许可证

采用 [Apache License 2.0](LICENSE) 开源许可协议。
