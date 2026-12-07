<div align="center">

<a href="https://getsmartable.app"><img src="https://raw.githubusercontent.com/getsmartableapp/.github/main/profile/assets/banner.png" width="100%" alt="Smartable — swap across chains, keep your keys. A self-custody wallet for Android: native BTC, ETH and ZEC, every route compared and checked on your phone before you sign."></a>

<br>

[![Release](https://img.shields.io/github/v/release/getsmartableapp/android?label=release&color=0f766e)](https://github.com/getsmartableapp/android/releases)
[![Android 11+ · arm64](https://img.shields.io/badge/Android-11%2B%20%C2%B7%20arm64-0f766e?logo=android&logoColor=white)](https://getsmartable.app/get)
[![Non-custodial](https://img.shields.io/badge/custody-non--custodial-0f766e)](https://getsmartable.app/security)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/16847/badge)](https://www.bestpractices.dev/projects/16847)

**[Website](https://getsmartable.app)** ·
**[Download](https://getsmartable.app/get)** ·
**[Docs](https://docs.getsmartable.app)** ·
**[Security](https://getsmartable.app/security)** ·
**[Core source](https://github.com/getsmartableapp/core)**

</div>

---

## Cross-chain swaps from your own wallet

<table>
<tr>
<td width="50%" valign="top"><img src="https://raw.githubusercontent.com/getsmartableapp/.github/main/profile/assets/cross-chain-swap.svg" width="328" alt="A schematic of Smartable's cross-chain swap: 0.1 BTC to about 3.525 ETH, two routes compared and the one that gives the most chosen"></td>
<td valign="top">

**Bitcoin to Ether, Ether to Zcash, Cardano to Bitcoin — on one screen.**
Pick what you pay and what you want. The wallet asks every route that serves
the pair and puts them side by side, ranked by what you receive.

- **Native coins.** BTC, ZEC, RUNE, ADA and OSMO move as themselves, unwrapped.
- **Compared for you.** THORChain, Maya, Osmosis, LI.FI and 0x, each quoted.
- **Checked on your phone.** Recipient, asset and amount, read from what you sign.
- **Followed to arrival.** From the chain it leaves to the chain it reaches.
- **No sign-up.** No account to create; your keys stay on your phone.

</td>
</tr>
</table>

<p align="center"><a href="https://getsmartable.app/get"><img src="https://raw.githubusercontent.com/getsmartableapp/.github/main/profile/assets/download-android.svg" width="260" alt="Download for Android"></a><br><sub>Android 11 or later, 64-bit ARM · <a href="#get-the-app">check the file before you install it</a></sub></p>

### More routes

<table>
<tr>
<td width="50%" align="center" valign="top"><img src="https://raw.githubusercontent.com/getsmartableapp/.github/main/profile/assets/swap-usdt-tron-btc.svg" width="328" alt="A schematic: 1,000 USDT on TRON to about 0.0161 BTC through THORChain"><br><br><b>Tether on TRON → Bitcoin</b><br>USDT out, real bitcoin in, through THORChain.</td>
<td width="50%" align="center" valign="top"><img src="https://raw.githubusercontent.com/getsmartableapp/.github/main/profile/assets/swap-usdc-ethereum-base.svg" width="328" alt="A schematic: 1,000 USDC on Ethereum to about 992.50 USDC on Base through LI.FI"><br><br><b>USDC from Ethereum to Base</b><br>The same coin on another chain, bridges compared.</td>
</tr>
</table>

<table>
<tr>
<td width="50%" align="center" valign="top"><img src="https://raw.githubusercontent.com/getsmartableapp/.github/main/profile/assets/swap-eth-zec.svg" width="328" alt="A schematic: 0.5 ETH to about 1.124 ZEC through THORChain"><br><br><b>Ether → Zcash</b><br>Native ZEC to your own Zcash address.</td>
<td width="50%" align="center" valign="top"><img src="https://raw.githubusercontent.com/getsmartableapp/.github/main/profile/assets/swap-eth-usdc.svg" width="328" alt="A schematic: 0.5 ETH to about 852.97 USDC on Ethereum through 0x"><br><br><b>A swap on one chain</b><br>Several venues asked; an exact approval, never unlimited.</td>
</tr>
</table>

<sub>The figures are examples. Bitcoin to Ether is a quote of 25 November 2026; the
others follow market prices of 27 November 2026. A quote in the app is live and
can differ.</sub>

## Self-custody

Smartable Wallet is a self-custody, multi-chain wallet for Android. Each wallet
has its own recovery phrase, and no company holds your coins — not even us.
Recovery phrases and private keys are designed to remain encrypted on your
phone or inside the hardware wallet you connect. There is no backend signer and
no recovery key held by Smartable.

The wallet asks nothing of a blockchain until you connect a network. Balances,
sends and history then go from your phone to that connection alone, never
through Smartable.

## At a glance

| Area | Details |
|---|---|
| **Platform** | Android 11 or later on a 64-bit ARM phone (arm64-v8a), as a direct APK download |
| **Networks** | 84 mainnets: 53 EVM networks, Bitcoin and its family, Zcash (transparent addresses), Solana, TON, XRP Ledger, Cardano, Polkadot, the Cosmos zones, THORChain, Kaspa, Starknet, the Internet Computer and more — [full list](https://getsmartable.app/networks). Mainnets only: no test networks, no test mode |
| **Accounts** | BIP-39 recovery phrases, several wallets side by side; imported private keys (EVM, TRON, Solana, Bitcoin); Ledger, Trezor and Keystone; watch-only (an EVM address or ENS name, or one Bitcoin address) |
| **Unlock** | Wallet password of 12+ characters, a six-digit app PIN and biometric quick unlock. The phone's own passcode or pattern never opens the wallet |
| **Backup** | Recovery phrase, or a SLIP-39 split backup (2-of-3 or 3-of-5): one share stays on the phone, the others go to Google Drive, MEGA, Backblaze B2 or paper |
| **dApps** | WalletConnect (Reown WalletKit) and a built-in dApp browser |
| **Swaps and bridges** | 0x, LI.FI, Jupiter, THORChain, Maya, Osmosis, STON.fi, Sirius and Stellar's own exchange; bridges through Across, Stargate and CCTP |
| **Languages** | English, Español, Deutsch, Français, Italiano, 简体中文, 日本語, 한국어, Türkçe, Polski, Português, ไทย, Bahasa Indonesia |
| **License** | The app is proprietary; its [core](#open-source-core) is Apache-2.0 |

## How it works

- **Your connection, chosen by you.** Nothing is built in by default. A network
  is connected with your own node-provider account (Alchemy, Infura, Ankr,
  dRPC, Dwellir), an endpoint of your own, or a public endpoint from the
  built-in catalogue, and each is checked against that network's mainnet — its
  chain ID or genesis — before it is stored. Endpoints and keys are encrypted
  on the phone and never sent to Smartable. A network you have not connected is
  asked nothing.
- **No AI access.** There is no AI connector, relay, token or background
  access. *Analyze with AI* composes a text with the public addresses you pick,
  and you share it yourself.
- **Quiet by default.** No remote notifications and no Firebase. Crash reports
  are off until you turn them on.

## Security in depth

<details>
<summary><b>Before you sign</b> — what the wallet reads and refuses</summary>

- **Review.** Network, sender, recipient, asset, amount, network fee and a
  summary of any contract call, with a simulation where the network supports
  one. Unknown calldata is never described as a safe transfer, and `eth_sign`
  is refused.
- **Approvals.** Smartable's own swaps approve exactly the amount traded, never
  an unlimited allowance. An unlimited approval or permit asked for by a dApp
  is named as such and confirmed on its own; where the site cannot be verified,
  it is refused by default.
- **Swaps and bridges.** The recipient, the asset and the minimum received are
  read from what is signed. A cross-chain route is offered only where these
  can be checked on the phone; otherwise it is withheld, not offered with a
  warning. An approval and a swap are always separate confirmations.
- **Screening.** Lookalike addresses are flagged before you send, and addresses
  are checked against official sanctions lists on the device.
- **Modified phones.** On a rooted or jailbroken phone the wallet does not sign
  with keys kept on it, does not connect to dApps and does not create or import
  keys. Balances, history and your recovery phrase stay available.
- **One broadcast.** A transaction whose broadcast result is uncertain is shown
  as pending, and the wallet never offers to send the same payment again.

</details>

<details>
<summary><b>How keys are protected</b> — storage, unlock and the Rust key core</summary>

- Secrets are stored encrypted in the platform keystore or not at all — there is
  no plaintext fallback. A secret that cannot be decrypted is reported, never
  deleted.
- Each recovery phrase is sealed under a random key of its own; the password
  only wraps that key. Unlock keys are sealed by Android Keystore (StrongBox
  where present, otherwise the TEE).
- Passwords, PINs and passphrases are normalised to Unicode NFC, then derived
  with PBKDF2-HMAC-SHA256 at 600,000 rounds. Split-backup shares are sealed with
  Argon2id (64 MiB).
- The PIN first passes through a key held in the phone's key store, and every
  place a secret is typed shares one wrong-guess counter. Its wait runs on the
  boot clock, so changing the date does not end a lockout.
- The seed and every key derived from it are held in a Rust key core, which
  signs a transaction or a message only after reading it itself. Releases use
  it from 3.0.0.
- From 3.1.0 a new recovery phrase is made in the key core and its words are
  shown as pictures the core draws. A phrase, a split-backup share or a
  private key is typed on the wallet's own keyboard straight into the core,
  not through the phone's keyboard app.

</details>

## Get the app

Android 11 or later on a 64-bit ARM phone. Download from
[getsmartable.app/get](https://getsmartable.app/get), the
[GitHub releases](https://github.com/getsmartableapp/android/releases) or the
[GitLab releases](https://gitlab.com/getsmartable-app/android/-/releases) — the
same file.

<details>
<summary><b>Check the file before you install it</b> — its SHA-256 and the signer's certificate</summary>

```bash
shasum -a 256 -c SHA256SUMS            # Linux: sha256sum -c SHA256SUMS
apksigner verify --print-certs smartable-*.apk
```

The signer's certificate SHA-256 must be:

```text
a620bbde76e011db72c5ded72c4c4dc37ab57fb02f91ac840286bd628568e335
```

The same value is published on [getsmartable.app/get](https://getsmartable.app/get)
and in each GitLab release. If any of them differ, do not install the file.

</details>

## Open-source core

[Smartable Wallet Core](https://github.com/getsmartableapp/core) publishes the
part of the app that keeps it non-custodial on the phone: the Rust key core
that holds the seed and every key and signs, how a typed password becomes key
material, where secrets are stored, how the PIN and its lockout work, how a
recovery phrase is split for backup, and the hardware key the wallet is sealed
under. It is licensed under Apache-2.0; the current version is 3.0.0, and each
release here comes with `SHA256SUMS` and a SLSA build-provenance attestation.
The same releases are on [GitLab](https://gitlab.com/getsmartable-app/core).

No independent security audit has been completed.

## Security reports

Please report suspected vulnerabilities privately to
[hello@getsmartable.app](mailto:hello@getsmartable.app), not in a public issue.

<details>
<summary><b>Support the author</b> — voluntary contributions in USDC, USDT or bitcoin</summary>

Smartable is built and maintained by its author. If the app is useful to you,
you can send a voluntary contribution to one of the addresses below.

<table>
<tr>
<td align="center" width="50%" valign="top">
<b>USDC · USDT</b><br>
Network: Ethereum (ERC-20)<br><br>
<img src="https://raw.githubusercontent.com/getsmartableapp/.github/main/profile/assets/support-ethereum.svg" width="180" alt="QR code of the author's address on Ethereum (ERC-20)"><br><br>
<code>0x7f53aC883F250DCff43F957cB86f75f5F09a18Ae</code><br><br>
Send only USDC or USDT, and only on Ethereum. Other tokens or networks may not reach the author.
</td>
<td align="center" width="50%" valign="top">
<b>Bitcoin · BTC</b><br>
Network: Bitcoin<br><br>
<img src="https://raw.githubusercontent.com/getsmartableapp/.github/main/profile/assets/support-bitcoin.svg" width="180" alt="QR code of the author's address on Bitcoin"><br><br>
<code>bc1qne6cl9lw40fgdnzqcx5hhdn94cnf474tzzclna</code><br><br>
Send only bitcoin, and only on the Bitcoin network. Other coins or networks may not reach the author.
</td>
</tr>
</table>

**Check the address.** The app shows the same Ethereum address under
Settings → About → Support the author, and only after it has checked
Smartable's signature on it. Both addresses are also on
[getsmartable.app/support-the-author](https://getsmartable.app/support-the-author).
Compare them before you send.

**Voluntary.** A contribution is entirely voluntary. It is not a payment for
services and does not unlock features, priority support or any other benefit.
It does not create an entitlement to future development or change how the app
works.

Please check the asset, network and address carefully before sending.
Contributions are not refundable. Do not contribute if you expect anything in
return.

Each party is responsible for their own tax and reporting obligations under
applicable law.

</details>

---

<sub>Smartable™ is non-custodial software. Private keys are designed to remain
on your device, and you are responsible for your own keys. Confirmed blockchain
transactions may be irreversible, and Smartable cannot reverse them. Nothing
here is investment advice. [Terms of Use](https://getsmartable.app/terms) ·
[Privacy Policy](https://getsmartable.app/privacy) ·
[Disclosures](https://getsmartable.app/disclosures)</sub>
