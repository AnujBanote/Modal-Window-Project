# 📌 Modal Window Project

This project demonstrates how to create a **modal window** using HTML, CSS, and JavaScript.  
The modal can be opened using multiple buttons and closed by clicking the close button ❌ or the overlay background.

---

## 📂 Project Structure

📁 modal-project
├── index.html # Main HTML file
├── style.css # Styles for modal and UI
└── script.js # JavaScript to control modal behavior

---

## 🚀 Features

- 🎯 **Multiple Open Buttons** — Any of the "Show Modal" buttons will open the modal.
- 🛑 **Multiple Closing Methods** — Close via:
  - Clicking the ❌ close button.
  - Clicking outside on the overlay background.
  - Clicking Esc button on Keyboard. 
- 💻 **Responsive Design** — Works on various screen sizes.
- 🎨 **Modern UI Styling** — Clean, gradient background with smooth modal appearance.

---

## 🛠️ Technologies Used

- **HTML5** — Structure of the modal window.
- **CSS3** — Styling for the modal, overlay, and buttons.
- **JavaScript (ES6)** — Logic to handle open/close functionality.

---

## 📖 How It Works

1. **Query Selectors**:  
   JavaScript selects all `.show-modal` buttons, the `.modal` element, `.overlay`, and the `.close-modal` button.

2. **Open Modal**:

   - Loops over each `.show-modal` button and attaches a click event listener.
   - Removes the `.hidden` class from the modal and overlay.

3. **Close Modal**:
   - Adds `.hidden` class to modal and overlay.
   - Triggered by:
     - Clicking `.close-modal` button.
     - Clicking `.overlay`.
     - Clicking `Esc` Button.

---

## 📸 Screenshot

![UI](/screenshots/ui.png)
![Modal Example](/screenshots/msg.png)

---

## ✨ Future Improvements

- Add different content for each button click.
- Animate modal with fade/slide effects.
- Apply Glassmorphism or other modern UI effects.

---

## 👨‍💻 Author

Developed by Anuj Banote with ❤️ using HTML, CSS, and JavaScript.
