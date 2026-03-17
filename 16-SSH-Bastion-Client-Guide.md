# SSH Bastion Client Guide

This page shows the recommended client setup for DomNexDomain SSH Bastion.

Important:
- The bastion is a jump/forward gateway.
- It does **not** provide an interactive shell on the bastion host.
- Only `direct-tcpip` channels are supported by design.
- SSH deny events are security-signaled into Threat Intel (for brute-force and repeated abuse handling).

## Prerequisites

- SSH bastion listener enabled in DomNexDomain (for example `:2222`)
- A subdomain route configured in `SSH Bastion Routes` (for example `bastion.example.com -> 10.0.0.10:22`)
- A generated/imported SSH key assigned to that route
- Private key downloaded from Web UI (`.key`/`.pem`/`.ppk`)

## Linux/macOS (OpenSSH)

Direct command:

```bash
ssh -o IdentitiesOnly=yes -i ~/.ssh/alice.key -J alice@bastion.example.com:2222 root@10.0.0.10
```

Recommended SSH config (`~/.ssh/config`):

```sshconfig
Host domnex-bastion
  HostName bastion.example.com
  Port 2222
  User alice
  IdentityFile ~/.ssh/alice.key
  IdentitiesOnly yes

Host target-197
  HostName 10.0.0.10
  User root
  ProxyJump domnex-bastion
  IdentityFile ~/.ssh/alice.key
  IdentitiesOnly yes
```

Then connect with:

```bash
ssh target-197
```

## Windows PowerShell (OpenSSH)

Use OpenSSH private key (`.key` or `.pem`), not `.ppk` and not `.pub`.

Working command:

```powershell
$k = "C:\Users\<win-user>\.ssh\alice.key"
ssh -o IdentitiesOnly=yes -i $k -J alice@bastion.example.com:2222 root@10.0.0.10
```

If ProxyJump does not pass your key correctly on your client build, use explicit ProxyCommand:

```powershell
$k = "C:\Users\<win-user>\.ssh\alice.key"
ssh -o "ProxyCommand=ssh -i `"$k`" -o IdentitiesOnly=yes -p 2222 -W %h:%p alice@bastion.example.com" -o IdentitiesOnly=yes -i "$k" root@10.0.0.10
```

Windows SSH config (`C:\Users\<user>\.ssh\config`):

```sshconfig
Host domnex-bastion
  HostName bastion.example.com
  Port 2222
  User alice
  IdentityFile C:/Users/<win-user>/.ssh/alice.key
  IdentitiesOnly yes

Host target-197
  HostName 10.0.0.10
  User root
  ProxyJump domnex-bastion
  IdentityFile C:/Users/<win-user>/.ssh/alice.key
  IdentitiesOnly yes
```

## MobaXterm / PuTTY

Use `.ppk` key from Web UI.

Session:
- Remote host: target host IP/FQDN (for example `10.0.0.10`)
- Remote port: `22`
- User: target host user (for example `root`)

Gateway / Jump Host:
- Host: bastion FQDN (for example `bastion.example.com`)
- Port: `2222`
- User: bastion key identity user (for example `alice`)
- Key: `.ppk`

## Common Errors

### `Server refused to open main channel: Unknown channel type`

Cause:
- Client tries a normal shell login to bastion.

Fix:
- Use ProxyJump/ProxyCommand/gateway mode to connect through bastion to the target host.

### `Permission denied (publickey)` at bastion

Cause:
- Wrong private key file, key mismatch, or key not assigned to the route.
- Source IP currently in Threat Intel soft/hard block state.

Fix:
1. Confirm local key fingerprint.
2. Confirm same fingerprint exists in DomNexDomain key list.
3. Confirm key is linked to the correct bastion route.
4. Force `IdentitiesOnly=yes`.
5. Check `Threat Intel` and `Strategic Intel -> Investigations` for `ssh.bastion.auth.blocked` and related trace data.

### `WARNING: UNPROTECTED PRIVATE KEY FILE!` (Windows)

Cause:
- Private key ACL too open.

Fix:
- Restrict ACL to your user + `SYSTEM`.

## Key File Types

- `.key` / `.pem`: OpenSSH private key (Linux/macOS/Windows OpenSSH)
- `.ppk`: PuTTY private key (PuTTY, MobaXterm)
- `.pub`: OpenSSH public key
- `.ssh2`: RFC4716 public key
