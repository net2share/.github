# Staying Anonymous While Contributing

[فارسی](docs/fa/STAYING-ANONYMOUS.md)

If you need to remain anonymous while contributing to Net2Share projects, follow these steps to protect your identity.

## 1. Create a New GitHub Account

Create a dedicated GitHub account for contributing to these projects. Use a pseudonym and avoid linking it to your real identity.

## 2. Generate a Separate SSH Key

Generate a new SSH key for your anonymous identity:

```bash
ssh-keygen -t ed25519 -C yourpseudonym -f ~/.ssh/id_ed25519_anon
```

Without `-C`, the key has the name of your user and of your computer in it.

Add this key to your anonymous GitHub account at [github.com/settings/keys](https://github.com/settings/keys).

## 3. Configure SSH for Multiple Identities

Add the following to your `~/.ssh/config` file to use different keys for different identities:

```
Host github
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519
  IdentitiesOnly yes

Host anongit
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_anon
  IdentitiesOnly yes
```

**Two things can still log you in with your real account:**

- **`IdentitiesOnly yes` is missing.** SSH then also offers the other keys of your `ssh-agent`, and can offer them first. GitHub takes the first key that it knows.
- **A `Host *` block in the same file.** Its keys and its open connections (`ControlMaster`) are used for `anongit` as well. Change its first line to `Host * !anongit`.

Check both before you go on. The first command must show one line only, with your anonymous key:

```bash
ssh -G anongit | grep -iE '^(identityfile|controlpath)'
```

The answer of the second one must greet your pseudonym:

```bash
ssh -T git@anongit
```

## 4. Clone Using Your Anonymous Host Alias

When cloning repositories, use your anonymous alias:

```bash
git clone git@anongit:net2share/dnstm.git
```

Instead of the standard URL:
```bash
git clone git@github.com:net2share/dnstm.git
```

### Already Cloned a Repository?

Update the remote URL to use your anonymous alias:

```bash
git remote set-url origin git@anongit:net2share/dnstm.git
```

## 5. Configure Git Identity Per Repository

Do this in every clone, **before the first commit.** Until then, commits carry the name and email of your global git configuration.

```bash
git config user.name "yourpseudonym"
git config user.email "ID+yourpseudonym@users.noreply.github.com"
git config commit.gpgsign false
git config tag.gpgsign false
```

The last two turn signing off: a signature contains your real key.

A commit also shows your time zone. To hide it, commit with `TZ=UTC git commit`.

Before the first push, look at what you are about to publish. Your own commits must show only the pseudonym, `+0000` and `N`:

```bash
git log --format='%an <%ae> | %cn <%ce> | %ad | %G?' origin/HEAD..
```

## 6. Configure GitHub Privacy Settings

Go to [github.com/settings/emails](https://github.com/settings/emails) on your anonymous account and enable:

- **"Keep my email addresses private"** — Uses your noreply email in web-based operations
- **"Block command line pushes that expose my email"** — Blocks pushes with a private address of this account. It does not know the address of your real account

Your noreply email address is displayed on this page in the format: `ID+username@users.noreply.github.com`

## 7. Use a Separate Browser Profile

Fork repositories, open issues and pull requests, and comment in a browser profile that is logged in only to the anonymous account. The command `gh` has a login of its own, which has nothing to do with the SSH alias: check it with `gh auth status` first.

## What This Setup Does

- Push and pull through the alias use only the key of the alias
- Commits in a clone where you did step 5 carry your pseudonym. Other clones still use your global name

This keeps your contributions apart from your primary GitHub account. It does not hide your IP address from GitHub: for that, use a VPN or Tor.
