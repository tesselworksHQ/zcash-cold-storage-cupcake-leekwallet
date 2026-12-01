# Cold Storage for ZEC with Cupcake or LeekWallet

A cold-storage wallet keeps your spending keys on a device that never touches the internet. A second device, connected to
the network, holds only a **viewing key**: it syncs, shows your balance, gives you receive addresses and builds
transactions, but it cannot spend. Every send is carried to the offline device, checked there, signed there, and carried
back to be broadcast.

This guide covers two ways to build such a wallet for Zcash without buying a commercial hardware wallet:

| | **Cupcake** (Cake Labs) | **LeekWallet Zcash** (0xOucan) |
|---|---|---|
| What it is | A free app that turns a spare phone into an offline signer | An open-source DIY hardware wallet on an ESP32-S3 board (about $25 in parts) |
| Online partner | Cake Wallet (Android, iPhone, iPad) | Zcash LeekWallet app, the LeekWallet Zodl fork, a Chrome extension, a Zingo fork or the `zecz` CLI |
| Link between them | QR codes only | USB or Bluetooth (encrypted, 6-digit code), or animated QR |
| Seed | 12-word BIP39 (new); 12 or 24 words on restore | 12 or 24-word BIP39, made on the board |
| Status (1 December 2026) | Released: Zcash since Cupcake 1.2.0 (17 November 2026) | Experimental and **not audited**; see the warning in Part 2 |

Both apps only ever give the online device a viewing key. Anyone who gets that device can see your balance and history,
but cannot move your ZEC.

---

## Part 1: Cupcake + Cake Wallet

### What you need

- **The signer:** a spare Android phone (or another phone you can dedicate to this). Ideally it is used for nothing else.
- **The online phone:** your everyday phone with **Cake Wallet 6.5.4 or later** (Android, iPhone or iPad). The Cake Wallet
  desktop apps for macOS and Linux don't include Zcash.
