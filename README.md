# demo-store

A gopass store of fake demo data for [Pasaporte](https://github.com/elpasaporte/pasaporte-android), used for its Google Play screenshots and by Google Play's reviewers. Every entry, name, address and secret here is made up; nothing in it is real.

The entries are encrypted for a throwaway OpenPGP key, `Demo <demo@example.com>`. Its public key is in `.public-keys/`, and its secret key, protected by a passphrase, is `reviewer/demo-key.asc`. The key opens only this store.

## Open the store in Pasaporte

1. Download [`reviewer/demo-key.asc`](https://raw.githubusercontent.com/elpasaporte/demo-store/main/reviewer/demo-key.asc) to the phone.
2. Open Pasaporte. On the "Set up" screen, tap **Import key file** and select `demo-key.asc`.
3. In **Git URL**, type `https://github.com/elpasaporte/demo-store.git`. Keep the branch `main`.
4. Under "SSH deploy key", tap **Generate key**. The store is public, so the key does not need to be added anywhere.
5. Tap **Clone the store**.
6. Open any entry and type the key's passphrase when Pasaporte asks for it.

The store is read-only for everybody except its maintainers, so a change in the app cannot be pushed.
