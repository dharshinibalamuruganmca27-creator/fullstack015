
# 🐾 CATZ CALC - Glassmorphic MCA Calculator

CATZ CALC is a modern, sleek, and highly stylized web-based calculator. Unlike traditional calculators, it features a **Dynamic Single-Action Logic** system, using a glassmorphism UI design and a state-driven interface to perform calculations.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Tech](https://img.shields.io/badge/Tech-HTML5%20%7C%20CSS3%20%7C%20JS-orange)

## ✨ Features

*   **Glassmorphic Design:** Uses `backdrop-filter: blur`, transparency, and vibrant gradients for a high-end, modern aesthetic.
*   **Dynamic Action Key:** Instead of messy operator buttons, a single multi-functional button cycles through operations (+, -, *, /) and changes its behavior based on the calculation state.
*   **State-Driven Logic:** The UI intelligently transitions between inputting the first number, selecting an operator, inputting the second number, and displaying results.
*   **Fully Responsive:** Designed with CSS Grid and Flexbox to ensure it looks great on all screen sizes.
*   **Zero Dependencies:** Built purely with Vanilla JavaScript, HTML5, and CSS3.

## 🚀 Live Demo
> **Note to user:** If you host this on GitHub Pages, insert your link here! 
> `https://yourusername.github.io/your-repo-name/`

## 🛠️ How It Works

This calculator follows a unique **State Machine** workflow:
1.  **Input 1:** Enter your first value.
2.  **Choose Mode:** Click the primary action button to select your operator (Addition, Subtraction, Multiplication, Division).
3.  **Input 2:** Enter your second value.
4.  **Calculate:** Hit the result button to see the magic.
5.  **Reset:** Use the "RESET SYSTEM" button to clear the memory and start over.

## 🎨 UI/UX Highlights
- **Vibrant Gradients:** A tri-color animated-style background.
- **Micro-interactions:** Buttons lift on hover and depress when clicked for a tactile feel.
- **Visual Feedback:** The main action button changes colors (Pink/Red/Green) based on the current mode.

## 📂 Installation

No installation required! To run this project locally:

1.  Clone the repository:
    ```bash
    git clone https://github.com/yourusername/catz-calc.git
    ```
2.  Navigate to the folder:
    ```bash
    cd catz-calc
    ```
3.  Open `index.html` in your favorite browser.

## 📝 Code Structure

- **HTML:** Semantic structure for the calculator body and display.
- **CSS:** Uses CSS Variables (`:root`) for easy theme customization and CSS Grid for the button layout.
- **JavaScript:** 
    - `appendNum()`: Handles number input logic.
    - `handleAction()`: The brain of the dynamic button; manages the calculation state.
    - `updateActionButton()`: Updates the UI text and color dynamically.

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create.
1. Fork the Project.
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`).
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the Branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

---
**Developed with ❤️ by [Mahalakshmi b]**
