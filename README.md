# Keyboard Layout Configuration

This repository contains keyboard layout files for use with [Via](https://usevia.app).

## What is Via?

Via is a web-based keyboard configuration application that allows you to remap keys, create macros, and customize your keyboard layout in real-time without needing to reflash firmware.

## Browser Requirements

Via requires a browser that supports the WebHID API to communicate with your keyboard. Supported browsers include:
- Chrome/Chromium (recommended)
- Edge
- Opera

**Note:** Firefox and Safari do not currently support WebHID API.

## How to Use Via

1. **Access Via**
    - Visit [https://usevia.app](https://usevia.app) in a WebHID-compatible browser
    - No download required - it runs entirely in your browser

2. **Connect Your Keyboard**
    - Plug in your Via-compatible keyboard
    - Via will automatically detect compatible keyboards

3. **Load Keyboard Layout**
    - If your keyboard is automatically detected, you're ready to go
    - If not detected, you may need to load a keyboard definition file

## Uploading Custom Layout Files

### For Keyboard Definition Files (.json)

1. Open [https://usevia.app](https://usevia.app) in your browser
2. Go to **Settings** (gear icon)
3. Enable **Show Design tab**
4. Click on the **Design** tab
5. Click **Load Draft Definition**
6. Select your `.json` keyboard definition file
7. Your keyboard should now appear in Via

### For Keymap Files

1. With your keyboard connected and recognized in Via
2. Go to **File** → **Import Keymap**
3. Select your keymap file
4. The layout will be applied to your keyboard

## File Types

- **`.json`** - Keyboard definition files that tell Via about your keyboard's layout
- **`.via`** - Keymap files containing your custom key assignments

## Additional Resources

- Check [https://caniusevia.com/](https://caniusevia.com/) for keyboard compatibility information. Keep in mind that your keyboard may already be supported even if it's not listed.

## Troubleshooting

- Ensure you're using a WebHID-compatible browser (Chrome, Edge, or Opera)
- Ensure your keyboard supports Via firmware
- Try refreshing the browser if your keyboard isn't detected
- Check that you have the correct keyboard definition file for your specific keyboard model