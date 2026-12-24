# Doubletake | Machine | Easy | Linux

> **Platform:** HackTheBox | **Status:** Retired | **Tools:** nmap, ssh

## Introduction

Doubletake is a reminder that even a service as battle-tested as OpenSSH can carry a logic bug in how it handles edge cases, here, how it validates very long passwords against accounts that have password login disabled. The box also shows how leftover browser data on a compromised account can hand over credentials for another user.

## Methodology

### Enumeration

Started with an `nmap -sC -sV` scan. Two ports open:

- 22 (SSH)
- 80 (HTTP)

SSH was a dead end at first since I had no credentials. The HTTP page required a username and password to view anything, so there was nothing to enumerate there either. The nmap output showed the SSH service version as 10.6, which is what pointed me toward the next step.

### Finding the vulnerability

I searched for known vulnerabilities in that SSH version and found **CVE-2026-123158**, nicknamed **SSHole**. It allows logging into accounts that have password authentication disabled by sending an oversized password (roughly 257-1024 bytes).

The bug works like this:

- An account with password login disabled stores `*` as its password hash in `/etc/shadow`.
- To avoid leaking whether an account exists through timing differences, `sshd` still runs the `crypt()` function on every login attempt, even against a `*` account.
- `crypt()` takes two inputs: the plaintext password and a salt string, and normally returns a freshly computed hash.
- Since `*` isn't a usable salt, `sshd` borrows the hash of another local user to feed into `crypt()` instead.
- `crypt()` enforces a strict 256-byte password length limit. If the supplied password is longer than that, it aborts and returns `*` instead of a real hash.
- So if you send a password longer than 256 bytes, `crypt()` returns `*`, which is then compared against the account's stored password field, which is also `*`.
- `*` equals `*`, so the comparison succeeds and `sshd` lets you in, with no real password needed.

### Foothold

Accounts most likely to have password login disabled (and therefore `*` as their hash) are common system/service accounts, things like `admin`, `alpine`, `root`, and so on. I tried the exploit against `alpine` with an oversized password (around 300-500 characters) and got in.

```
ssh alpine@<target-ip>
# supply a password well over 256 bytes
```

### Lateral movement to bob

Once inside as `alpine`, I ran `ls -la` to look around. There was a `bob` directory I didn't have permission to access, but I also found a `firefox` folder. Inside it was a `logins.json` file, Firefox's stored-logins file, which contained an entry for a local user with an encoded username and password.

The `encType` field in the entry was set to `0`, which means the credentials weren't encrypted at all, just base64-encoded. I decoded both values with a base64 decoder and got the username `bob` and a decoded password.

```
cat ~/.mozilla/firefox/*/logins.json
# base64-decode the encryptedUsername / encryptedPassword fields
```

I used those credentials to SSH in again, this time as `bob`, and retrieved the flag.

## What I Learned

- A CVE can live in software most people assume is rock-solid (OpenSSH); version numbers are always worth checking against recent advisories.
- `sshd`'s defense against account-enumeration-by-timing (always calling `crypt()`, even for disabled accounts) can itself become the vulnerability if `crypt()`'s own length limits aren't accounted for.
- Accounts with password login disabled (`*` in `/etc/shadow`) aren't automatically unreachable, if the authentication logic around them has a flaw.
- Firefox's `logins.json` can hold more than just website credentials, it's worth checking after any foothold, and an `encType` of `0` means the values are only base64-encoded, not actually encrypted.
- Lateral movement between local users is often just a matter of finding one more piece of leftover data, here, a saved browser login belonging to someone else.

## Summary of the Full Chain

1. `nmap -sC -sV` → ports 22 (SSH) and 80 (HTTP) open, HTTP gated behind auth
2. Identified OpenSSH 10.6 from the scan and found CVE-2026-123158 (SSHole)
3. Sent an oversized password (over 256 bytes) to the `alpine` account, exploiting the `crypt()` length-limit bug to bypass password-disabled authentication
4. Logged in as `alpine`
5. Found a `firefox` folder with a `logins.json` file containing a base64-encoded (`encType: 0`) username and password
6. Decoded the credentials → username `bob`
7. Logged into SSH as `bob` using the recovered password
8. Captured the flag

## Remediation

- Patch OpenSSH to a version that fixes CVE-2026-123158.
- Audit `crypt()`-based authentication paths for behavior on oversized input; a function returning a sentinel value like `*` should never be able to match a stored sentinel value.
- Don't leave stored browser profiles (such as Firefox's `logins.json`) accessible to other local users or lying around on a server at all.
- Use Firefox's primary password / proper NSS encryption rather than leaving `encType` at `0` (unencrypted/base64) for stored logins.
