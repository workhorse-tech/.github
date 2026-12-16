# Workhorse

## Workhorse Skills (`whs`)

`whs` installs and updates agent skills. Its releases are in [workhorse-tech/whs](https://github.com/workhorse-tech/whs/releases).

This key signs the checksum list of each `whs` release:

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIM1EcPJBikLgixD35OHN1LahTLY+7bQBiYWvjGetg7/a
```

The signer identity is `whs-release`, and the signature namespace is `whs-release`.
The same key is in [`keys/`](https://github.com/workhorse-tech/whs/tree/main/keys) of the release repository. If the two differ, do not install the release.
