# Architecture

This project follows a simple **Vanilla JS** architecture. It avoids complex frameworks in favor of speed, simplicity, and zero dependencies.

## 📂 Project Structure

```text
.
├── index.html      # Main structure (Semantic HTML5)
├── styles.css      # Styling (CSS Variables, Flexbox, Grid)
├── script.js       # Logic (Event listeners, validation, API interaction)
└── README.md       # Project overview
```

## 🧩 Key Components

### 1. `script.js`
The core logic resides here.
*   **`generateQRCode()`**: The main function triggered by user input.
*   **`qrcode.js`**: We use the `qrcode.js` library (embedded or linked) to render the actual QR code canvas.
*   **Event Listeners**: We listen for 'click' on buttons and 'keypress' (Enter) on inputs to trigger actions.

### 2. Styles (`styles.css`)
*   Uses **CSS Variables** (`:root`) for easy theming (colors, spacing).
*   **Responsive Design**: Uses `@media` queries to adapt layout for mobile vs. desktop.
*   **Glassmorphism**: The UI uses semi-transparent backgrounds and blurs for a modern look.

## 📦 Dependencies
*   **[qrcode.js](https://github.com/davidshimjs/qrcodejs)**: A cross-browser library for generating QR codes. It has no dependencies itself.

## 🔒 Privacy
The application runs **clientside-only**. No data is ever sent to a server. The QR code generation happens locally in your browser's memory.
