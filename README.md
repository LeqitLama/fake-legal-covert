# CovertRelay (Anti Chat-Control Protocol)

A zero-knowledge, browser-native client designed to bypass client-side scanning (CSAM filters) and server-side mail inspection.

Developed in response to the European Union's Chat Control regulation, this utility encrypts raw text payloads using **AES-256-GCM** and embeds the ciphertext invisibly into the pixel data (**LSB Steganography**) of standard PNG image attachments.

## How it Bypasses Chat Control

Under Chat Control, email and messenger providers are legally forced to automatically scan message text and image attachments before they leave the device (Client-Side Scanning) or once they hit the servers.

CovertRelay defeats this scanning architecture through two layers of defense:

1. **Cryptographic Obfuscation:** The message text is encrypted client-side using a PBKDF2 derived key and AES-GCM. Scanning algorithms attempting text-mining or keyword detection only see random noise. There are no identifiable cryptographic headers (like PGP headers) that could flag the attachment.
2. **Visual Steganography:** The encrypted binary payload is distributed across the least significant bits (LSB) of the image's red, green, and blue color channels. The scanner sees a completely clean, innocent image file with a unique, non-blacklisted file hash.

## Features

- **Browser Native:** Runs 100% locally in the browser. Zero dependencies. No server communication.
- **Strong Encryption:** PBKDF2 key derivation (100,000 iterations) with AES-GCM-256.
- **Generative Carrier:** If no carrier image is provided, the tool dynamically generates a unique gradient/noise art carrier canvas on the fly.
- **Secure Sandbox:** HTML5 Canvas API and Web Crypto API are executed entirely inside the browser's sandbox.

## Getting Started

1. Download the `index.html` file.
2. Double-click the file to open it in any modern web browser (works offline).
3. **To Hide a Message:** Enter your text, set a password, choose or generate a carrier image, and click "Generate". Download the resulting PNG.
4. **To Read a Message:** Drag the PNG into the Decrypt tab, enter the password, and retrieve the original text.

---

Brought to you by [fake.legal](https://fake.legal) - Privacy-first tools.
