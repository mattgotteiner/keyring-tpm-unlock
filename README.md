# keyring-tpm-unlock

Unlock the GNOME keyring automatically during SSH logins by storing the keyring password as a TPM-bound secret on the host.

This project is intended for headless or remote Linux systems where you want SSH sessions to gain access to an existing GNOME keyring collection without typing the keyring password on every login.

## How it works

- `systemd-creds` stores the keyring password as a machine-bound credential using TPM2.
- A small hook in `~/.ssh/rc` runs during SSH login.
- That hook decrypts the stored credential locally on the host.
- The decrypted password is passed to a helper that unlocks the default Secret Service collection over the session D-Bus.

The scripts are written to run directly from any checkout location; they do not require the repository to live at a fixed path.

## Security model

This setup is designed to:

- protect secrets at rest if disks or backups are stolen
- keep the keyring password bound to the local machine's TPM
- make routine SSH logins more convenient on trusted hosts

It does **not** protect against an attacker who can already log in as the target user on the machine. If an attacker can act as that user, they can usually trigger the same unlock path.

## Requirements

The target host should have:

- Bash
- Python 3
- `systemd-creds` with TPM2 support
- access to `/dev/tpmrm0`
- a running user D-Bus session
- a Secret Service implementation such as GNOME Keyring
- Python D-Bus bindings available to `python3`

## Repository layout

- `bin/grant-tpm-access` - one-time root helper to let a chosen user access the TPM resource manager
- `bin/enroll-keyring-password` - prompts for the keyring password and stores it as a TPM-bound credential
- `bin/decrypt-keyring-password` - decrypts the stored credential to stdout
- `bin/unlock-keyring-with-password` - unlocks the default keyring collection using a supplied password source
- `bin/ssh-keyring-login-hook` - silent hook intended for SSH logins
- `bin/install-ssh-hook` - installs or updates the `~/.ssh/rc` hook block
- `bin/check-keyring-status` - prints `locked` or `unlocked`
- `bin/doctor` - reports prerequisites and current state

## Quick start

Clone the repository anywhere under your home directory, then run the setup steps below.

### 1. Grant TPM access

On many distributions, the target user must be able to read `/dev/tpmrm0`. Run this once as root:

```bash
sudo /path/to/keyring-tpm-unlock/bin/grant-tpm-access <username>
```

Then fully disconnect and log back in so the new group membership applies.

### 2. Enroll the keyring password

Run:

```bash
/path/to/keyring-tpm-unlock/bin/enroll-keyring-password
```

By default, this writes the TPM-bound credential to:

```text
~/.local/share/keyring-tpm-unlock/login.keyring.cred
```

That credential is machine-specific state and should never be committed to version control.

### 3. Install the SSH hook

Run:

```bash
/path/to/keyring-tpm-unlock/bin/install-ssh-hook
```

This creates or updates `~/.ssh/rc` so that SSH logins silently invoke the repository's `bin/ssh-keyring-login-hook`.

### 4. Validate

In a fresh SSH session, run:

```bash
/path/to/keyring-tpm-unlock/bin/check-keyring-status
```

If setup is working, the result should be:

```text
unlocked
```

You can also run:

```bash
/path/to/keyring-tpm-unlock/bin/doctor
```

to inspect TPM access, credential presence, and other prerequisites.

## Configuration

These environment variables can be used to override the defaults:

- `KEYRING_TPM_STATE_DIR`
- `KEYRING_TPM_CREDENTIAL_PATH`
- `KEYRING_TPM_CREDENTIAL_NAME`
- `KEYRING_TPM_PCRS`
- `KEYRING_TPM_DECRYPT_HELPER`
- `KEYRING_HEADLESS_UNLOCK_HELPER`
- `KEYRING_TPM_HOOK_PATH`
- `KEYRING_TPM_HOOK_TIMEOUT_SECONDS`

## Notes

- Enrollment must be done separately on each machine because the credential is TPM-bound.
- The SSH hook is intentionally quiet and exits successfully in non-applicable cases.
- This repository does not install system packages for you; use your distribution's packages for TPM, D-Bus, and GNOME Keyring support.
