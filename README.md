# ✍️ ScribeWritta

> **Type your assignment. Get it in your handwriting. Done.**

ScribeWritta is a Python app that converts any typed text into a handwritten-style PDF using your own custom handwriting font (TTF/OTF). Perfect for students who want their assignments to look handwritten — without actually handwriting them.

---

## ✨ Features

- 🖋️ **Custom Handwriting Font** — Upload any `.ttf` or `.otf` handwriting font
- 📄 **A4 & Letter Page Sizes** — Choose your preferred page format
- 🎨 **Full Color Control** — Set body text color, background color, and margin line color
- 📐 **Flexible Margins** — Configure left, right, top, and bottom margins in mm
- 📏 **Margin Line Styles** — None, Two-line (top + left), or Four-line (full border)
- 🔠 **Smart Heading Detection** — Automatically detects and styles headings in black at a larger size
- 🔤 **Character Spacing** — Adjust letter spacing; use negative values for a connected cursive look
- 📝 **Word Wrapping** — Accurate text wrapping using ReportLab font metrics
- ⚡ **Instant PDF Download** — Generate and download your PDF in seconds

---

## 🖥️ Demo

Built with [Gradio](https://gradio.app/) — runs entirely in your browser once launched.

![ScribeWritta UI](assets/scribewritta-ui.png)

---

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- pip

### Installation

```bash
git clone https://github.com/yourusername/scribewritta.git
cd scribewritta
pip install -r requirements.txt
```

### Requirements

```
gradio
reportlab
```

Install manually if needed:

```bash
pip install gradio reportlab
```

### Run

```bash
python app.py
```

Then open the local URL shown in your terminal (usually `http://127.0.0.1:7860`).

To create a public shareable link:

```python
demo.launch(share=True)
```

---

## 🖋️ Getting a Handwriting Font

You need a `.ttf` or `.otf` handwriting font to use ScribeWritta. You have two options:

---

### Option 1 — Use Your Own Actual Handwriting (Recommended) 🌟

Turn your real handwriting into a font using **[Calligraphr](https://www.calligraphr.com)** (free tier available):

1. **Download the template** from [calligraphr.com](https://www.calligraphr.com) — it looks like this:

   ![Calligraphr Template](assets/calligraphr-template.png)

2. **Print the template** and fill in each box with your handwriting — write each letter, number, and symbol in the corresponding cell.

3. **Scan or photograph** the completed sheet (include all four corner markers in the image).

4. **Upload to Calligraphr** — it automatically maps your handwriting to the correct characters.

5. **Download your font** as a `.ttf` file.

6. **Upload it to ScribeWritta** and your PDFs will be in *your actual handwriting*. ✨

> 💡 **Tips for best results:**
> - Write naturally — don't try to be too neat or it won't look authentic
> - Use a dark pen on white paper for a clean scan
> - Make sure all four corner QR markers are visible in your photo/scan
> - Calligraphr's free plan supports up to 75 characters (enough for all letters + basics)

---

### Option 2 — Download a Free Handwriting Font

Browse ready-made handwriting fonts from these sources:

- [Google Fonts — Handwriting category](https://fonts.google.com/?category=Handwriting)
- [DaFont — Handwritten fonts](https://www.dafont.com/theme.php?cat=605)

Download the `.ttf` file and upload it in the app.

---

---

## ⚙️ Configuration Options

| Setting | Description | Default |
|---|---|---|
| Page Size | A4 or Letter | A4 |
| Font Size | Body text size in pt | 15 |
| Heading Font Size | Heading text size in pt | 18 |
| Line Spacing | Multiplier for line height | 1.9 |
| Character Spacing | Adjust letter spacing (negative = connected) | 0 |
| Margin Left/Right/Top/Bottom | Page margins in mm | 25 / 15 / 20 / 15 |
| Margin Style | None / Two-line / Four-line | Two-line |
| Body Text Color | Hex color for body text | `#0000FF` (blue) |
| Background Color | Page background color | `#FFFFFF` (white) |
| Margin Line Color | Color of the drawn margin lines | `#444444` |

> 💡 **Tip:** Headings are always rendered in **black**, regardless of the body text color setting.

---

## 🧠 How Heading Detection Works

ScribeWritta automatically identifies headings using a set of heuristics:

- Line is **short** (≤ 8 words, < 60 characters)
- Line uses **Title Case** or is **ALL CAPS**
- Line appears **after a blank line** or at the start of the text
- Line is **followed by a blank line** or a short line

Detected headings are rendered at the heading font size in black.

---

## 📁 Project Structure

```
scribewritta/
├── app.py          # Main application (Gradio UI + PDF generation)
└── README.md
```

---

## 🛠️ Built With

- [Gradio](https://gradio.app/) — Web UI framework
- [ReportLab](https://www.reportlab.com/) — PDF generation

---

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you'd like to change.

1. Fork the repo
2. Create your feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

<center><sub>ScribeWritta — because life's too short to handwrite everything 😅</sub></center>
