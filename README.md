# ipa-signer-web

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](./LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-Express%204-339933?style=flat-square&logo=nodedotjs&logoColor=white)](./package.json)
[![C++ Addon](https://img.shields.io/badge/Native-C%2B%2B%20N--API%20(zsign)-00599C?style=flat-square&logo=cplusplus&logoColor=white)](./binding.gyp)

Web service & native Node.js C++ addon (`node-addon-api`) wrapping `zsign` to re-sign iOS `.ipa` bundles with an Apple signing certificate and mobile provisioning profile over HTTP.

## Architecture

```mermaid
flowchart LR
  Client["Multipart HTTP Upload (ipa, cert, mobileProvision)"] -->|"POST /sign"| Express["Express Server (server.js)"]
  Express -->|"exec(./zsign) or Native Addon"| Signer["zsign C++ Engine (src/zsign.cpp + MachO/OpenSSL)"]
  Signer -->|"Signed Bundle"| Output["output.ipa Download Response"]
```

## Quick Start

### Prerequisites

- Node.js with `node-gyp` build toolchain (C++17 compiler, OpenSSL headers)

### Build Native Addon & Start Server

```bash
git clone https://github.com/tranhoangtu-it/ipa-signer-web.git
cd ipa-signer-web
npm install
npx node-gyp rebuild
node server.js
```

The HTTP server listens on `http://localhost:3000` (`POST /sign` accepts `ipa`, `cert`, and `mobileProvision` form-data fields).

## Docker

```bash
docker build -f dockerfile -t ipa-signer-web .
docker run -p 3000:3000 ipa-signer-web
```

## Repository Structure

```text
ipa-signer-web/
├── binding.gyp        # node-gyp native C++17 addon build configuration
├── server.js          # Express multipart upload & download server (:3000)
├── zsign_cli.js       # Child-process wrapper invoking zsign CLI
├── index.js           # Native N-API module entrypoint (./build/Release/zsign)
├── dockerfile         # Container image recipe
├── package.json       # Express, Multer, node-addon-api dependencies
└── src/               # C++ zsign Mach-O / OpenSSL signing sources
```

## License

Licensed under the [MIT License](./LICENSE).
