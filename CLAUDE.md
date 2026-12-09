# CLAUDE.md

A public gopass store of fake demo data, used for the Google Play screenshots of [pasaporte-android](https://github.com/elpasaporte/pasaporte-android) and by Play's reviewers (the README has their steps). Every entry, name, address and secret here is made up; nothing in it is real.

- **The recipient** is a throwaway OpenPGP key, `Demo <demo@example.com>` (`.gpg-id`, its public key in `.public-keys/`). Its armored secret key and passphrase are in Parham's gopass at `demo/pasaporte-gpg`; the same secret key, protected by that passphrase, is published as `reviewer/demo-key.asc` for the reviewers. The passphrase goes only into Play Console's "Sign in details", never into this repository.
- **The deploy key** (read-write) is in Parham's gopass at `demo/pasaporte-ssh`.
- **Never add a real entry or a real recipient.** The store exists so that screenshots show nothing private.
- Read and write it with gopass or `gpg` using the demo key only, in a separate `GNUPGHOME`, so the key never enters a personal keyring.
