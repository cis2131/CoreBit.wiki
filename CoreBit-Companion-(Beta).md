## CoreBit Companion is a SSH client and launcher app for Web pages, RDP, and Winbox.

It is a tool for network managers that need quick and easy access to devices.
It loads all devices from CoreBit servers separated by Workspaces, but can also be used standalone without a CoreBit server.

Companion app will also be used to launch respective programs, when called from CoreBit Web.
Connection settings will also be loaded from CoreBit, and if user has write access, it can create new ones.

Connections in CoreBit holds the type/protocol, but not passwords. Passwords can be saved to computer local credentials vault, or synced as a encrypted blob on the CoreBit server, but they are personal to the user.

CoreBit Companion will attempt to log in directly to SSH, RDP or Winbox if possible. otherwise the password til be copied to users clipboard, so it can be pasted.

The apps for windows, mac and linux can be downloaded here:

[Mac](https://licensing.corebit.ease.dk/companion/corebit-companion-0.2.0-mac-universal.dmg)

[Windows](https://licensing.corebit.ease.dk/companion/corebit-companion-0.2.0-win-x64-setup.exe)

[Linux](https://licensing.corebit.ease.dk/companion/corebit-companion-0.2.0-linux-x86_64.AppImage)

The apps are in Beta, so they are not signed yet, so if you can't live with that, you will have to wait for final release.

To configure a workspace, you will ned to generate a user API key in CoreBit (On users own profile page, not in settings)
Enter CoreBit server url, and the api key (Please note that copying key with copy button in CoreBit only works when page is served via https).
Use the "Enable secure credential sync for this workspace" to generate a secure user vault on the CoreBit server.
When configured you can set an encryption key for the vault. This key needs to be used on all computers that needs access to the vault.
Passphrase can't be recovered, if you forget the key, the vault is lost forever.

In the settings menu, you can configure path to winbox, if not in path, and you can choose to use Comapanion build in SSH client (Works on both Windows and Mac)

# Encryption in CoreBit Companion

The app uses **three different layers** of encryption depending on what's being protected and where it's stored.

---

## 1. Local credential storage (per-machine)
**Where:** Connection passwords, vault passphrases, server defaults — saved on the user's computer.

**Mechanism:** Two-tier with fallback.
- **Primary: OS-native keychain** via `keytar`
  - macOS → **Keychain Access** (Apple's keychain)
  - Windows → **Credential Manager**
  - Linux → **Secret Service** (GNOME Keyring, KWallet)
  - Encryption is handled by the OS (typically AES with a master key tied to user login)

- **Fallback: Electron `safeStorage`** (when keytar is unavailable)
  - macOS → AES-128-GCM with a key in the Keychain
  - Windows → DPAPI (Data Protection API)
  - Linux → libsecret if available, otherwise base64 (no real encryption)
  - Stored in a JSON file in the userData directory

**Threat model:** Protects against another user on the same machine reading your credentials. Not protected against an attacker who gets your login session.

---

## 2. Vault blob (synced across machines via CoreBit server)
**Where:** The encrypted blob uploaded to your CoreBit server — contains all your credentials, server defaults, and personal devices.

**Mechanism:** Strong password-based encryption.

| Component | Algorithm | Notes |
|-----------|-----------|-------|
| **Key derivation** | **Argon2id** | Memory: 64 MB, Iterations: 3, Parallelism: 1, Output: 32 bytes |
| **Salt** | 16 random bytes per encryption | Stored alongside ciphertext |
| **Cipher** | **AES-256-GCM** | Authenticated encryption |
| **IV (nonce)** | 12 random bytes per encryption | Stored alongside ciphertext |
| **Auth tag** | 16 bytes (GCM) | Detects tampering |



**Threat model:** Protects against:
- A compromised CoreBit server (server only sees an opaque blob)
- A leaked vault file (without the passphrase, it's computationally infeasible to break)
- Tampering (GCM auth tag fails on any modification)

The passphrase itself is stored locally in the OS keychain (layer 1) so the user only enters it once per machine.

---

## Summary table

| Data | Storage location | Encryption |
|---|---|---|
| Connection passwords (local) | OS keychain or safeStorage | OS-managed (DPAPI/Keychain/Secret Service) |
| Vault passphrase (local) | OS keychain or safeStorage | OS-managed |
| Vault blob (synced to server) | CoreBit server | Argon2id + AES-256-GCM |
| SSH session data | In-flight | SSH-2 protocol (server-negotiated) |
| API requests | In-flight | TLS (https) |

