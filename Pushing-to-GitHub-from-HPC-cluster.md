## Option 1 — VS Code built-in Source Control extension (fragile on clusters)

Sign into GitHub via the account icon. VS Code holds a token and passes it to git automatically. Nothing to set up.

**How it works**: VS Code holds your token in its own encrypted storage. Git runs as a separate program and can't read it, so VS Code opens a temporary channel (a socket) at ``/run/user/<uid>/vscode-git-*.sock`` and passes the token through it when git asks for a password. 

**The catch:**  ``/run/user/<uid>/vscode-git-*.sock`` is created at login and deleted when your last session on the node ends. It's RAM-based and node-local, so it deletes every time you start a new interactive node. 

```
Error: connect ENOENT /run/user/13758/vscode-git-xxxx.sock
remote: No anonymous write access.
```

It is designed for laptops, not clusters. On a personal machine you sign in once and it keeps working. On HPC, sessions end and restart constantly, so this breaks repeatedly. So we recommend the methods below for clusters:

## Option 2 — SSH key (recommended on clusters)

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_github
```

You will be prompted to add a passphrase for security.

```bash
cat ~/.ssh/id_ed25519_github.pub
```

Add the public key at [github.com/settings/keys](https://github.com/settings/keys) as an Authentication Key. Then point your repo at SSH:

```bash
git remote set-url origin git@github.com:predictive-clinical-neuroscience/PCNtoolkit.git
ssh -T git@github.com      # expect: Hi <username>!
```

This ssh key is shared across nodes as `~/.ssh/` is on real disk in your home directory.


**Issue:** VS Code built-in Source Control extension is not working when you add a passphrase to the ssh key.

## Option 3 — Personal access token (PAT)

Create one at [github.com/settings/tokens](https://github.com/settings/tokens) with `repo` scope. Use it as the password when git prompts.

To save it:

```bash
git config --global credential.helper store
```

**Issue:** stored as plaintext in `~/.git-credentials`. On shared systems, anything running as you can read it. Tokens also expire. Use `credential.helper 'cache --timeout=86400'` to keep it in memory instead.