- **Cupcake 1.2.0 or later** on the signer. Get it from the links on [docs.cakewallet.com/cupcake](https://docs.cakewallet.com/cupcake)
  or the [cake-tech/cupcake releases](https://github.com/cake-tech/cupcake/releases), which list a SHA-256 hash for each APK.
- Paper (or metal) and a pen for the seed.

### Step 1. Prepare the signer phone

1. Factory-reset the spare phone if it was used before.
2. Install Cupcake while the phone is still online, and check the APK hash against the release page if you sideload it.
3. **Take the phone offline for good:** turn on airplane mode, turn off Wi-Fi, Bluetooth and mobile data, and remove the SIM
   card. Cupcake never needs the internet: everything it receives and sends goes through its camera and screen.

### Step 2. Create the Zcash wallet in Cupcake

1. Open Cupcake, tap **Continue** on the welcome screen and walk through (or **Skip**) the introduction.
2. On **Choose Currency**, pick **Zcash (ZEC)** and tap **Confirm**. Each Cupcake wallet holds one coin.
3. Tap **Create new wallet**. (To bring in a seed you already have, tap **Restore wallet** and enter a 12- or 24-word BIP39
   seed.)
4. **Create your PIN**, or tap **Switch to password** to use a password. Confirm it and enter it again.
5. Name the wallet (or tap the refresh icon for a random name) and tap **Continue**. Leave **Add passphrase** unticked unless
   you know you need it: a seed passphrase creates a completely different wallet, and if you forget it, the seed alone
   cannot restore your funds.
6. Read the **IMPORTANT** notes, tap **Show me the seed** and write the 12 words down on paper. Never photograph them or type
   them into an online device.
7. Tap **Verify seed** and pick the correct word for each question until you see **Seed verified**, then **Continue**.

You can see the seed (and the viewing key) again later from the Cupcake menu (☰) under **Seed and keys**.

### Step 3. Pair Cupcake with Cake Wallet (watch-only)

1. In Cupcake, open the menu (☰) and tap **Link to Cake Wallet**. Cupcake shows a QR code with the wallet's **name and
   viewing key**, not the seed.
2. In Cake Wallet on your online phone, tap **Wallets** in the bottom bar, then **Restore Wallet**, then **Cupcake App**, and
   scan Cupcake's QR code.
3. Cake Wallet opens **Restore from keys** with the name and viewing key filled in. The restore height reads **0** because
   the QR code doesn't carry one. **Set "Restore from date" to a few days before you created the wallet in Cupcake**, then
   tap **Restore**. (Left at 0, Cake Wallet scans the whole chain from the Sapling upgrade, block 419,200, which can take
   many hours. If you restored an older seed into Cupcake, use a date before that wallet's first transaction.)

The wallet opens in Cake Wallet and starts syncing. From now on you check your balance and receive in Cake Wallet, and you
approve every send in Cupcake.

### Step 4. Receive ZEC

In Cake Wallet tap **Receive**. A Cupcake wallet offers three address types:

- **Shielded** (*Default (Ironwood)*): use this one when you can.
- **Unified** (*Compatible Shielded*): for senders whose wallet doesn't support the newest shielded pool yet.
- **Public** (*Static & Transparent*): only when the sender (for example an exchange) can't send to a shielded address.
  Transparent addresses are public on the chain, like Bitcoin's.

Rotating transparent addresses and legacy Sapling addresses are not available for a Cupcake wallet.

Tip: send a small test amount first, and make sure it shows up before you move the rest.

### Step 5. Send ZEC (sign offline)

1. **Build it in Cake Wallet.** Tap **Send**, enter the address and amount, tap **Continue**, check the amount, address and fee,
   and swipe **Swipe to send**. Nothing is broadcast yet: Cake Wallet shows an animated QR code with the unsigned
   transaction. (Cake Wallet must be fully synced before you can send.)
2. **Review and sign in Cupcake.** On the Cupcake home screen tap the scan button in the middle and point the camera at Cake
   Wallet's QR code. A counter shows how many parts it has read; hold steady until it finishes. Cupcake shows **Confirm
   transaction** with the network fee, amount and destination address. **Check them against what you typed in Cake Wallet**,
   then swipe **Swipe to confirm**. Cupcake signs offline.
3. **Broadcast from Cake Wallet.** Cupcake now shows an animated QR code with the signed transaction. In Cake Wallet, tap
   **Scan QR Code** under its own QR code and scan Cupcake's. Cake Wallet broadcasts as soon as it has read the whole code
   and shows **Transaction sent!**. (Cupcake's screen says to tap "Continue" in Cake Wallet; the button is labelled **Scan QR
   Code**.)

Sends always come from your shielded balance.

### Step 6. Shield ZEC that arrived at a Public address

Cake Wallet does not shield a Cupcake wallet automatically, because every shielding transaction must be signed in Cupcake.
The home-screen balance only counts shielded ZEC.

1. When ZEC is waiting at a Public address, Cake Wallet shows **Unshielded Funds Detected** under the balance. Tap it, then tap
   **Shield Funds** on the **Shield Device Funds** sheet.
2. Scan the animated QR code with Cupcake. **Confirm transaction** shows your own shielded address and the amount minus the
   fee. Swipe **Swipe to confirm**.
3. In Cake Wallet tap **Scan QR Code** and scan Cupcake's signed code. Once it confirms, the ZEC is in your shielded balance.

If the amount is very small, Cake Wallet says it is below the minimum that can be shielded; wait until more arrives.

### Good habits with Cupcake

- Keep the signer phone offline forever. If it ever has to go online again (for example to update Cupcake), treat that as a
  risk and consider moving funds to a fresh seed afterwards.
- Keep the seed on paper in a safe place, and a second copy somewhere else. If you used a passphrase, store it separately
  from the seed.
- Test your backup: restore the seed into Cupcake on another offline device (or after a reset) with a small amount in the
  wallet, before you store larger amounts.
- Always compare the address and amount on Cupcake's **Confirm transaction** screen with what you meant to send. A
  compromised online phone can build a different transaction; the offline screen is what you trust.

---

## Part 2: LeekWallet Zcash (DIY hardware wallet)

> **Read this first.** LeekWallet Zcash is experimental and **has not been audited**. The board has **no secure element, no
> secure boot and no flash encryption**, so anyone who holds the board can read its flash and attack the PIN offline. The
> project itself says: use testnet, or only amounts you could lose on mainnet. Its own docs: [Security and
> limits](https://zcash.leekwallet.xyz/docs/security/).
>
> **NU7 note (as of 1 December 2026):** the released v0.1.0 apps and Zodl fork 3.17.0-leek.2 don't know the NU7 activation
> height (block 3,543,405, 6 November 2026), so their mainnet sends are rejected by the network (funds stay safe). The fix
> is on the project's main branch but not yet in a release. Check the [Known
> issues](https://zcash.leekwallet.xyz/docs/releases/known-issues/) page before you rely on it for mainnet, or build from
> source.

### What you need

From the project's [shopping list](https://zcash.leekwallet.xyz/docs/getting-started/shopping-list/) (match the
specification, not the photo):

- **ESP32-S3 "CAM" board, N16R8** (16 MB flash, 8 MB PSRAM, camera and microSD slot, USB-C). Avoid N8R2 / N4 variants.
- **1.5" SH1107 OLED, 128×128, I2C** (4 pins). Not the SPI version, not an SSD1306 128×64.
- **EC11 rotary encoder module** (5 pins: GND, +, SW, DT, CLK).
- **One momentary push button** (this is Cancel).
- **A 1 kΩ resistor**, female-female Dupont jumper wires, and a **USB-C data cable** (not charge-only).
- Optional: a microSD card (FAT32) for an encrypted seed backup, a breadboard, a soldering iron.

A colour-screen kit (240×240 with the knob and Cancel built in) is also supported; QR signing was tested on that kit.

Tip from the project: buy the parts from more than one seller. They hold no secrets, and no seller knows it is shipping a
wallet.

### Step 1. Wire the board

Power every module from **3V3, never 5V**.

| Module pin | Board pin |
|---|---|
| OLED VCC / GND | 3V3 / GND |
| OLED SCL | GPIO21 |
| OLED SDA | GPIO47 |
| Encoder + / GND | 3V3 / GND |
| Encoder CLK | GPIO44 (header label **RX**) |
| Encoder DT | GPIO43 (header label **TX**), **through the 1 kΩ resistor** |
| Encoder SW (press = OK) | GPIO42 |
| Cancel button | GPIO14 and GND |

Full details, pinout and first-boot fixes (upside-down screen, reversed knob, dark screen): [Hardware and
wiring](https://zcash.leekwallet.xyz/docs/getting-started/hardware/).

**Controls:** turn the knob to move, push it for OK, press Cancel to go back or reject. **Hold Cancel to lock the board.**

### Step 2. Verify and flash the firmware

The firmware decides what your board signs, so check it before you trust it. The project recommends building from source
(the build is reproducible: your build must match the published hashes byte for byte). If you use the prebuilt release:

1. Download the firmware image, `SHA256SUMS` and `SHA256SUMS.sig` from the
   [release page](https://github.com/0xOucan/leekwallet-zcash/releases).
2. Verify the signature with the `allowed_signers` file from the repository at the release tag (and compare the key with
   `github.com/0xOucan.keys`), then check the hashes:

   ```bash
   git clone https://github.com/0xOucan/leekwallet-zcash
   git -C leekwallet-zcash show v0.1.0:allowed_signers > allowed_signers
   ssh-keygen -Y verify -f allowed_signers -I <signer identity from allowed_signers> -n file -s SHA256SUMS.sig < SHA256SUMS
   sha256sum -c --ignore-missing SHA256SUMS
   ```

   Anything other than `Good "file" signature` and `OK` for every file means: don't use the files.
3. Flash a **new** board with the **provision** image (`leekwallet-s3cam-<version>-provision.bin`, written at `0x0`), using the
   web flasher on [zcash.leekwallet.xyz](https://zcash.leekwallet.xyz) (Chrome or Edge on a desktop) or `esptool`. For later
   updates use the **update** image (written at `0x10000`), which keeps your wallet. **The provision image erases every wallet
   on the board.**

Step by step: [Verify and flash](https://zcash.leekwallet.xyz/docs/getting-started/flashing/).

No board yet? The website has a simulated board you can wire, unlock and walk through a fake testnet send with, in the
browser.

### Step 3. First setup: PIN, seed, network

1. Power on and push the knob at the splash screen.
2. **Set a PIN** (turn to pick each digit, push to select). Too many wrong PINs wipe the board.
3. **Create a seed** on the board (12 or 24 BIP39 words, with optional dice rolls for extra entropy), or import one. Choose
   where the seed lives:
   - **Vault:** encrypted in the board's flash under a key derived from your PIN. Convenient, but remember the flash itself
     is not encrypted, so a stolen board can be attacked offline.
   - **Temp Seed (stateless):** nothing is stored; you type the seed at every session. The strongest choice if theft of the
     board is a concern.
   - **SD card:** an encrypted `.zkv` file on the microSD card, unlocked with its own passphrase.
4. **Write the words on paper (or metal)** and check them word by word against the board. Note the **ZFP** (seed fingerprint,
   "ZFP" plus eight hex characters) on the home screen: a restore with the wrong passphrase shows a different ZFP.
5. **Test the restore before you fund the wallet.** A backup you have never restored from is not a backup yet.
6. **Settings → Network:** choose **Mainnet** for ZEC (or Testnet for TAZ to practise). The board refuses requests for the
   other network.

Don't reuse a seed from another wallet on this board, and keep any BIP39 passphrase in a different place from the seed.
Details: [First setup](https://zcash.leekwallet.xyz/docs/getting-started/first-setup/).

### Step 4. Connect a watch-only wallet

The board never gives the seed to any app; apps get the viewing key. Pick one app
([Apps](https://zcash.leekwallet.xyz/docs/apps/)):

- **Zcash LeekWallet** (Linux, Windows, macOS, Android 64-bit): the project's own full wallet.
- **LeekWallet Zcash for Android** (a Zodl fork, arm64 phones only; use **3.17.0-leek.2 or later**).
- A Chrome extension, a Zingo fork (not an official Zingo release) and the `zecz` command line.

**Over USB or Bluetooth** (one link at a time, set on the board under **Settings → Link**):

1. Unlock the board with its PIN.
2. In the app, choose **Connect** (Zodl fork: **Add a hardware wallet → LeekWallet**, pick USB or Bluetooth, press **Start**).
3. The app and the board each show **six digits**. Compare them. If they match, press **ALLOW** on the board; if not, press
   Cancel.
4. The app reads the board's account (viewing key, addresses, seed fingerprint, birthday), creates the watch-only wallet and
   syncs.

**Fully air-gapped, by QR:** on the board, **Main menu → View key**, confirm the warning, and scan the animated QR with the
app (**Import from the View key QR**). This is a one-way export, not pairing. QR support is on the project's main branch;
see the NU7 note above for what is released.

### Step 5. Receive

Before you share a receive address, have the board confirm it is its own: **Verify on device** (Zodl fork) or **Verify on
the board** (Zcash LeekWallet, Chrome). The board refuses an address that isn't its own, which protects you from a
compromised phone or computer showing a wrong address. Send a small test amount first.

### Step 6. Send (sign on the board)

1. Build the send in the app as usual (recipient, amount, memo) and pick the link: USB, Bluetooth or **QR**.
2. Over QR the app shows an animated code; on the board choose **Scan** and hold the board about 30 cm from the screen
   (from a phone screen it takes roughly 40-90 seconds; from a laptop screen 13-20 seconds).
3. **Read the board's screens:** it checks that every spend is its own, recomputes the transaction, and shows each output
   and the memo. Press **ACCEPT** only if they match what you meant to send.
4. The board returns only the signatures (over the link, or as a QR the app's camera reads). The app adds the proofs and
   broadcasts.

Transparent funds in a LeekWallet account are shielded the same way: start **Shield** in the app and sign on the board.

---

## Which one should I use?

- **Cupcake** if you want a released, simpler setup and have a spare phone: everything goes by QR, and the online side is
  Cake Wallet.
- **LeekWallet** if you want a dedicated, open, buildable device and enjoy verifying and building it yourself, and you
  accept that it is experimental and unaudited: keep only small amounts on it for now.

Either way, the same rules apply:

1. The seed is written on paper (or metal), never photographed, never typed into an online device.
2. Test the backup before you put real money in.
3. Check every address and amount on the **offline** device's screen before you sign.
4. Start with a small amount.

## Sources

- Cake Wallet docs: [Getting started with Cupcake](https://docs.cakewallet.com/cupcake/getting-started) and
  [Zcash on Cupcake](https://docs.cakewallet.com/cupcake/zcash)
- [Cupcake releases](https://github.com/cake-tech/cupcake/releases) (v1.2.0: "Add support for Zcash")
- LeekWallet Zcash docs: [zcash.leekwallet.xyz/docs](https://zcash.leekwallet.xyz/docs/) and code at
  [0xOucan/leekwallet-zcash](https://github.com/0xOucan/leekwallet-zcash)
- Zcash Community Forum: [Introducing LeekWallet](https://forum.zcashcommunity.com/t/introducing-leekwallet-zcash-a-diy-hardware-wallet-you-can-build-for-about-25/58642)
