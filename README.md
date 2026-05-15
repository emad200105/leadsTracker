# Leads Tracker

A small Chrome extension and demo page to save and manage URLs (leads) in the browser using `localStorage`.

## Summary

This project provides a popup UI (and a standalone demo page) that lets you:

- Save a typed URL/lead.
- Save the current browser tab URL (requires loading the project as a Chrome extension).
- Delete all saved leads (double-click the "Delete All" button).

The extension uses Manifest V3 and the `tabs` permission to read the active tab URL.

## Project files

- `index.html` — extension popup / demo page UI.
- `index.js` — main script: manages leads array, `localStorage`, and UI interactions.
- `index2.html` / `index2.js` — a small separate demo/test page.
- `index.css` — basic styles.
- `manifest.json` — Chrome extension manifest (v3).
- `icon.png` — extension icon (expected by `manifest.json`, add if missing).

## Usage

As a Chrome extension (full functionality):

1. Open `chrome://extensions` in Chrome.
2. Enable **Developer mode**.
3. Click **Load unpacked** and select this project folder.
4. Click the extension icon to open the popup (`index.html`), then use the buttons:
   - `Save input` — saves the URL typed in the input field.
   - `SAVE TAB` — saves the current active tab URL (requires extension context).
   - `Delete All` — double-click to clear all saved leads from `localStorage`.

As a standalone demo page (limited):

- Open `index.html` in a normal browser window. The `Save input` and `Delete All` features work, but `SAVE TAB` will not (needs extension `tabs` permission).

## Development

- Edit files and reload the extension or refresh the page to see changes.
- The code stores leads in `localStorage` under the key `myLeads` (JSON array).
- `index2.js` contains a small example function used for testing/debugging.

## Notes

- Ensure `icon.png` exists in the project folder so the extension icon displays correctly.
- Manifest uses `manifest_version: 3` and requests the `tabs` permission for `chrome.tabs.query()`.

## License

This project currently has no license file. Add one if you plan to publish or share this project.
