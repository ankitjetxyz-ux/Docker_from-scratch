# Git & GitHub — Complete Command Reference

A practical guide to Git and GitHub, from initial setup to everyday collaboration and recovery. Commands are suitable for Windows PowerShell unless otherwise noted.

## 1. Installation and configuration

Install Git from https://git-scm.com/downloads. Create a GitHub account at https://github.com.

```powershell
git --version
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
git config --global init.defaultBranch main
git config --list
git config --global --list
```

Use your GitHub email or GitHub-provided no-reply email. Git identity is not authentication. HTTPS pushes normally authenticate through Git Credential Manager or a personal access token, not your account password.

## 2. Create a repository and connect it to GitHub

On GitHub, select **New repository**, enter a name, choose public/private, and create it. If uploading an existing local project, leave the remote empty (do not initialize with a README).

```powershell
mkdir github-docker
cd github-docker
git init
# Create README.md only if it does not already exist
if (-not (Test-Path README.md)) { '# GitHub Docker' | Set-Content README.md }
git status
git add README.md
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/ankitjetxyz-ux/github-docker.git
git push -u origin main
```
<img width="1917" height="1007" alt="image" src="https://github.com/user-attachments/assets/b3014dca-1303-4d3a-92bf-2b5bebd543b4" />
<img width="1917" height="1007" alt="image" src="https://github.com/user-attachments/assets/5871a67a-95ec-448c-b6be-d88313d46e52" />


If the GitHub repository already has commits, cloning it first and copying your project files into the clone is usually simplest.

## 3. Check repository and connection

| Command | Purpose |
|---|---|
| `git status` | Working tree and staging status |
| `git rev-parse --is-inside-work-tree` | Check whether inside a Git repository |
| `git rev-parse --show-toplevel` | Find repository root |
| `git branch --show-current` | Current branch |
| `git branch -avv` | Local and remote-tracking branches |
| `git remote -v` | Configured remote URLs |
| `git remote get-url origin` | URL of origin |
| `git remote show origin` | Remote information |
| `git ls-remote origin` | Contact remote and list refs |
| `git log --oneline -10` | Recent commits |
| `git status -sb` | Short status and tracking information |

A configured URL alone does not prove that authentication or write access works.

## 4. Clone an existing repository

```powershell
git clone https://github.com/ankitjetxyz-ux/github-docker.git
cd github-docker
git clone -b main <repository-url> <folder-name>
```

The last command is an alternative clone command. Replace angle-bracket placeholders before running commands.

## 5. Everyday workflow

```powershell
git pull --ff-only
git status
git diff
git add README.md
git add .
git diff --staged
git commit -m "Update documentation"
git push
```

Review changes before staging everything. Never commit secrets, tokens, passwords, or private keys.

| Command | Purpose |
|---|---|
| `git add <file>` | Stage a specific file |
| `git add -A` | Stage all changes, including deletions |
| `git add -p` | Stage selected hunks |
| `git commit -m "message"` | Commit staged changes |
| `git diff` | Unstaged changes |
| `git diff --staged` | Staged changes |
| `git show HEAD` | Latest commit details |
| `git log --oneline --graph --all --decorate` | Commit graph |
| `git blame <file>` | Last change to each line |

## 6. Remotes, fetch, pull and push

```powershell
git remote -v
git remote add upstream <upstream-url>
git remote set-url origin <new-url>
git remote rename upstream source
git remote remove source
git fetch origin --prune
git pull --ff-only origin main
git push -u origin main
git push
```

These remote-management commands are independent examples, not a script to run all at once. Fetch downloads remote history without integrating it; pull fetches and integrates; push uploads commits. `-u` establishes upstream tracking.

## 7. Branches

```powershell
git branch
git branch -a
git switch -c feature/docker
git add .
git commit -m "Add Docker configuration"
git push -u origin feature/docker
git switch main
git pull --ff-only
git merge feature/docker
git push
git branch -d feature/docker
git push origin --delete feature/docker
```

Other commands: `git switch <branch>`, `git branch <name>`, `git branch -m <new-name>`, `git switch -c <branch> --track origin/<branch>`. Use `git branch -D <branch>` only when intentionally discarding an unmerged branch.

## 8. Pull requests and forks

Fork a repository on GitHub, clone your fork, create a feature branch, commit, and push. Open a pull request from the feature branch to the target repository. Review checks, resolve comments, and merge when authorized.

```powershell
git remote add upstream <original-repository-url>
git fetch upstream
git switch main
git merge --ff-only upstream/main
git push origin main
```

