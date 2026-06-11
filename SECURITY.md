# Security Notes

This repo is a public extraction of a local Codex skill. It is intended to be installable and inspectable without access to Adam's private machine state.

What is not included:

- API keys, tokens, cookies, browser profiles, or OAuth credentials
- private project files or synced notes
- local machine paths outside the public `${CODEX_HOME:-$HOME/.codex}/skills/imagegen` install target
- generated images, user prompts, or personal workspace artifacts

Before publishing updates, review the repo for:

- secrets in scripts, docs, or env examples
- private home-directory paths such as `/Users/adam/...`
- misleading instructions that imply true transparency works through built-in `image_gen`
- temporary smoke-test artifacts or generated outputs
