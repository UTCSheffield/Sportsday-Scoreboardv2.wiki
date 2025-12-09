I recommend you use [NixOS](https://nixos.org) or a system with Nix installed and flakes enabled.

# With Nix/NixOS
1. Clone the git repository
2. Run `nix develop`
3. `bun install`
4. Start building

# Without Nix
1. Clone the git repository
2. Install rust, bun and sqlite
3. `bun install`
4. Start building

# General
To build the frontend run `bun scripts/build.ts`
To build the backend run `cargo run` or `cargo build`