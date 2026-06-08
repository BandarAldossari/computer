

# 🖥️ Computer Data Reference
 
A bilingual interactive cheat sheet for computer data representation — covering binary, hex, ASCII, memory layout, signed numbers, IEEE 754 floats, and more — with live conversions and instant EN/AR language switching. Built as a single self-contained HTML file, no internet or build tools required.
 
---
 
## 📸 Preview
![Preview](./preview.png)
 
---
 
## ✨ Features
 
- 🔢 **Number Systems** — Binary, Decimal, Octal, and Hexadecimal explained side by side with a full comparison table
- ⚡ **Interactive Converter** — Type hex, decimal, binary, or ASCII text and all other fields update instantly
- 📜 **ASCII Table** — Tabbed view for A–Z, a–z, 0–9, and symbols with Hex + Binary columns
- 🔗 **Hex ↔ Binary Mapping** — All 16 hex digits visualized as 4-bit groups
- 🗂️ **Memory & Addresses** — Visual byte layout for a string in RAM, plus Big/Little Endian explained
- ± **Signed Numbers** — Two's Complement walkthrough with visual bit display
- 𝑓 **IEEE 754 Float** — Sign / Exponent / Mantissa layout for 3.14
- 💾 **Storage Units** — Bit → PB with SI vs binary prefix note
- 🌐 **Unicode & UTF-8** — Byte sizes for ASCII, Arabic, CJK, and emoji
- 🌙 **Dark / Light mode** — Smooth transition, preference saved to `localStorage`
- 🌍 **EN / AR toggle** — All text switches instantly, layout flips to RTL for Arabic
---
 
## 🚀 Getting Started
 
No installation needed. Just open the file in any modern browser.
 
```bash
# Clone the repository
git clone https://github.com/BandarAldossari/computer.git
 
# Navigate into the folder
cd computer
 
# Open the file
open computer-data-reference.html
# or just double-click it in your file manager
```
 
---
 
## 📁 Project Structure
 
```
computer/
├── computer-data-reference.html   # The entire app — single file
├── README.md
└── preview.png                    # Optional: screenshot for README
```
 
---
 
## 🛠️ Tech Stack
 
| Layer | Technology |
|---|---|
| Markup | HTML5 |
| Styling | CSS3 (custom properties, glassmorphism, CSS Grid) |
| Logic | Vanilla JavaScript (no frameworks, no dependencies) |
| Fonts | Inter, JetBrains Mono, Cairo (via Google Fonts) |
| Storage | `localStorage` for language and theme preferences |
 
---
 
## 🌐 Language Support
 
| Language | Direction | Font |
|---|---|---|
| English | LTR | Inter |
| Arabic (العربية) | RTL | Cairo |
 
The toggle button in the top bar switches all visible text instantly without a page reload.
 
---
 
## 🎨 Theming
 
- **Dark mode** — Default. Deep navy background with glassmorphism cards and accent gradients.
- **Light mode** — Soft indigo/white hybrid with the same card structure.
Theme preference is persisted in `localStorage` under the key `pref_theme`.
 
---
 
## 📖 Sections Reference
 
| # | Section | What you learn |
|---|---|---|
| 1 | Number Systems | How Binary, Decimal, Octal, and Hex relate |
| 2 | Interactive Converter | Convert any value across all four bases + ASCII |
| 3 | ASCII Table | Character ↔ Decimal ↔ Hex ↔ Binary |
| 4 | Hex ↔ Binary Mapping | Why each hex digit equals exactly 4 bits |
| 5 | Memory & Addresses | RAM layout, null terminator, endianness |
| 6 | Signed Numbers | Two's Complement, sign bit, negative ranges |
| 7 | Float / IEEE 754 | How decimals like 3.14 are stored in 32 bits |
| 8 | Storage Units | Bit, Byte, KB, MB, GB, TB, PB — and the SI vs binary difference |
| 9 | Unicode & UTF-8 | Variable-width encoding for all world characters |
 
---
 
## 🤝 Contributing
 
Contributions are welcome!
 
1. Fork the repository
2. Create a new branch: `git checkout -b feature/computer`
3. Make your changes
4. Commit: `git commit -m "Add computer"`
5. Push: `git push origin feature/computer`
6. Open a Pull Request
---
 
## 📄 License
 
This project is licensed under the **MIT** License — see the [LICENSE](./LICENSE) file for details.
 
---
 
## 👤 Author
 
**Ms3ry**
- GitHub: [@BandarAldossari](https://github.com/BandarAldossari)

---
 
## ⭐ Acknowledgements
 
- [Inter Font](https://rsms.me/inter/) by Rasmus Andersson
- [JetBrains Mono](https://www.jetbrains.com/lp/mono/) by JetBrains
- [Cairo Font](https://fonts.google.com/specimen/Cairo) via Google Fonts
- ASCII table data based on the original 1963 ANSI X3.4 standard
- IEEE 754 reference: [IEEE Standard for Floating-Point Arithmetic](https://ieeexplore.ieee.org/document/4610935)
---
 
> *"All data inside a computer is ultimately just bits — every other system is just a different way of representing those bits so they become understandable to humans or programs."*


