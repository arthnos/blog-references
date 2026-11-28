Set up an always-on personal agent on stock Claude Code. Go through these
steps in order.

## 1. Where it lives

Ask me where to put the agent. Offer ~/agents/alice as the recommended choice
and let me name another folder. Create the folder.

## 2. The agent's prompt

Ask me for the agent's prompt and save what I give you as CLAUDE.md in the
agent's folder, as it is. The start script refers to its section "Start".

## 3. The files

Create these files in the agent's folder exactly as given, and make the
scripts executable. The code is indented by four spaces here; remove that
indent in the files.

### tasks.md

One line per task: when, a colon, then the prompt. Start it with this one as an example:

    Every day at 08:00: Send me a short good-morning message on Telegram.

### .claude/settings.json

    {
      "env": { "CLAUDE_AUTOCOMPACT_PCT_OVERRIDE": "80" },
      "hooks": {
        "PreCompact": [
          { "matcher": "auto", "hooks": [ { "type": "command", "command": "${CLAUDE_PROJECT_DIR}/hooks/pre-compact.sh" } ] }
        ],
        "Stop": [
          { "hooks": [ { "type": "command", "command": "${CLAUDE_PROJECT_DIR}/hooks/save-memory.sh" } ] }
        ]
      }
    }

### hooks/pre-compact.sh

    #!/bin/bash
    # PreCompact hook. Holds an automatic compaction back once, so the agent can save
    # to memory first. The next attempt goes through.
    cd "$CLAUDE_PROJECT_DIR" || exit 0
    if [ -f .memory-saved ]; then
      rm -f .memory-saved
      exit 0
    fi
    touch .save-due
    exit 2

### hooks/save-memory.sh

    #!/bin/bash
    # Stop hook. When a compaction was held back, tells the agent to save to memory
    # before the turn ends. After that, the compaction is let through.
    input=$(cat)
    cd "$CLAUDE_PROJECT_DIR" || exit 0
    [ -f .save-due ] || exit 0
    if [ "$(echo "$input" | jq -r '.stop_hook_active')" = "true" ]; then
      # The agent has just saved: let the turn end and the next compaction run.
      mv .save-due .memory-saved
      exit 0
    fi
    echo '{"decision": "block", "reason": "The context is about to be compacted."}'

### start.sh

    #!/bin/bash
    # Starts the agent as a normal Claude Code session.
    # launchd runs this at login, and again whenever the session ends.
    NAME=alice
    cd "$(dirname "$0")" || exit 1
    rm -f .save-due .memory-saved

    # Always the same session: the first run creates it, later runs resume it.
    if [ -f .session-id ]; then
      SESSION=(--resume "$(cat .session-id)")
    else
      uuidgen | tr '[:upper:]' '[:lower:]' > .session-id
      SESSION=(--session-id "$(cat .session-id)")
    fi

    # Claude Code needs a terminal and launchd has none, so expect provides one.
    # The prompt goes before --channels: that flag takes a list and would swallow it.
    exec expect -f - claude --model opus --name "$NAME" "${SESSION[@]}" \
      "Start of session. Follow the 'Start' section in CLAUDE.md." \
      --channels plugin:telegram@claude-plugins-official <<'EOF'
    log_user 0
    set timeout -1
    spawn -noecho {*}$argv
    expect eof
    EOF

### com.alice.agent.plist

The launchd job. Replace FOLDER with the agent's folder as a full path,
HOME_DIR with my home folder, and CLAUDE_DIR with the folder the claude command
is in. Add the folders of bun and jq to PATH if they are somewhere else.

    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
    <plist version="1.0">
    <dict>
      <key>Label</key><string>com.alice.agent</string>
      <key>ProgramArguments</key>
      <array>
        <string>/bin/bash</string>
        <string>FOLDER/start.sh</string>
      </array>
      <key>EnvironmentVariables</key>
      <dict>
        <key>PATH</key><string>CLAUDE_DIR:/opt/homebrew/bin:/usr/bin:/bin</string>
        <key>HOME</key><string>HOME_DIR</string>
      </dict>
      <key>RunAtLoad</key><true/>
      <key>KeepAlive</key><true/>
      <key>StandardOutPath</key><string>FOLDER/start.log</string>
      <key>StandardErrorPath</key><string>FOLDER/start.log</string>
    </dict>
    </plist>

## 4. Telegram and the job

Walk me through what only I can do:

- create a Telegram bot with BotFather
- install the official Telegram plugin in the agent's folder and give it the token
- pair my account and set the allowlist

After that, copy the job to ~/Library/LaunchAgents, load it, and check with me
that a Telegram message gets an answer.