Optional GitHub CLI (install from https://cli.github.com first):

```powershell
gh auth login
gh auth status
gh repo create github-docker --public --source=. --remote=origin --push
gh repo view --web
gh pr create --base main --head feature/docker
gh pr list
gh pr status
gh pr checks
gh pr merge --squash
```

`gh repo create` is an alternative to creating and connecting the remote manually; use it only when that repository and remote do not already exist.

## 9. Merge, rebase and conflicts

```powershell
git switch main
git merge feature/docker
```

To update a private feature branch with main:

```powershell
git switch feature/docker
git fetch origin
git rebase origin/main
```

If a conflict occurs, run `git status`, open conflicted files, resolve the conflict markers, and stage resolved files. For a merge, run `git commit`; for rebase, run `git rebase --continue`. Cancel with `git merge --abort` or `git rebase --abort` respectively. Avoid rebasing shared history without coordination.

## 10. Undo and recover changes

Choose the command that matches your situation. Do not execute this table as a sequence.

| Situation | Command | Effect |
|---|---|---|
| Unstage file | `git restore --staged <file>` | Keeps working changes |
| Discard unstaged file changes | `git restore <file>` | Deletes unstaged edits |
| Fix latest local commit | `git commit --amend` | Rewrites latest commit |
| Undo last commit, keep staged changes | `git reset --soft HEAD~1` | Moves branch back |
| Undo last commit, keep unstaged changes | `git reset --mixed HEAD~1` | Moves branch back and unstages |
| Undo last commit and discard tracked changes | `git reset --hard HEAD~1` | Destructive |
| Undo a published commit | `git revert <commit-hash>` | Creates a new reversing commit |
| Recover earlier file | `git restore --source=<commit-hash> -- <file>` | Restores file to working tree |
| Find lost commits | `git reflog` | Shows recent local ref movements |
| Recover lost commit | `git branch recovery <commit-hash>` | Creates a recovery branch |
| Preview untracked cleanup | `git clean -nd` | Dry run |
| Remove untracked files/directories | `git clean -fd` | Destructive |

Prefer revert for shared commits. Before rewriting history, consider `git branch backup-before-reset` and save uncommitted changes separately. Reflog cannot reliably recover uncommitted files deleted by restore or clean. Never use force push casually; if a coordinated history rewrite is necessary, prefer `git push --force-with-lease`.

## 11. Stash temporary changes

```powershell
git stash push -u -m "Work in progress"
git stash list
git stash show -p 'stash@{0}'
git stash apply 'stash@{0}'
```

Alternatively, `git stash pop` applies and removes the latest stash if successful. `git stash drop 'stash@{0}'` removes a specific stash; `git stash clear` deletes all stashes. Quotes around stash references are useful in PowerShell.

## 12. Ignore files and remove tracked files

Create `.gitignore` with patterns appropriate to your project:

```gitignore
.env
.env.*
!.env.example
node_modules/
__pycache__/
.venv/
dist/
build/
*.log
```

```powershell
git check-ignore -v <file>
git ls-files
git rm <file>
git rm --cached <file>
git mv <old-name> <new-name>
```

`git rm --cached` stops tracking a file without deleting the local copy. Commit the change. Ignoring a secret does not erase it from history; rotate exposed credentials immediately.

## 13. Tags and releases

```powershell
git tag
git tag -a v1.0.0 -m "First release"
git push origin v1.0.0
git show v1.0.0
```

On GitHub, open Releases, choose Draft a new release, select the tag, add release notes and optional build assets, then publish. With GitHub CLI: `gh release create v1.0.0 --generate-notes`.

Delete a tag only intentionally: `git tag -d v1.0.0` and `git push origin --delete v1.0.0`.

## 14. Advanced inspection and maintenance

| Command | Purpose |
|---|---|
| `git log -- <file>` | File history |
| `git log -p` | History with patches |
| `git diff main..feature/docker` | Compare branch snapshots |
| `git log main..feature/docker` | Commits unique to feature branch |
| `git cherry-pick <commit-hash>` | Apply a selected commit |
| `git bisect start` | Begin regression search |
| `git bisect bad` | Mark current commit bad |
| `git bisect good <known-good-hash>` | Mark known good commit |
| `git bisect reset` | End bisect |
| `git fetch --all --prune` | Refresh remote-tracking refs |
| `git fsck` | Check object integrity |
| `git gc` | Repository maintenance |
| `git help <command>` | Detailed command documentation |

## 15. SSH authentication (optional)

```powershell
ssh-keygen -t ed25519 -C "your-email@example.com"
Get-Content "$HOME/.ssh/id_ed25519.pub"
```

Add the public key (never the private key) in GitHub Settings → SSH and GPG keys. Then test and change the remote:

```powershell
ssh -T git@github.com
git remote set-url origin git@github.com:ankitjetxyz-ux/github-docker.git
```

Verify the host fingerprint against GitHub documentation before accepting a new host key.

## 16. Common errors and solutions

| Error | Solution |
|---|---|
| `src refspec main does not match any` | Check branch and create first commit before pushing |
| `No commits yet` | Create or copy a file, stage it, then commit |
| `remote origin already exists` | Check `git remote -v`; use `git remote set-url origin <url>` if necessary |
| `not a git repository` | Change into the correct repository or initialize a new one |
| `non-fast-forward` | Fetch and inspect remote changes; merge or rebase appropriately before pushing |
| `Permission denied (publickey)` | Verify SSH key setup and account access |
| `Repository not found` | Check URL, account authentication and permissions |
| `Author identity unknown` | Configure `user.name` and `user.email` |
| `nothing to commit` | Check whether files are present, ignored, already committed or unstaged |
| `unrelated histories` | Prefer cloning the remote and copying local files; only merge unrelated histories deliberately |
| `CONFLICT` | Resolve files, stage, then finish merge or rebase |

## 17. Updating this README

Save this file as `README.md` in the repository root, then run:

```powershell
git status
git add README.md
git commit -m "Add comprehensive Git and GitHub command guide"
git push -u origin main
```

## Official references

- [Git documentation](https://git-scm.com/docs)
- [Pro Git book](https://git-scm.com/book/en/v2)
- [GitHub documentation](https://docs.github.com/)
- [GitHub CLI manual](https://cli.github.com/manual/)

This guide covers common practical commands rather than every Git subcommand and option. Use `git help <command>` for exhaustive reference.



Map lab -2 

(Part 1-7)

docker --version
docker info

docker pull python:3-alpine
docker images

mkdir -p hello-docker
cd hello-docker

cat > app.py <<'EOF'
from http.server import BaseHTTPRequestHandler, HTTPServer

class Hello(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b"Hello World\n")

print("Running on port 8000", flush=True)

HTTPServer(("0.0.0.0", 8000), Hello).serve_forever()
EOF

cat > Dockerfile <<'EOF'
FROM python:3-alpine

WORKDIR /app

COPY app.py .

EXPOSE 8000

CMD ["python", "app.py"]
EOF

docker build -t hello-app .
docker images

docker rm -f hello 2>/dev/null || true

docker run -d -p 8000:8000 --name hello hello-app

docker ps
docker logs hello

sleep 2

curl http://localhost:8000

<img width="1470" height="956" alt="image" src="https://github.com/user-attachments/assets/d6587d53-d987-49a7-978b-6fc92a03d627" />

<img width="1003" height="676" alt="image" src="https://github.com/user-attachments/assets/eb53eded-d58e-4e8a-bd10-ecac685ced12" />

<img width="1470" height="956" alt="image" src="https://github.com/user-attachments/assets/ab925d96-9538-4829-a4a3-28c5127910ac" />

<img width="1470" height="956" alt="image" src="https://github.com/user-attachments/assets/a076c60b-0227-49fe-a409-874c8bf5b1ea" />

----------------------------------------------------------------------------

Part (8-10)
curl http://localhost:8000

docker ps
docker ps -a
docker images
docker logs hello

docker stop hello
docker start hello
docker restart hello

docker network create mynetwork
docker network ls
docker network connect mynetwork hello
docker network inspect mynetwork

docker run --rm --network mynetwork curlimages/curl http://hello:8000

docker stop hello

cat > compose.yaml <<'EOF'
services:
  web:
    build: .
    ports:
      - "8000:8000"
EOF

docker compose up -d --build
docker compose ps

sleep 2

curl http://localhost:8000

docker compose logs
docker compose down

docker volume create mydata
docker volume ls

docker run --rm -v mydata:/data alpine sh -c "echo Hello > /data/test.txt"

docker run --rm -v mydata:/data alpine cat /data/test.txt

docker volume inspect mydata

docker login

read "DOCKER_USER?Enter Docker Hub username: "

docker tag hello-app "$DOCKER_USER/hello-app:latest"
docker push "$DOCKER_USER/hello-app:latest"

docker login ghcr.io -u ankitjetxyz-ux

docker tag hello-app ghcr.io/ankitjetxyz-ux/hello-app:latest
docker push ghcr.io/ankitjetxyz-ux/hello-app:latest

docker images
docker ps -a
docker network ls
docker volume ls

: 'Optional cleanup commands
docker rm -f hello
docker network rm mynetwork
docker volume rm mydata
docker rmi hello-app
'
--------------------------------------------------------------------------------
<img width="1470" height="956" alt="image" src="https://github.com/user-attachments/assets/302fb9f6-2aa7-439c-b2b6-a3d765a34ef6" />

<img width="1470" height="956" alt="image" src="https://github.com/user-attachments/assets/5f4cc31b-5347-43ff-bacc-d5d0854be126" />







