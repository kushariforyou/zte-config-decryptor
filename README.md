# ZTE config.bin Decryptor

A single-file, **100% client-side** web app that decrypts a ZTE router `config.bin` backup and shows the PPPoE username & password (plus any Wi-Fi credentials) it contains. Handy when you're switching modems and don't want to call ISP support for your login.

Open `index.html` in any browser, drop in your `config.bin`, and it decrypts **locally** — the file is never uploaded anywhere, and the app makes no network calls (it only loads two crypto libraries from a CDN).

## Features

- Parses the ZTE container format (header → signature → payload) and auto-detects the payload type.
- Supports payload **types 0, 2, 3, 4 and 6**: AES-128-ECB and AES-256-CBC (SHA-256-derived key/IV), including nested / double-wrapped payloads, then zlib decompression.
- Ships the full **known-key table and key generators** (static keys, signature-, serial- and MAC-derived keys), so it works across a wide range of ZTE models with no extra input.
- Optional **Advanced** fields (serial / MAC / long password) for units that derive their key per-device.
- Extracts PPPoE `Username`/`Password` from the `PPPIF` table (and Wi-Fi SSID/keys), and shows the full decrypted XML.

## Usage

1. Export `config.bin` from your old router's backup/restore page.
2. Open `index.html`, drop the file in, click **Decrypt**.
3. Copy the username/password into your new modem's PPPoE settings.

If decryption fails, fill in the device **serial** and **MAC** (printed on the router's label) under *Advanced* and try again — some models key the config on the device identity.

> Use this only on configuration backups from **your own** devices to recover **your own** credentials.

## Credits

This is a browser port. All of the genuinely hard work — reverse-engineering the ZTE `config.bin` format, the encryption schemes, and recovering the device keys — was done by others. Full credit to them:

- **[`mkst/zte-config-utility`](https://github.com/mkst/zte-config-utility)** by [@mkst](https://github.com/mkst) and its contributors — the reference implementation of the container format, the encryption/decompression logic, and the known-key & keygen tables that this app faithfully reimplements in JavaScript. This project is essentially a browser front-end for their findings.
- [@CarlosAPSouza](https://github.com/CarlosAPSouza) — ZTE H1600 key work contributed to the above project.
- **tasos meletlidis (l34n)** — the [Exploit-DB paper EDB-52191](https://www.exploit-db.com/exploits/52191) and [write-up](https://i0.rs/) documenting the ZTE ZXHN H168N V3.1 config key and decryption flow.
- **[RouterPassView](https://www.nirsoft.net/utils/router_password_recovery.html)** (NirSoft) — reference for ZTE models that use the serial number as the encryption key.

If you maintain one of these projects and want the credit adjusted (or removed), please open an issue.

## How it works (short version)

1. Read the 128-byte ZTE header, the signature block (contains the model string, e.g. `ZXHN H168N V3.1`), and the 60-byte payload header which gives the **payload type**.
2. For an encrypted type, read the chunk header, then try every candidate key (known keys first, then MAC/serial/signature-derived ones) and decrypt. A decrypt is accepted when the output begins with a valid inner payload magic, a zlib header, or XML.
3. If the decrypted data is itself a payload (double-wrapped), recurse; if it's a type-0 (compressed) payload, decompress the zlib blocks.
4. Parse the resulting `<DB>` XML for the `PPPIF` (PPPoE) and Wi-Fi tables.

## Libraries

- [crypto-js](https://github.com/brix/crypto-js) (AES, SHA-256, MD5)
- [pako](https://github.com/nodeca/pako) (zlib inflate)

## License

MIT — see [LICENSE](LICENSE).
