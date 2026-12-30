<h3 align="center">
  <a href="https://github.com/aperturerobotics" target="_blank" rel="noopener noreferrer">
    <img height="100" src="https://github.com/aperturerobotics/.github/blob/3baf7d875b181ba290c3f7aba9eb4db53f7db0b5/images/aperture-logo.png" alt="Aperture Robotics">
  </a>
  <br/>
  &nbsp;
</h3>
<h3 align="center">
  Modular, lightweight, cross-platform apps with Go and TypeScript.
</h3>
<p align="center">
  Aperture Robotics builds Spacewave, SkiffOS, and the open-source<br />
  Go, TypeScript, and WebAssembly libraries behind them.
</p>
<h3 align="center" style="margin-top: 5px">
  <a href="https://discord.gg/KJutMESRsT">
    <img src="https://img.shields.io/discord/803825858599059487.svg?label=Discord&logo=Discord&colorB=7289da&style=for-the-badge" alt="Support Server" />
  </a>
</h3>

## [Spacewave][spacewave]

Spacewave is a private place for your files, notes and apps. Open it in your
browser and start right away, with no account and no server to set up.

- **Yours**: Your data stays on your devices, or wherever you choose to keep it
- **Private**: Everything is end-to-end encrypted
- **Works offline**: Keep working without an internet connection
- **In sync**: Your devices connect directly to each other to stay up to date
- **Better together**: Invite people to a Space and work on it together, live
- **Free and open source**: Add paid cloud storage only if you want it

[**Open Spacewave →**][spacewave] · [**View the source code →**][spacewave-code]

[spacewave]: https://spacewave.app
[spacewave-code]: https://github.com/s4wave/spacewave

## Projects

Spacewave is built on the App Stack below. To build your own application on it,
start from [the project template].

[the project template]: https://github.com/aperturerobotics/template

### App Stack

- [**ControllerBus**][controllerbus] - Build modular Go applications from configurable control loops
- [**Bifrost**][bifrost] - Peer-to-peer networking with pluggable transports, now part of Spacewave
- [**GoScript**][goscript] - Compile Go to TypeScript
- [**IsoJS**][isojs] - Run untrusted JavaScript in pure Go, in isolates you can pause and resume

[controllerbus]: https://github.com/aperturerobotics/controllerbus
[bifrost]: https://github.com/s4wave/spacewave/tree/master/net
[goscript]: https://github.com/s4wave/goscript
[isojs]: https://github.com/s4wave/IsoJS

### <img src="https://raw.githubusercontent.com/skiffos/SkiffOS/master/resources/images/skiff-icon.png" alt="SkiffOS logo" width="28" height="28" style="vertical-align: bottom"/> SkiffOS

[SkiffOS] is a minimal Linux distribution designed to run containers on embedded
devices. It uses [Buildroot] to cross-compile a tiny system image with support
for Docker and other container runtimes. You can run any Linux distribution or
application in a container on the device.

[SkiffOS]: https://github.com/skiffos/skiffos
[Buildroot]: https://buildroot.org

### Lightweight Protobuf

These Protobuf implementations generate code instead of using reflection, which
keeps binaries small and fast, especially in WebAssembly.

- [**StaRPC**][starpc] - Protobuf 3 RPC services over any stream multiplexer
- [**protobuf-es-lite**][protobuf-es-lite] - Lightweight TypeScript protobuf implementation
- [**protobuf-go-lite**][protobuf-go-lite] - Lightweight Go protobuf implementation
- [**protobuf-project**][protobuf-project] - Template repository for projects using protobufs

[starpc]: https://github.com/aperturerobotics/starpc
[protobuf-es-lite]: https://github.com/aperturerobotics/protobuf-es-lite
[protobuf-go-lite]: https://github.com/aperturerobotics/protobuf-go-lite
[protobuf-project]: https://github.com/aperturerobotics/protobuf-project

[protobuf-es] and [protobuf-go] aim to implement the full specification. The
**lite** libraries stay simpler by covering only the base proto2 and proto3
specs, including RPCs.

[protobuf-es]: https://github.com/bufbuild/protobuf-es
[protobuf-go]: https://github.com/protocolbuffers/protobuf-go

### QuickJS WASI Reactor

