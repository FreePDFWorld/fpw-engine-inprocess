# fpw-engine-inprocess

Open-source PDF and image processing microservice powering [FreePDFWorld](https://freepdfworld.org).

> **Status:** Repository initialized and prepared for source code publication. Application source files will be uploaded in the next step.

## Overview

`fpw-engine-inprocess` is a standalone Spring Boot (Java 17) HTTP microservice designed to run document and image manipulation workloads in an isolated internal process:

- **PDF Manipulation** (Apache PDFBox): merge, split, rotate, extract pages, image ↔ PDF conversions, and text diffing.
- **PDF Security & Signing** (iText 7 + BouncyCastle): AES-256 locking/unlocking, permissions, permanent region redaction, PAdES/CMS digital signing, and signature inspection.
- **Image Compression & Format Support** (Thumbnailator + `webp-imageio`): JPEG/PNG resizing, compression, and WebP codec support.

## License

This repository is licensed under the **GNU Affero General Public License v3.0 (`AGPL-3.0-only`)**. See [`LICENSE`](LICENSE) for the full license text.

Because this service uses **iText 7** (`AGPL-3.0`), publishing the complete corresponding source code here satisfies AGPL-3.0 Section 13 source-availability obligations for users interacting with the service over a network.

Third-party dependency licenses and explicit dual-license elections (`logback` under **LGPL-2.1**, `jakarta.annotation-api` under **GPL-2.0 with Classpath Exception**) are documented in [`THIRD-PARTY-NOTICES.txt`](THIRD-PARTY-NOTICES.txt).

## Prerequisites (When Building Source)

- **Java 17** (JDK 17)
- **Apache Maven 3.8+**

## Configuration & Secrets Hygiene

In production, configure signing certificates via environment variables — never commit production certificates or secrets:

```bash
PDF_SIGNING_KEYSTORE=/path/to/your/cert.pfx
PDF_SIGNING_KEYSTORE_PWD=your-password
PDF_SIGNING_KEY_ALIAS=your-alias
```

If using a split PEM public certificate and private key:

```bash
PDF_SIGNING_KEYSTORE=/path/to/public_cert.pem
PDF_SIGNING_PRIVATE_KEY_PATH=/path/to/private_key.pem
```

## Security

Please report security vulnerabilities responsibly as described in [`SECURITY.md`](SECURITY.md).

## Links

- **Website:** https://freepdfworld.org
- **Terms of Service:** https://freepdfworld.org/terms-of-service
- **Security Practices:** https://freepdfworld.org/security
- **Developer Portal:** https://developers.freepdfworld.org