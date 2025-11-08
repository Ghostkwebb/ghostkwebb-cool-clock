# 🌟 Cool Clock 🌟

A stylish, centered clock and date widget for Übersicht, featuring a custom, futuristic font for the day of the week.

## 📸 Screenshots

|               Only Plugin               |     Fullscreen With Live wallpaper     |
| :-------------------------------------: | :------------------------------------: |
| ![](https://github.com/user-attachments/assets/b9807ccc-0ad1-47df-96c1-b798f959619e) | ![](https://github.com/user-attachments/assets/7ea4444f-041a-4f7b-860d-82150783b249) |

---

## 📦 Installation

Installing **Cool Clock** is quick and easy.

### Prerequisites

- [**Übersicht**](https://tracesof.net/uebersicht/) installed and running on your macOS system.

### Steps

1.  **Download the Widget:**

    - Download the zipped widget file: `Cool Clock.widget.zip`
    - **OR** Clone this repository: `git clone https://github.com/ghostkwebb/cool-clock.git`
    - **OR** Download the unzipped folder named `Cool Clock.widget`.

2.  **Locate Your Widget Folder:**

    - In the Übersicht Menu Bar application, click **"Open Widgets Folder..."**

3.  **Install:**
    - Drag the unzipped folder, **`Cool Clock.widget`**, directly into your Übersicht widgets folder.

The clock should appear instantly on your desktop! If it doesn't, refresh the widgets from the Übersicht menu.

---

## ⚙️ Customization

### Font

The primary display font is set in the `ghostkwebb-cool-clock.jsx` file. The widget uses a custom font for the day and a fallback font for the rest.

### Colors

You can easily change the color and text-shadow by editing the `.className` export in the `ghostkwebb-cool-clock.jsx` file:

```css
color: #f7f3e8; /* Change this hex value for a new color */
font-family: "Helvetica Neue", Helvetica, Arial, sans-serif;
text-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
```