Run the [QuickJS-NG] JavaScript engine in Go and TypeScript. The WASI reactor
model lets the host call into the engine repeatedly instead of blocking until a
script exits.

- [**quickjs**][quickjs] - QuickJS-NG fork with WASI reactor build target
- [**go-quickjs-wasi**][go-quickjs-wasi] - Go module with embedded QuickJS-NG WASI command binary
- [**go-quickjs-wasi-reactor**][go-quickjs-wasi-reactor] - Go module with embedded QuickJS-NG WASI reactor binary
- [**js-quickjs-wasi-reactor**][js-quickjs-wasi-reactor] - Run QuickJS-NG in browsers and other JavaScript environments

[QuickJS-NG]: https://github.com/quickjs-ng/quickjs
[quickjs]: https://github.com/paralin/quickjs
[go-quickjs-wasi]: https://github.com/paralin/go-quickjs-wasi
[go-quickjs-wasi-reactor]: https://github.com/aperturerobotics/go-quickjs-wasi-reactor
[js-quickjs-wasi-reactor]: https://github.com/aperturerobotics/js-quickjs-wasi-reactor

### Blood

Libraries for the [Blood] programming language:

- [**BloodJS**][bloodjs] - Confined JavaScript isolates in pure Blood
- [**blood-webrtc**][blood-webrtc] - WebRTC data channels and media, ported from [Pion]
- [**blood-crypto**][blood-crypto] - Cryptography and TLS bindings to libsodium, rustls, BoringSSL, OpenSSL, and Web Crypto
- [**blood-cli**][blood-cli] - Build command-line apps with nested commands, typed flags, and shell completion

[Blood]: https://blood-lang.org
[Pion]: https://github.com/pion/webrtc
[bloodjs]: https://github.com/s4wave/BloodJS
[blood-webrtc]: https://github.com/s4wave/blood-webrtc
[blood-crypto]: https://github.com/s4wave/blood-crypto
[blood-cli]: https://github.com/aperturerobotics/blood-cli

### Libraries

Common Go/TypeScript libraries:

- [**Common**][common] - Generate Protobuf code for Go, TypeScript, C++, and Rust without installing protoc
- [**Util**][util] - Go utilities for concurrent programming
- [**go-kvfile**][go-kvfile] - File format for storing a compressed key/value store

Lightweight or modified forks of other libraries:

- [**Cayley**][cayley] - Graph database for Go, forked from [cayleygraph]
- [**cli**][cli] - Reflection-free command-line app library for Go, forked from [urfave/cli]
- [**FlexLayout**][flex-layout] - Drag-and-drop layout manager for React
- [**fastjson**][fastjson] - Reflection-free JSON parser and validator for Go
- [**go-brotli-decoder**][go-brotli-decoder] - Pure Go Brotli decompressor
- [**go-indexeddb**][go-indexeddb] - Low-level IndexedDB driver for Go in WebAssembly
- [**goprotowrap**][goprotowrap] - Package-at-a-time wrapper for protoc
- [**json-iterator-lite**][json-iterator-lite] - Minimal reflection-free JSON encoding and decoding for Go

[cayley]: https://github.com/aperturerobotics/cayley
[cli]: https://github.com/aperturerobotics/cli
[urfave/cli]: https://github.com/urfave/cli
[fastjson]: https://github.com/aperturerobotics/fastjson
[flex-layout]: https://github.com/aperturerobotics/flex-layout
[go-brotli-decoder]: https://github.com/aperturerobotics/go-brotli-decoder
[go-indexeddb]: https://github.com/aperturerobotics/go-indexeddb
[go-kvfile]: https://github.com/aperturerobotics/go-kvfile
[goprotowrap]: https://github.com/aperturerobotics/goprotowrap
[json-iterator-lite]: https://github.com/aperturerobotics/json-iterator-lite
[cayleygraph]: https://cayley.io/
[util]: https://github.com/aperturerobotics/util
[common]: https://github.com/aperturerobotics/common

## Support

If you have a question, open a [GitHub issue][github-issue], [email us], or ask
on [Discord][discord].

[github-issue]: https://github.com/aperturerobotics/.github/issues/new
[discord]: https://discord.gg/KJutMESRsT
[email us]: mailto:hello@aperture.us

## License

Most projects are licensed MIT/Apache-2.0.

See the `LICENSE` file in each repository.
