# QRC

QRC is a browser-based QR code tool for creating, customizing, and reading QR codes. It provides a simple interface for generating QR codes with custom colors and an optional center logo, as well as scanning existing QR codes.

## Features

### Create QR codes
- Generate QR codes from a URL or plain text.
- Customize foreground and background colors.
- Choose from preset color combinations.
- Add an optional image logo to the center of the QR code.
- Download the result as a PNG in several sizes.
- Share the generated image where browser sharing is supported.

### Read QR codes
- Decode QR codes from uploaded images.
- Scan QR codes using a device camera.
- Copy decoded content.
- Open decoded web links directly.

## Use

Visit the live application:

**https://qrc-tan.vercel.app**

Choose **Create QR** to generate a code or **Read QR** to scan an existing one. Camera scanning requires browser permission and a secure connection (HTTPS).

## Technology

QRC is a lightweight, client-side web application built with:
- HTML
- CSS
- JavaScript
- [QRCode.js](https://github.com/davidshimjs/qrcodejs) for QR code generation
- [jsQR](https://github.com/cozmo/jsQR) for QR code reading

No account or server-side processing is required. QR generation and image decoding take place in the browser. External library files are loaded from public CDNs.

## Run locally

1. Clone this repository:
   ```bash
   git clone https://github.com/miki8013/QRC.git
   ```
2. Open `index.html` in a modern web browser.

For camera scanning, run the page through a local development server or an HTTPS host, then grant camera permission when prompted.

## License

No license has been specified yet. All rights remain with the repository owner unless a license is added.
