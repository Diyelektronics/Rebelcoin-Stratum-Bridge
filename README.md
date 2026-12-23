# DIY EleKtronics Rebelcoin Stratum Bridge

**Version 1.0.0-beta**

A lightweight Python-based Stratum V1 bridge for solo mining Rebelcoin using your own Rebelcoin Core node.

Developed by DIY EleKtronics.

## Overview

Mine Rebelcoin directly through your own Core node without relying on a third-party mining pool. Mining rewards are paid directly to the configured Rebelcoin wallet address.

## Features

- Local solo mining
- Stratum V1 protocol
- SHA-256d mining
- Direct Rebelcoin Core RPC communication
- Automatic mining job generation
- Share validation
- Automatic block submission
- SegWit support
- Version rolling support
- Configurable mining difficulty
- Mining activity logging
- No mandatory developer fee

## Requirements

- Windows 10 or Windows 11
- Fully synchronized Rebelcoin Core node
- Python 3.12 (tested version)
- Git
- Compatible SHA-256 mining hardware
- Local network connectivity

## Default Ports

| Service | Port |
|---|---|
| Rebelcoin Core RPC | 10506 |
| Rebelcoin Stratum Bridge | 3338 |

## Installation

[Windows Installation Guide](INSTALL-WINDOWS.md)

## Troubleshooting

[Troubleshooting Guide](TROUBLESHOOTING.md)

## Development Status

This is a beta release. The original operational bridge has successfully mined Rebelcoin blocks and received mature mining rewards directly into a local Rebelcoin Core wallet. The cleaned-up public release requires additional testing. Mining rewards are not guaranteed.

## Security

- Never share your RPC credentials.
- Never publish your personal pool.conf file.
- Keep RPC access restricted to localhost.
- Restrict Stratum access to authorized mining devices.
- Do not expose RPC or Stratum ports directly to the internet.

## Support DIY EleKtronics

- YouTube: https://www.youtube.com/@DIYELEKTRONICKITS
- GitHub: https://github.com/Diyelektronics
- Ko-fi: https://ko-fi.com/diyelektronics

## License

Released under the MIT License. See LICENSE for details.

## Disclaimer

This software is provided as-is, without warranty. Users are responsible for securing their systems, wallets and mining equipment.

Copyright 2026 DIY EleKtronics
