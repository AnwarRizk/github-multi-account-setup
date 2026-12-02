# GitHub Multi-Account Setup

A practical guide to using **multiple GitHub accounts** on one machine (Linux/macOS) without mixing up authentication or commit identity.

The examples use a **personal** and a **work** account because that is the most common case, but the same method works for **any number of accounts**: two work accounts, a client account, an open-source or side-project account, a university account, and so on. See [Adding more accounts](#8-adding-more-accounts) to extend the setup.

> **Using Windows?** Go to the **[Windows guide (README-windows.md)](README-windows.md)** for PowerShell commands and Windows-specific fixes. If you use Git Bash, this guide works as written.

## How it works

Two separate things decide "who you are" on GitHub:

| Concern | Controlled by | What it does |
|---|---|---|
| **Authentication** (who can push) | SSH key + SSH host alias | Decides which GitHub account the push goes to |
| **Commit identity** (who is shown as author) | `user.name` / `user.email` in Git config | Decides which account the commits are linked to |

You need to set up **both**. This guide uses one SSH key per account, host aliases in `~/.ssh/config`, and per-folder Git identities.

---

## Table of contents

1. [Generate an SSH key for each account](#1-generate-an-ssh-key-for-each-account)
2. [Add the public keys to GitHub](#2-add-the-public-keys-to-github)
3. [Create SSH host aliases](#3-create-ssh-host-aliases)
4. [Test the connection](#4-test-the-connection)
5. [Clone or update repos to use the aliases](#5-clone-or-update-repos-to-use-the-aliases)
6. [Set the commit identity](#6-set-the-commit-identity)
7. [Automatic identity by folder (recommended)](#7-automatic-identity-by-folder-recommended)
8. [Adding more accounts](#8-adding-more-accounts)
9. [Troubleshooting](#troubleshooting)
10. [Quick reference](#quick-reference)

---

## 1. Generate an SSH key for each account

```bash
ssh-keygen -t ed25519 -C "personal@email.com" -f ~/.ssh/id_ed25519_personal
ssh-keygen -t ed25519 -C "work@email.com" -f ~/.ssh/id_ed25519_work
```

You will be asked for a **passphrase**:

- **Set one (recommended):** it encrypts the private key on disk, so a stolen copy of the file is useless without it. Nothing appears on screen while you type, which is normal. There is no way to recover a forgotten passphrase; you would need to generate a new key.
- **Press Enter for none:** more convenient, but anyone who gets the key file can use it immediately.

To avoid typing the passphrase repeatedly, load the key into `ssh-agent`:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519_personal
ssh-add ~/.ssh/id_ed25519_work
```

> **Note:** the email passed to `-C` is only a comment label. It does not affect authentication or commits. If you typed it wrong, you can fix it without regenerating the key:
>
> ```bash
> ssh-keygen -c -C "correct@email.com" -f ~/.ssh/id_ed25519_work
> ```

## 2. Add the public keys to GitHub

Print each **public** key (the file ending in `.pub`):

```bash
cat ~/.ssh/id_ed25519_personal.pub
cat ~/.ssh/id_ed25519_work.pub
```

Each output is a single line that looks like:

```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA... personal@email.com
```

Copy the **entire line** and add it to the matching GitHub account:

**GitHub → Settings → SSH and GPG keys → New SSH key**

Common mistakes:

- Pasting the **fingerprint** (the `SHA256:...` line printed by `ssh-keygen`) instead of the public key. GitHub will say: *"Key is invalid. You must supply a key in OpenSSH public key format."*
- Pasting the **private** key (the file without `.pub`). Never share or paste that anywhere.

If the work account belongs to an organization that uses SSO, also authorize the key for it: **Settings → SSH and GPG keys → Configure SSO** next to the key.

## 3. Create SSH host aliases

Create or edit `~/.ssh/config`:

```bash
nano ~/.ssh/config
```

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

Then fix the permissions (SSH may ignore the file if they are too open):

```bash
chmod 600 ~/.ssh/config
```

`github-personal` and `github-work` are just names you choose. They tell SSH which key to use when connecting to `github.com`.

## 4. Test the connection

```bash
ssh -T git@github-personal
ssh -T git@github-work
```

On the first connection, SSH asks whether to trust GitHub's host key. Type `yes`. Each command should reply with:

```
Hi <username>! You've successfully authenticated, but GitHub does not provide shell access.
```

Make sure each one greets the **correct** username.

## 5. Clone or update repos to use the aliases

Use the alias in place of `github.com`. The pattern is:

```
git@<alias>:<owner>/<repo>.git
```

### New clones

```bash
git clone git@github-personal:your-username/repo.git
git clone git@github-work:your-company/repo.git
```

### Existing repos

A **remote** is a named bookmark pointing to the hosted copy of your repo. `origin` is the default name for the one you cloned from.

First, look at the current remote (this is your "old" value, so note it down):

```bash
git remote -v
```

```
origin  git@github.com:your-company/repo.git (fetch)
origin  git@github.com:your-company/repo.git (push)
```

Then switch it to the alias:

```bash
git remote set-url origin git@github-work:your-company/repo.git
```

Verify, then test:

```bash
git remote -v
git fetch
```

If the old URL was HTTPS (`https://github.com/owner/repo.git`), convert it to the SSH form shown above.

## 6. Set the commit identity

SSH only handles authentication. Commit authorship comes from Git config. Inside a repo, set it **without** `--global`:

```bash
git config user.name "Your Name"
git config user.email "work@email.com"
```

To check what is currently in use and where it comes from:

```bash
git config user.email
git config --show-origin --get user.email
git config --list --show-origin
```

> Use the email that is verified on the matching GitHub account, otherwise your commits will not be linked to your profile.

## 7. Automatic identity by folder (recommended)

Setting the identity per repo is easy to forget. Instead, let Git pick it based on where the repo lives.

### 7.1 Create the folders

```bash
mkdir -p ~/work ~/personal
```

### 7.2 Create one identity file per account

These files do not exist by default; you create them.

`~/.gitconfig-work`

```ini
[user]
    name = Your Name
    email = work@email.com
```

`~/.gitconfig-personal`

```ini
[user]
    name = Your Name
    email = personal@email.com
```

### 7.3 Add the rules to `~/.gitconfig`

Add these at the **bottom** of the file, after any existing `[user]` section, so they override it:

```ini
[includeIf "gitdir:~/work/"]
    path = ~/.gitconfig-work

[includeIf "gitdir:~/personal/"]
    path = ~/.gitconfig-personal
```

Rules to remember:

- The folder path **must end with a trailing `/`**.
- Matching is **case-sensitive**: `~/Personal/` is not the same as `~/personal/`.
- The path must match where the repo actually lives. A repo in `~/Downloads/Personal/` will not match a rule for `~/personal/`.

### 7.4 Test

```bash
cd ~/work/some-repo
git config user.email      # should print the work email

cd ~/personal/some-repo
git config user.email      # should print the personal email
```

### 7.5 Move existing repos into the right folder

```bash
mv ~/path/to/repo ~/work/
```

If a repo has its own local `user.email`, it overrides the include. Remove it with:

```bash
git config --unset user.email
```

> Tip: avoid keeping repos in `~/Downloads`, since it is easy to clean out by accident.

## 8. Adding more accounts

Nothing in this setup is limited to two accounts. For each additional account, repeat the same five steps with a new name. For example, to add a client account called `client`:

**1. Generate a key**

```bash
ssh-keygen -t ed25519 -C "client@email.com" -f ~/.ssh/id_ed25519_client
```

**2. Add the public key to that GitHub account**

```bash
cat ~/.ssh/id_ed25519_client.pub
```

**3. Add a host alias to `~/.ssh/config`**

```
Host github-client
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_client
    IdentitiesOnly yes
```

**4. Create an identity file** `~/.gitconfig-client`

```ini
[user]
    name = Your Name
    email = client@email.com
```

**5. Add a folder rule to `~/.gitconfig`**

```ini
[includeIf "gitdir:~/client/"]
    path = ~/.gitconfig-client
```

Then create the folder (`mkdir -p ~/client`), test with `ssh -T git@github-client`, and clone with:

```bash
git clone git@github-client:owner/repo.git
```

The pattern for every account is:

| Piece | Naming pattern | Example |
|---|---|---|
| SSH key | `~/.ssh/id_ed25519_<name>` | `~/.ssh/id_ed25519_client` |
| SSH alias | `github-<name>` | `github-client` |
| Git identity file | `~/.gitconfig-<name>` | `~/.gitconfig-client` |
| Folder | `~/<name>/` | `~/client/` |
| Remote URL | `git@github-<name>:owner/repo.git` | `git@github-client:acme/app.git` |

Choose any names that make sense to you, as long as you use them consistently in all five places.

> Two folder rules must never overlap. If you nest one account's folder inside another's (for example `~/work/client/`), the more specific rule should come **later** in `~/.gitconfig` so it wins, or simply keep the folders separate.

---

## Troubleshooting

### `Could not resolve hostname github-personal: Temporary failure in name resolution`

SSH does not know the alias, so it is treating it as a real hostname. Check that:

- `~/.ssh/config` exists and is named exactly `config` (no `.txt`).
- The `Host` name matches what you typed, character for character.
- The file is in `~/.ssh/`, not another folder.
- Permissions are correct: `chmod 600 ~/.ssh/config`.

Debug with `ssh -vT git@github-personal`. You should see a line like `Reading configuration data /home/<you>/.ssh/config`. Use `cat -A ~/.ssh/config` to spot stray characters from copy-pasting.

### `Permission denied (publickey)`

- The public key was added to the wrong GitHub account, or not added at all.
- The account does not have access to the repo or organization.
- The organization uses SSO and the key is not authorized for it.
- The key is not loaded: run `ssh-add -l`, and add it with `ssh-add ~/.ssh/id_ed25519_work`.

### Commits show the wrong email

- The repo is not inside a folder covered by an `includeIf` rule (check the path, case, and trailing `/`).
- A repo-level `user.email` is overriding it. Run `git config --show-origin --get user.email` to see which file it comes from.
- The global `~/.gitconfig` has a default `[user]` that you did not expect. Consider making your most-used identity the default, or removing the global `[user]` section so Git asks you to set one.

### Pushes go to the wrong account

The remote URL still uses `github.com` instead of the alias. Check with `git remote -v` and fix with `git remote set-url`.

---

## Quick reference

| Task | Command |
|---|---|
| Generate a key | `ssh-keygen -t ed25519 -C "email" -f ~/.ssh/id_ed25519_name` |
| Show public key | `cat ~/.ssh/id_ed25519_name.pub` |
| Test SSH alias | `ssh -T git@github-work` |
| Show remotes | `git remote -v` |
| Change remote | `git remote set-url origin git@github-work:owner/repo.git` |
| Show current email | `git config user.email` |
| Show where it comes from | `git config --show-origin --get user.email` |
| List all settings | `git config --list --show-origin` |
| Show SSH settings for an alias | `ssh -G github-work \| grep -i -E "hostname\|identityfile\|user"` |

## Alternatives

- **HTTPS:** works, but needs a separate personal access token per account, and credential managers often cache only one login per host.
- **GitHub CLI:** `gh auth login` supports multiple accounts, and `gh auth switch` changes the active one. Helpful, but SSH with aliases is usually the least hassle.

## License

Feel free to copy, adapt, and share this guide.
