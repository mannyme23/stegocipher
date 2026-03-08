# 🔒 StegoCipher — Hide Messages in Images

A browser-based steganography tool that hides secret text messages inside ordinary images using **LSB (Least Significant Bit)** encoding. The resulting image looks completely identical to the original — nobody can tell a message is hidden inside.

**[Try it live →](https://yourusername.github.io/stegocipher)** *(update after enabling GitHub Pages)*

---

## What is Steganography?

Steganography is the art of hiding information in plain sight. Unlike encryption (which scrambles a message so it can't be read), steganography hides the fact that a message exists at all. The word comes from the Greek *steganos* (covered) and *graphia* (writing).

This tool uses **LSB steganography** — it changes the least significant bit of each pixel's colour value to store message data. A 1-bit change in a colour value (e.g. 200 → 201) is completely invisible to the human eye.

---

## Features

- 🖼️ **Drag and drop** image upload
- 💬 **Hide any text** inside an image — the output looks identical to the original
- 📊 **Capacity meter** — shows how much of the image's storage you're using
- 🔍 **Reveal tab** — extract hidden messages from encoded images
- ⚡ **Chunked processing** with a live progress bar — handles large images smoothly
- 📋 **Copy to clipboard** for decoded messages
- ✈️ **Fully offline** — everything runs in your browser, nothing is sent anywhere
- 📦 **Single HTML file** — no install, no dependencies

---

## How to Use

### Option 1 — Live website
Click the link above. Nothing to install.

### Option 2 — Run locally
1. Download `index.html`
2. Double-click it to open in any browser
3. Works offline

---

## Hiding a Message

1. Open the **Hide Message** tab
2. Drop any image onto the upload area
3. Type your secret message in the text box
4. Watch the capacity meter to make sure your message fits
5. Click **Encode & Download Image**
6. A new PNG file is saved — it looks identical to your original

## Revealing a Message

1. Open the **Reveal Message** tab
2. Drop the encoded PNG onto the upload area
3. Click **Extract Hidden Message**
4. Your secret message appears

---

## How LSB Encoding Works

Every image is made of pixels, and every pixel has three colour channels: Red, Green, Blue. Each channel is stored as a number from 0–255.

To hide a message, each character is converted to its 16-bit binary representation. Those bits are then written into the **least significant bit** (the last bit) of each colour channel value:

```
Original pixel R value:  200  =  11001000
                                         ↑ last bit changed to store 1 bit of message
Encoded pixel R value:   201  =  11001001
```

A change of ±1 in a colour value is invisible to the human eye. To reveal the message, the last bit of each channel is read back and reassembled into characters.

---

## Limitations

- **Output must be saved as PNG** — JPG compression would destroy the hidden data
- **The receiver needs StegoCipher** to decode the message
- **No encryption** — the message is hidden, not encrypted. For sensitive information, encrypt your message before hiding it
- **Large images = more capacity** — a 1000×1000 image can hold roughly 46,000 characters

---

## Security Note

This tool provides **security through obscurity** — the message is hidden but not encrypted. Anyone who knows to look with StegoCipher and has the image could read it. For sensitive communications, encrypt your message first and then hide the encrypted text.

---

## License

MIT License — see [LICENSE](LICENSE) for details.
