# Agent instructions

See [README.md](README.md) for the layout, how deployments work and common tasks, and [ansible/README.md](ansible/README.md) for the
host bootstrap.

## Ansible collections

`ansible/requirements.yml` installs collections from GitHub, pinned by commit, so that CI doesn't depend on Ansible Galaxy. When you add or
upgrade one:

- Pin the commit of the release tag, with the version in a comment. For annotated tags, take the `^{}` line of
  `git ls-remote --tags <repo> '<version>*'`.
- Read `dependencies` in the collection's `galaxy.yml` at that commit and list every one in `requirements.yml` too, along with their own
  dependencies. `ansible-galaxy` silently fetches a missing one from Galaxy, so CI blocks Galaxy and fails.
- Check that nothing comes from Galaxy before you push. From `ansible/`, this must succeed (the empty path keeps collections you already
  have from hiding a missing one):
  `ANSIBLE_COLLECTIONS_PATH="$(mktemp -d)" ANSIBLE_GALAXY_SERVER=http://127.0.0.1:9 ansible-galaxy collection install -r requirements.yml`

## Pull requests

- Never make a PR unless the developer explicitly asks you to do so.
- Conventional commit titles, plain language: `fix(web): new threads no longer spike CPU`.
- Body: the problem in a sentence or two, then how you fixed it. In Verification, list your proof (including ephemeral repro output or captures); End with the model and harness that did the work.
- UI changes need before/after images; motion or timing needs a short video. Upload PR evidence to GitHub—never commit PR-only screenshots or assets.
- One request is one PR. Split only when asked.
- When babysitting: in T3code, call `watch_pull_request` and end your turn. Do not poll or sleep. Verify each bot finding against the source, fix real ones, dismiss false positives with a written reason. Stay quiet when nothing is new; stop when bots are green on the latest commit.
