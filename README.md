# Lamp Gradient Generator

A browser-based tool that analyzes any image and outputs the ideal colors for a two-lamp gradient setup. Drop in a photo of your room, a sunset, album art — whatever vibe you're going for — and get the perfect left and right lamp colors. Optionally connects to **Home Assistant** to control your real lights automatically.

![Screenshot](Screenshot.png)

## Usage

1. Open `gradient-lamp.html` in any modern browser (Chrome, Edge, Firefox, Safari).
2. Drag & drop an image onto the page, or click to browse for one.
3. The app splits the image into left and right halves, extracts the dominant color from each side, and displays:
   - **Left Lamp** and **Right Lamp** hex codes and RGB values
   - A **gradient preview bar** showing how the two colors blend
   - A full **8-color palette** extracted from the image
4. Click any hex code or palette chip to copy it to your clipboard.
5. **Drag & drop** any palette chip onto either lamp card to override that side's color.

## Extraction Modes

Toggle between three color-picking strategies depending on your image:

| Mode | Best For |
|---|---|
| **Dominant Color** | Most images — picks the largest non-gray color cluster per side |
| **Most Vibrant** | Colorful scenes — favors the most saturated cluster |
| **Brightness Weighted** | Dark or moody photos — biases toward brighter tones |

Switching modes re-analyzes the image and updates the lamps instantly if Home Assistant is connected.

## Home Assistant Integration

Control two real lights directly from the page. Colors are sent automatically on every image upload, extraction mode change, or palette drag-and-drop.

### Webhook Mode (recommended)

1. Import `room_gradient.yaml` into your HA `config/automations/` directory, or create a new automation and paste its contents via **Edit in YAML**.
2. Replace `webhook_id`, and the two `entity_id` values with your own.
3. Reload automations in **Developer Tools → YAML → Automations**.
4. In the web page, expand the Home Assistant panel, enter your HA URL and the same webhook ID.

> **Important:** Do not switch back to the HA visual editor after saving — it flattens the Jinja2 templates into static values. Always use "Edit in YAML".

### Direct API Mode

1. In HA, go to **Profile → Security → Long-Lived Access Tokens** and create a token.
2. In the web page, switch to **Direct API** mode and enter your token and both light entity IDs.

No automation is needed — the page calls the `light.turn_on` service directly.

## Customization

- **Room name** — Click the room name in the HA panel header to rename it (e.g. "Bedroom", "Living Room").
- **Lamp names** — Click either lamp label to rename it.
- All customizations (room name, lamp names, HA URL, webhook ID, tokens, entity IDs) persist in `localStorage` across sessions.
- **Reset All Settings to Default** — Button at the bottom of the HA panel clears all saved data and restores defaults.

## How It Works

- The image is drawn to an off-screen canvas and split at the horizontal midpoint.
- Each half is analyzed using **k-means clustering** (k=5–6) with k-means++ initialization to find dominant color groups.
- A slight **saturation boost** is applied so colors look vivid on real lamps/LEDs.
- Everything runs **100% client-side** — no uploads, no server, no dependencies.

## Files

| File | Description |
|---|---|
| `gradient-lamp.html` | The main app — open in a browser |
| `room_gradient.yaml` | Ready-to-use Home Assistant automation |
| `README.md` | This file |

## Requirements

- A modern web browser with JavaScript enabled.
- **Optional:** A Home Assistant instance on the local network for live lamp control.

## Supported Formats

JPG, PNG, WEBP — any image format your browser can render.
