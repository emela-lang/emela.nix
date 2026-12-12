# emela-lang/emela.nix (archived)

The Nix flake for [Emela](https://github.com/emela-lang/emela) now lives in the emela repository
itself, and this repository is no longer updated. Its last pin is 0.10.0.

```sh
# The prebuilt binary of the latest release
nix run github:emela-lang/emela

# Install it into your profile
nix profile install github:emela-lang/emela

# Build from source
nix run github:emela-lang/emela#emela-source
```

As a flake input:

```nix
{
  inputs.emela.url = "github:emela-lang/emela";
  # overlays.default adds pkgs.emela, pkgs.emela-source and pkgs.emelaVersions."<version>"
}
```

The release workflow of emela records the hashes of each release's tarballs in
[`nix/versions.json`](https://github.com/emela-lang/emela/blob/main/nix/versions.json).
