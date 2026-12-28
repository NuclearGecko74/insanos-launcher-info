# InsanosLauncher

InsanosLauncher is a private, non-commercial desktop launcher for Minecraft: Java
Edition, made for a small group of friends. It keeps everyone on the same game
version, Fabric loader, mods and resource packs.

## Download

Get the installer for 64-bit Windows 10 and 11 from the
[latest release](https://github.com/NuclearGecko74/insanos-launcher-info/releases/latest).
The launcher then keeps itself up to date.

Windows may show a SmartScreen warning, because the installer has no code-signing
certificate.

## Status

In development. Sign-in will not work until Mojang approves the application. The
source code is in a private repository.

## Sign-in and game ownership

- Every player signs in with their own Microsoft account, on Microsoft's own page,
  in their web browser. The launcher never sees or asks for the password.
- The launcher uses the OAuth 2.0 authorization code flow with PKCE, as a public
  client without a client secret.
- After sign-in, it requests the player's Minecraft: Java Edition profile. Accounts
  that do not own the game cannot play.
- Authentication is always required. There is no offline-account or unlicensed mode.

## Use of the Minecraft services API

The API is used only to:

1. Complete the official sign-in.
2. Verify that the player owns Minecraft: Java Edition.
3. Read the player's name and UUID, which are needed to start the game.

## Game files

- Minecraft and its Java runtime are downloaded directly from Mojang's official
  servers. They are never modified or redistributed.
- Fabric is downloaded from its official servers.
- The group's administrator selects the mods and resource packs, and each modpack
  is digitally signed.

## Privacy

- The session is stored only on the player's own PC, encrypted for their Windows user.
- Microsoft and Minecraft tokens are sent only to the official Microsoft, Xbox
  and Minecraft services.
- No analytics, ads or payments.

## Contact

Open an issue in this repository.

## Disclaimer

NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR
MICROSOFT.
