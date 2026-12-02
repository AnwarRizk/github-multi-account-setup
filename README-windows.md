# GitHub Multi-Account Setup on Windows

Windows version of the [main guide](README.md). It shows how to use **multiple GitHub accounts** (personal, work, client, and so on) on one Windows machine without mixing up authentication or commit identity.

The concepts are identical to the main guide. Only the commands, paths, and a few Windows-specific details (the `ssh-agent` service, file permissions, and file extensions) differ.

> **Prefer a Linux-like experience?** If you use **Git Bash** (installed with Git for Windows), you can follow the [main guide](README.md) as written. This page is for **PowerShell** users and for the Windows-specific gotchas that affect everyone.

---

## Table of contents

0. [Prerequisites](#0-prerequisites)
1. [Generate an SSH key for each account](#1-generate-an-ssh-key-for-each-account)
2. [Start ssh-agent and load the keys](#2-start-ssh-agent-and-load-the-keys)
3. [Add the public keys to GitHub](#3-add-the-public-keys-to-github)
4. [Create SSH host aliases](#4-create-ssh-host-aliases)
5. [Test the connection](#5-test-the-connection)
6. [Clone or update repos to use the aliases](#6-clone-or-update-repos-to-use-the-aliases)
7. [Automatic identity by folder](#7-automatic-identity-by-folder)
8. [Adding more accounts](#8-adding-more-accounts)
9. [Troubleshooting](#troubleshooting)
10. [Quick reference](#quick-reference)

---

## 0. Prerequisites

Open **PowerShell** and check that both tools are installed:

```powershell
git --version
ssh -V
```

- **Git:** install [Git for Windows](https://git-scm.com/download/win) if the command is not found.
- **OpenSSH client:** included in Windows 10 and 11. If `ssh -V` fails, install it from **Settings → Apps → Optional features → OpenSSH Client**.

`~` and `$HOME` both point to your user folder, for example `C:\Users\YourName`. SSH files live in `C:\Users\YourName\.ssh\`.

## 1. Generate an SSH key for each account

Make sure the `.ssh` folder exists:

```powershell
New-Item -ItemType Directory -Force "$HOME\.ssh"
```

Then generate one key per account:

```powershell
ssh-keygen -t ed25519 -C "personal@email.com" -f "$HOME\.ssh\id_ed25519_personal"
ssh-keygen -t ed25519 -C "work@email.com" -f "$HOME\.ssh\id_ed25519_work"
```

You will be asked for a **passphrase**:

- **Set one (recommended):** it encrypts the private key on disk. Nothing appears on screen while you type, which is normal. A forgotten passphrase cannot be recovered.
- **Press Enter for none:** more convenient, but anyone who gets the key file can use it.

> The email after `-C` is only a comment label. If you typed it wrong, fix it without regenerating:
>
> ```powershell
> ssh-keygen -c -C "correct@email.com" -f "$HOME\.ssh\id_ed25519_work"
> ```

## 2. Start ssh-agent and load the keys

On Windows, `ssh-agent` is a service that is **disabled by default**. Without it, you will be asked for your passphrase on every connection.

Open **PowerShell as Administrator** (right-click → Run as administrator) and run:

```powershell
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent
```

Then, in a normal PowerShell window, load your keys:

```powershell
ssh-add "$HOME\.ssh\id_ed25519_personal"
ssh-add "$HOME\.ssh\id_ed25519_work"
```

Check what is loaded:

```powershell
ssh-add -l
```

> **Git for Windows and the agent:** Git may use its own bundled SSH instead of the Windows one, which cannot see the Windows agent. If Git keeps asking for your passphrase even though the keys are loaded, tell Git to use the Windows OpenSSH:
>
> ```powershell
> git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"
> ```

## 3. Add the public keys to GitHub

Copy a public key (the file ending in `.pub`) straight to your clipboard:

```powershell
Get-Content "$HOME\.ssh\id_ed25519_personal.pub" | Set-Clipboard
```

Then add it to the matching GitHub account:

**GitHub → Settings → SSH and GPG keys → New SSH key**

Repeat with `id_ed25519_work.pub` for the work account, signed in to that account.

To just view the key instead:

```powershell
Get-Content "$HOME\.ssh\id_ed25519_personal.pub"
```

Common mistakes:

- Pasting the **fingerprint** (the `SHA256:...` line) instead of the public key. GitHub will say *"Key is invalid. You must supply a key in OpenSSH public key format."*
- Pasting the **private** key (the file without `.pub`). Never share that one.

If the work account belongs to an organization that uses SSO, also authorize the key: **Settings → SSH and GPG keys → Configure SSO**.

## 4. Create SSH host aliases

Create the config file. Using `New-Item` avoids Notepad accidentally saving it as `config.txt`:

```powershell
New-Item -ItemType File -Force "$HOME\.ssh\config"
notepad "$HOME\.ssh\config"
```

Paste this in and save:

```
# Personal account
Host github-personal
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_personal
    IdentitiesOnly yes

# Work account
Host github-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_work
    IdentitiesOnly yes
```

Use forward slashes and `~` in `IdentityFile`. Windows OpenSSH understands them.

Verify the file has no hidden extension:

```powershell
Get-ChildItem "$HOME\.ssh"
```

The file must be named exactly `config`, not `config.txt`. If it is wrong:

```powershell
Rename-Item "$HOME\.ssh\config.txt" "config"
```

**If SSH complains about permissions** (`Bad permissions` or `Bad owner or permissions`), restrict the file to your user:

```powershell
icacls "$HOME\.ssh\config" /inheritance:r
icacls "$HOME\.ssh\config" /grant:r "${env:USERNAME}:(R,W)"
```

## 5. Test the connection

```powershell
ssh -T git@github-personal
ssh -T git@github-work
```

On the first connection, type `yes` to trust GitHub's host key. Each command should reply:

```
Hi <username>! You've successfully authenticated, but GitHub does not provide shell access.
```

Make sure each one greets the **correct** username. For details, use `ssh -vT git@github-personal`.

## 6. Clone or update repos to use the aliases

Use the alias instead of `github.com`. The pattern is:

```
git@<alias>:<owner>/<repo>.git
```

### New clones

```powershell
git clone git@github-personal:your-username/repo.git
git clone git@github-work:your-company/repo.git
```

### Existing repos

Look at the current remote first (this is your "old" value, so note it down):

```powershell
git remote -v
```

Then switch it to the alias:

```powershell
git remote set-url origin git@github-work:your-company/repo.git
git remote -v
git fetch
```

If the old URL was HTTPS (`https://github.com/owner/repo.git`), convert it to the SSH form above.

### A brand-new local repo with no remote

If `git push` says *"No configured push destination"*, add the remote first:

```powershell
git remote add origin git@github-personal:your-username/repo.git
git push -u origin main
```

## 7. Automatic identity by folder

SSH controls **who can push**. The commit author name and email come from Git config. Instead of setting them per repo, let Git choose by folder.

### 7.1 Create the folders

```powershell
New-Item -ItemType Directory -Force "$HOME\work", "$HOME\personal"
```

### 7.2 Create one identity file per account

```powershell
New-Item -ItemType File -Force "$HOME\.gitconfig-work"
notepad "$HOME\.gitconfig-work"
```

```ini
[user]
    name = Your Name
    email = work@email.com
```

```powershell
New-Item -ItemType File -Force "$HOME\.gitconfig-personal"
notepad "$HOME\.gitconfig-personal"
```

```ini
[user]
    name = Your Name
    email = personal@email.com
```

### 7.3 Add the rules to your main Git config

```powershell
notepad "$HOME\.gitconfig"
```

Add these at the **bottom**, after any existing `[user]` section, so they override it:

```ini
[includeIf "gitdir/i:C:/Users/YourName/work/"]
    path = ~/.gitconfig-work

[includeIf "gitdir/i:C:/Users/YourName/personal/"]
    path = ~/.gitconfig-personal
```

Rules to remember:

- Replace `YourName` with your actual Windows username.
- Use **forward slashes**, even though Windows paths normally use backslashes.
- The folder path **must end with a trailing `/`**.
- `gitdir/i:` is the case-insensitive version of `gitdir:`. It is a good choice on Windows, where `Personal` and `personal` are the same folder.
- The rule only applies to repos **inside** that folder. A repo in `C:\Users\YourName\Downloads\Personal\` will not match a rule for `C:/Users/YourName/personal/`.

### 7.4 Test

```powershell
cd "$HOME\work\some-repo"
git config user.email      # should print the work email

cd "$HOME\personal\some-repo"
git config user.email      # should print the personal email
```

To see which file a value comes from:

```powershell
git config --show-origin --get user.email
```

If a repo has its own local `user.email`, it overrides the include. Remove it with `git config --unset user.email`.

### 7.5 Move existing repos into the right folder

```powershell
Move-Item "$HOME\Downloads\some-repo" "$HOME\work\"
```

## 8. Adding more accounts

Nothing here is limited to two accounts. For each extra account (for example `client`), repeat the same pattern:

```powershell
ssh-keygen -t ed25519 -C "client@email.com" -f "$HOME\.ssh\id_ed25519_client"
ssh-add "$HOME\.ssh\id_ed25519_client"
Get-Content "$HOME\.ssh\id_ed25519_client.pub" | Set-Clipboard
```

Add to `~\.ssh\config`:

```
Host github-client
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_client
    IdentitiesOnly yes
```

Create `~\.gitconfig-client` with the client name and email, add a folder rule:

```ini
[includeIf "gitdir/i:C:/Users/YourName/client/"]
    path = ~/.gitconfig-client
```

Then create the folder, test with `ssh -T git@github-client`, and clone with `git clone git@github-client:owner/repo.git`.

| Piece | Naming pattern | Example |
|---|---|---|
| SSH key | `~/.ssh/id_ed25519_<name>` | `~/.ssh/id_ed25519_client` |
| SSH alias | `github-<name>` | `github-client` |
| Git identity file | `~/.gitconfig-<name>` | `~/.gitconfig-client` |
| Folder | `~/<name>/` | `~/client/` |
| Remote URL | `git@github-<name>:owner/repo.git` | `git@github-client:acme/app.git` |

---

## Troubleshooting

### `Could not resolve hostname github-personal`

SSH does not know the alias. Check that:

- The file is `C:\Users\YourName\.ssh\config` and is named exactly `config`, not `config.txt` (run `Get-ChildItem "$HOME\.ssh"`).
- The `Host` name matches what you typed, character for character.

### `Bad owner or permissions on .ssh/config`

Fix the permissions with the `icacls` commands in [step 4](#4-create-ssh-host-aliases).

### `Error connecting to agent: No such file or directory`

The `ssh-agent` service is not running. Start it from an admin PowerShell as shown in [step 2](#2-start-ssh-agent-and-load-the-keys).

### Git keeps asking for the passphrase

- The key is not loaded: run `ssh-add -l`, then `ssh-add` the key.
- Git is using its bundled SSH instead of Windows OpenSSH. Set `core.sshCommand` as shown in step 2.

### `Permission denied (publickey)`

- The public key was added to the wrong GitHub account, or not at all.
- The account does not have access to the repo or organization.
- The organization uses SSO and the key is not authorized for it.
- The key is not loaded in the agent (`ssh-add -l`).

### Commits show the wrong email

- The repo is outside any folder covered by an `includeIf` rule. Check the path and the trailing `/`.
- A repo-level `user.email` overrides it. Use `git config --show-origin --get user.email` to find the source.
- The global `.gitconfig` has an unexpected default `[user]`.

### Pushes go to the wrong account

The remote still uses `github.com` instead of the alias. Check with `git remote -v` and fix with `git remote set-url`.

### Using WSL?

WSL is a separate Linux environment with its **own** home folder and its own `~/.ssh`. Keys and Git config on Windows are not shared with it automatically. Inside WSL, follow the [main guide](README.md) instead.

---

## Quick reference

| Task | PowerShell command |
|---|---|
| Generate a key | `ssh-keygen -t ed25519 -C "email" -f "$HOME\.ssh\id_ed25519_name"` |
| Copy public key to clipboard | `Get-Content "$HOME\.ssh\id_ed25519_name.pub" \| Set-Clipboard` |
| Start agent (admin) | `Start-Service ssh-agent` |
| Load a key | `ssh-add "$HOME\.ssh\id_ed25519_name"` |
| List loaded keys | `ssh-add -l` |
| Test SSH alias | `ssh -T git@github-work` |
| Show remotes | `git remote -v` |
| Change remote | `git remote set-url origin git@github-work:owner/repo.git` |
| Show current email | `git config user.email` |
| Show where it comes from | `git config --show-origin --get user.email` |

Back to the [main guide](README.md).
