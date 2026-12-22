# Interactive Simple Calculator — Web Development Laboratory

A clean, modern, and responsive HTML5/CSS3/JavaScript calculator built for a **Web Development Laboratory** assignment. It features standalone arithmetic functions, conditional division-by-zero validation, `addEventListener()` event handling, dynamic DOM result updates, and an interactive calculation history log—all in a single self-contained file.

## Project Structure

```text
interactive-simple-calculator/
├── simple_calculator.html        # Complete HTML5 calculator (embedded CSS & JavaScript)
└── README_simple_calculator.md   # Project documentation
```

## Requirements Implemented

* **Two Numeric Input Fields:** Accessible `<input type="number" step="any">` fields with `<label>` elements for entering integers, decimals, and negative numbers, plus a quick **Swap (`⇄`)** button.
* **Four Operation Buttons:** Clearly labeled buttons for **Add (`+`)**, **Subtract (`−`)**, **Multiply (`×`)**, and **Divide (`÷`)**, alongside a **Reset (`↺`)** control.
* **Separate JavaScript Functions:** Implements four standalone functions:
  * `add(a, b)`
  * `subtract(a, b)`
  * `multiply(a, b)`
  * `divide(a, b)`
* **Conditional Statements & Division-by-Zero Guard:** Uses `if / else` checks to validate empty/invalid inputs and safely block division by zero (`b === 0`) with a clear inline error banner instead of `alert()`.
* **Event Handling with `addEventListener()`:** All operation buttons, swap, reset, clear history, and keyboard (`Escape`) interactions are attached using `addEventListener()`.
* **Dynamic DOM Output:** Updates the live result readout panel (`aria-live="polite"`) with formatted results (handling floating-point precision cleanly) and dynamically appends entries to the **Recent Calculations** panel using `document.createElement()`.

## How to Run

1. Save `simple_calculator.html` on your computer.
2. Double-click the file or open it in any modern web browser (Chrome, Firefox, Safari, or Edge).
3. Enter two numbers and click any operation button to view the calculated result and history log.

## Author

* **Name:** Priya Rani
* **GitHub:** <https://github.com/priyarani49>