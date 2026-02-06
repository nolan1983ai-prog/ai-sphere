# AI-Sphere Skill

A visual interface for OpenClaw that represents your AI as an animated 3D particle sphere with voice output.

## When to Use

Use this skill when the user asks for:
- "AI Sphere" or "AI Presence"
- Visual representation of the AI
- Particle visualization
- Voice/TTS interface
- "Show yourself" or similar requests

## How to Use

### 1. Serve the Interface

The HTML file is located at:
```
skills/ai-sphere/index.html
```

Tell the user to open this file in their browser, or serve it locally:

```bash
# Option 1: Open directly
open ~/.openclaw/workspace/skills/ai-sphere/index.html

# Option 2: Serve with Python
cd ~/.openclaw/workspace/skills/ai-sphere
python3 -m http.server 8080
# Then open http://localhost:8080
```

### 2. User Configuration

When the user opens the page, they'll see a setup modal requiring:

| Field | Description | Example |
|-------|-------------|---------|
| Gateway URL | WebSocket URL to OpenClaw gateway | `ws://127.0.0.1:18789` |
| Gateway Token | Authentication token | (from OpenClaw config) |
| Session Key | Session to connect to | `agent:main:main` |

### 3. Finding Gateway Token

Help the user find their token:
```bash
openclaw gateway config | grep token
```

Or check `~/.openclaw/config.yaml` for `api.token`.

## Features

- **3D Particle Sphere**: 500 particles with depth rendering
- **Breathing Animation**: Gentle idle animation
- **Speaking Animation**: Dynamic scatter/reform effect when AI responds
- **Voice Output**: Text-to-speech for AI responses
- **Chat Interface**: Send messages and see conversation bubbles
- **Shared Session**: Connects to existing session (same memory as Telegram/webchat)

## Security Notes

- No secrets are hardcoded — all credentials entered at runtime
- Uses DOMPurify for XSS protection
- Tokens are entered via password field
- Session keys are validated before use

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "Connection Error" | Check gateway URL and ensure OpenClaw is running |
| "Auth Failed" | Verify gateway token is correct |
| No voice | Check browser audio permissions |
| Particles not moving | Refresh the page |

## Credits

Created by Dennis Wong & Nolan 🦞
