# ovpn-dco driver

`ovpn-dco/` holds the ovpn-dco-win driver the installer ships: the
amd64 package of the
[3.0.0 release](https://github.com/OpenVPN/ovpn-dco-win/releases/tag/3.0.0)
(a prerelease, built from ae3167c), as it comes in
`ovpn-dco-win-3.0.0-amd64.zip`. uvpn needs 3.0.0 for its multisocket (V3)
ioctls.

There are two builds, signed by Microsoft (attestation): `win11/` for
Windows 11 and Server 2025 (build 22000 and later), `win10/` for older
Windows. The installer puts the one for the machine in
`<install dir>\driver`, where `uvpn-service --install` installs it from.

SHA-256:

```
a01a5f845c513a917b616b2cfa50d6718d1c1e3071aad3dec2ab7937e740d53c  win10/ovpn-dco.cat
a0ce7111e916945110d64a2a40f7ea3ef6d0d6eab45df4f6c0d518e942d8afea  win10/ovpn-dco.inf
5136ce4a94b7e62af1bbf1627676aac8491e03571409ee41af36ac035b223ca7  win10/ovpn-dco.sys
23bc734081045faf79979d813dcf10176019e3cb682da3dd8dd2aa06c64bd680  win11/ovpn-dco.cat
a0ce7111e916945110d64a2a40f7ea3ef6d0d6eab45df4f6c0d518e942d8afea  win11/ovpn-dco.inf
56e37c2995105d530a1ad076402fdd89b34ab8c7312cc41a69400df592e5d169  win11/ovpn-dco.sys
```
