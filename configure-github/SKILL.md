---
name: configure-github
description: >-
  Configures Git and GitHub HTTPS authentication for a repository: local
  user.name/user.email, credential helper, remote verification, and optional
  gh CLI. Use when the user asks to set up GitHub, configure git remote auth,
  add a personal access token, or wire push/pull for a project.
---

# Configure GitHub for a Project

## Constraints

- **Never** run `git config --global` unless the user explicitly asks for global settings.
- **Never** put tokens in `.git/config`, remote URLs, commits, or skill files. Use placeholders and `~/.git-credentials`.
- **Never** echo or log the full token in terminal output or chat after setup.
- If the user pasted a token in chat, **always** tell them to revoke it on GitHub and create a new one.

## Inputs to collect

| Input | Example | Required |
|-------|---------|----------|
| GitHub username | `chenyt31` | Yes |
| Git email | `978396637@qq.com` | Yes |
| Personal access token | `ghp_...` (from user, not stored in repo) | Yes for HTTPS auth |
| Remote URL | `https://github.com/<user>/<repo>.git` | Infer from existing `origin` or ask |

## Workflow

### 1. Inspect current state

Run in the project root:

```bash
git status
git remote -v
git config --local --list 2>/dev/null
git config --global user.name 2>/dev/null
git config --global user.email 2>/dev/null
```

Note whether `origin` already points at the correct GitHub repo.

### 2. Verify token (before writing credentials)

```bash
curl -s -o /dev/null -w "%{http_code}" \
  -H "Authorization: token <TOKEN>" \
  https://api.github.com/user
```

Expect `200`. Optionally confirm login:

```bash
curl -s -H "Authorization: token <TOKEN>" https://api.github.com/user \
  | python3 -c "import sys,json; u=json.load(sys.stdin); print(u.get('login'))"
```

### 3. Set **local** git identity (this repo only)

```bash
cd <PROJECT_ROOT>
git config --local user.name "<GITHUB_USERNAME>"
git config --local user.email "<GIT_EMAIL>"
```

Local config overrides global identity for commits in this repo.

### 4. Configure HTTPS credentials

Prefer **credential store** (do not embed token in remote URL):

```bash
git config --local credential.helper store
git config --local credential.https://github.com.username "<GITHUB_USERNAME>"

touch ~/.git-credentials
chmod 600 ~/.git-credentials
# Remove old github.com lines for this user if re-configuring
grep -q '@github.com' ~/.git-credentials 2>/dev/null && \
  sed -i '/@github\.com/d' ~/.git-credentials || true
echo 'https://<GITHUB_USERNAME>:<TOKEN>@github.com' >> ~/.git-credentials
chmod 600 ~/.git-credentials
```

### 5. Set or confirm remote

If missing or wrong:

```bash
git remote add origin https://github.com/<GITHUB_USERNAME>/<REPO>.git
# or
git remote set-url origin https://github.com/<GITHUB_USERNAME>/<REPO>.git
```

Keep URL **without** embedded credentials.

### 6. Test connectivity

```bash
git fetch origin
git ls-remote origin HEAD
```

Both should succeed without prompting for a password.

### 7. Optional: GitHub CLI (`gh`)

If the user needs `gh pr create` and `gh` is missing:

```bash
sudo apt install gh   # when sudo is available
echo "<TOKEN>" | gh auth login --with-token
gh auth status
```

If `sudo` is unavailable, document that `git push`/`git pull` still work via step 4.

## Expected `.git/config` (local section)

After setup, the repo should include (values filled per user):

```ini
[user]
    name = <GITHUB_USERNAME>
    email = <GIT_EMAIL>
[credential]
    helper = store
[credential "https://github.com"]
    username = <GITHUB_USERNAME>
[remote "origin"]
    url = https://github.com/<GITHUB_USERNAME>/<REPO>.git
```

## User-facing summary template

Report:

1. Remote URL
2. Local commit identity (name/email)
3. Auth method (`~/.git-credentials` + `credential.helper=store`)
4. Result of `git fetch` / `git ls-remote`
5. Security reminder if token was shared in chat
6. Optional note if `gh` could not be installed

## Security checklist

- [ ] Token not written to `.git/config` or tracked files
- [ ] `~/.git-credentials` mode `600`
- [ ] User warned to revoke token if exposed in chat
- [ ] Do not commit `.env` or credential files

## Common issues

| Symptom | Fix |
|---------|-----|
| `git fetch` asks for password | Re-check `~/.git-credentials` line format: `https://user:token@github.com` |
| Wrong commit author | Confirm `--local` user.name/email; global config may differ |
| `gh: command not found` | Use git-only flow; install `gh` when sudo works |
| Token returns 401 | Token expired/revoked; user must create a new PAT |

## Reference

Team default account used in the original setup: username `chenyt31`, email `978396637@qq.com`, remote pattern `https://github.com/chenyt31/<repo>.git`. Replace per project when the user supplies different values.
