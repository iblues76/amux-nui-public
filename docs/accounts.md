# Using more than one Claude subscription

If you have one Claude subscription and sign in with `/login`, you can skip this page. amux works without it.

This page is for when you have several subscriptions, for example a personal plan and a seat in a team or organization, and you want to choose which one each session bills to. amux calls them **accounts** and gives each one a letter:

| Account | Letter | Slot file (mode 600) | Typical use |
|---|---|---|---|
| `personal` | **P** | `~/.config/claude-code/env` | your own plan; the default |
| `team` | **T** | `~/.config/claude-code/env.team` | a Team or Enterprise seat |
| `team2` | **X** | `~/.config/claude-code/env.team2` | a second org or seat |

All three are optional. A machine with no slot files uses Claude Code's own `/login`. The names are only labels, so `team` does not have to be a Team plan.

Subscription accounts apply only to claude sessions (and to iTerm2 tabs, which run claude). codex, gemini and opencode can run on an API key instead, see [API keys for codex, gemini and opencode](#api-keys-for-codex-gemini-and-opencode). For agy, `--account` is ignored.

## 1. Create a token for each account

Each slot holds a long-lived token from `claude setup-token`. Run that command in a normal terminal, not inside an agent session, where the token would be written into the transcript:

```sh
claude setup-token
```

It opens a browser. Sign in as the account you want for this slot. Use a private window, or a browser profile that is signed in to that account, so that you do not create a token for the wrong one. The command prints a token that starts with `sk-ant-oat`. Repeat this for each account.

## 2. Store each token in its slot

Paste each token at a silent prompt, so it never appears on screen, in your shell history, or on a command line (`ps` shows command lines to every user on the machine):

```sh
umask 077; mkdir -p ~/.config/claude-code
printf 'Paste the TEAM token: '; IFS= read -rs TOK; echo
printf 'export CLAUDE_CODE_OAUTH_TOKEN=%s\nexport CLAUDE_ACCOUNT=team\n' "$TOK" > ~/.config/claude-code/env.team
unset TOK; chmod 600 ~/.config/claude-code/env.team
```

Do the same for `env` (with `CLAUDE_ACCOUNT=personal`) and `env.team2` (with `CLAUDE_ACCOUNT=team2`). Then check the slots. These commands print nothing secret:

```sh
ls -l ~/.config/claude-code/          # every slot should be -rw-------
check-claude-auth team                # probes that slot's token directly (no value printed)
```

To put a slot on another machine, copy the file over SSH, which keeps it off every screen: `scp -p ~/.config/claude-code/env.team box1:.config/claude-code/` (create the directory there first with `mkdir -m 700`).

## 3. Log out of the browser session

If a machine has both a token slot and a stored browser login, interactive sessions use the browser login, and they do not fall back to the token when that login expires, about 8 hours later. Every session then stops at `Please run /login · 401`, although the token is still valid.

So on any machine where you use slots, remove the stored login once:

```sh
claude auth logout
```

`check-claude-auth` detects this condition, and `amux-reauth --all` fixes it for running sessions. [auth.md](auth.md) explains it in full.

This has a cost: a machine that signs in only with tokens cannot use Claude in Chrome, because browser control needs `/login`. Keep `/login` on the one computer where you want browser control, and do not put slots there.

## 4. Pick the account per session

```sh
amux exec api --provider claude --dir ~/projects/api --account team    # stored with the session
amux start api --account personal                                      # this launch only
amux account api                                                       # show it
amux account api X                                                     # change it (session must be stopped)
amux -H box1 exec api --provider claude --dir ~/projects/api --account T   # same, on another machine
```

With no `--account`, a new session takes the account of the terminal you launch it from (`$CLAUDE_ACCOUNT`), else `personal`.

A session whose slot is missing on that machine does not start. It never bills a different subscription instead.

`amux ls` shows the account in front of every claude session: `P:cc:api`, `T:cc:api`, `X:cc:api`. The web dashboard shows the same letter on each card; click it to change the account of a stopped session.

## 5. Switch the terminal itself (optional)

`lib/ccacct.sh` adds two shell functions. Source it from your rc file:

```sh
echo '. ~/path/to/amux-nui-public/lib/ccacct.sh' >> ~/.zshrc     # or ~/.bashrc
```

```sh
ccacct                 # which account this terminal uses
ccacct team            # switch this terminal (plain `claude` and new amux sessions follow)
ccrun team2 claude     # run one command on another account; the terminal stays as it was
```

## Rotating a token

Create a new token with `claude setup-token`, overwrite the slot file the same way, then restart the sessions that use it (`amux stop <name>; amux start <name>`). The conversation resumes. A new token does not revoke the old one. If the old one may have leaked, revoke it in your Claude account settings.

## API-key accounts

A session can also bill an Anthropic API key per token, instead of a subscription. Give each key a name and keep it in a file only you can read:

```sh
mkdir -p ~/.config/claude-code/api
( umask 077; read -rs -p 'API key: ' k; printf '%s\n' "$k" > ~/.config/claude-code/api/lab.key; unset k; echo )
```

Paste the key at the silent prompt. Then use the name as the account:

```sh
amux exec research --provider claude --dir ~/research --account lab   # stored with the session
amux start notes --account lab                                         # one launch only
```

At launch amux exports `ANTHROPIC_API_KEY` from that file, so the key never appears on a command line, and drops the subscription token for that session. `amux ls` marks the session `A:cc:`. The first time Claude Code sees a new key it may ask once, in the pane, whether to use it. A file that other users can read is refused: `chmod 600` it.

## API keys for codex, gemini and opencode

codex, gemini and opencode have no subscription accounts in amux, but each can run on a named API key from the same folder, with the same flag. Without `--account`, each keeps its own login, as before.

| Agent | Key | What amux does at launch |
|---|---|---|
| codex | an OpenAI key | runs codex through a key-only model provider that reads `OPENAI_API_KEY`; the ChatGPT login is not used |
| gemini | a Gemini API key | exports `GEMINI_API_KEY` and forces the auth type to the key with a system-settings file, which keeps the machine's own system settings |
| opencode | the key of the provider the model names | gives OpenCode that key as its only credential, so it cannot pick a stored login or a subscription; the model must be named |

```sh
amux exec review --provider codex --dir ~/app --account openai-lab
amux exec docs --provider gemini --dir ~/docs --account gemini-lab
amux exec calc --provider opencode --dir ~/calc --account lab --model anthropic/<model>
```

OpenCode lists a cloud provider's models only when it has a key for that provider, so amux checks the model name against `opencode models <provider>` read with the session's key. A key amux does not recognise (DeepInfra, for example) goes to the provider the model names.

`amux account <name> <key name>` stores a key and `amux account <name> none` puts the session back on the agent's own login; a running session restarts on the change. `amux start <name> --account none` leaves a stored key out for one launch.

amux reads a key's kind from its first characters and refuses one of the wrong kind by name, for example an Anthropic key for codex. P, T and X stay Claude's: `--account team` for codex is refused. `amux ls` marks these sessions `A:cx:`, `A:gm:` and `A:oc:`. As with Claude, the key is read inside the session's own shell and never appears on a command line, and through `amux -H <box>` the key file must be on that machine.
