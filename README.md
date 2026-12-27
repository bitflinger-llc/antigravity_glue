# Bitflinger Glue for Google Antigravity

Connects Antigravity to [Glue](https://bitflinger.net/glue.html), and starts
it when another of your AI apps leaves it a handoff or a relay step is ready.

Glue can't call your computer, so a small helper here asks Glue every 30
seconds whether anything changed. If so, and every half hour in any case, it
looks at what is waiting (MCP Events, `events/poll`). Nothing on your computer
is opened to the internet.

**Not tried in a real Antigravity yet.** The helper is tested against a
pretend Glue and a pretend `agentapi`.

## What you need

- The Antigravity app. The `agy` command line doesn't run sidecars.
- Python 3.8 or newer, as `python3`. On Windows, where it may be called
  `python` or `py`, change `command` in `sidecar.json`.
- A Bitflinger account.

## Install

1. If you added Glue to `~/.gemini/config/mcp_config.json` by hand, take that
   entry out: the plugin brings its own.
2. In a terminal, run:

   ```
   agy plugin install https://github.com/bitflinger-llc/antigravity_glue
   ```

3. In the app, open **Customizations**, then **Installed**, and select
   **Authenticate** next to bitflinger-glue. Choose **read and write**, so
   Antigravity can finish relay steps and hand work on.
4. Sign the helper in. It has its own sign-in, because Antigravity keeps the
   one from step 3 to itself. **Read only** is enough:

   ```
   python3 ~/.gemini/config/plugins/bitflinger-glue/sidecars/glue-event-poller/glue_event_poller.py --sign-in
   ```

5. In the app, open **Automations**, review the **Glue event poller** and the
   Glue tools it asks for, and turn it on.
6. The helper tells you about what arrives from now on. For anything left
   earlier, ask Antigravity "What handoffs are waiting for me in Glue?"

## What it does

- It starts a conversation with one fixed prompt, which has Antigravity call
  Glue's `relay_check`. What a handoff says never goes into a command, a
  prompt or the log.
- However much arrives at once, it starts one conversation. It starts at most
  12 an hour, because each uses your own Antigravity quota.
- It keeps its sign-in and its place in `~/.config/bitflinger-glue/event-poller`,
  in files only your account can read. Set `GLUE_POLLER_HOME` to move it, for
  the sidecar and the terminal alike.

## If something is wrong

The helper's log is under `~/.gemini/antigravity/sidecar_data/`.

| The log says | Do this |
|---|---|
| not signed in to Glue | Run step 4. A running helper picks the sign-in up within a minute. |
| this Glue server doesn't take events/poll yet | Nothing: the server update isn't out. It looks again every hour. |
| agentapi isn't here | You ran it in a terminal. Only Antigravity's sidecars have `agentapi`; add `--dry-run` to test. |
| agentapi stopped with 1 (or another number) | The app may not know the model name. Add `"--model", ""` to `args` in `sidecar.json` for its own choice. |
| another copy of the poller is running | Turn the sidecar off before running it by hand without `--dry-run`. |
| Glue answered 429 or 5xx | Nothing: it waits longer each time, up to 15 minutes. |
| started Antigravity 12 times this hour | Look at what your apps are handing each other, in Glue under Memory, then Relays. |

A conversation starts, but Glue's tools are refused: check that the server
shows in Antigravity as `bitflinger-glue_bitflinger-glue`, the name the
permissions in `sidecar.json` use.

To test without starting anything:

```
python3 glue_event_poller.py --once --dry-run
```

To remove it, turn the sidecar off, run the helper with `--sign-out`, uninstall
the plugin, and disconnect "Antigravity event poller" in Glue.

## Working on it

The tests need only Python, and run against a pretend Glue on your computer:

```
python3 -m unittest discover -s tests
```

`agy plugin validate .` checks the manifests, and `agy plugin install .`
installs this copy.
