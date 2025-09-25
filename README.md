### Stock Expense Tracker

A simple, single-page tool to calculate and track a small stock portfolio. Enter quantities and prices for two stocks and get instant totals: individual stock values, total units, and overall portfolio value.

---

### Features
- **Instant calculations**: Computes value per stock, total number of stocks, and total portfolio value.
- **Clean UI**: Minimal, responsive layout; works in modern browsers.
- **Zero dependencies**: Pure HTML, CSS, and vanilla JavaScript in a single file.

---

### Tech Stack
- **HTML5** for structure
- **CSS3** for styling
- **JavaScript (ES5/ES6)** for logic

---

### Getting Started
The project is a single HTML file. No build step or installation is required.

1) Clone or download the repository.
2) Open the HTML file in your browser:

```bash
# Windows
start "" "F:\\Vedant\\Vedant\\Engineering\\Infinitech\\CODES\\Projects\\JS\\Stock Expense Tracker\\stock_expense_tracker.html"

# macOS
open "stock_expense_tracker.html"

# Linux
xdg-open "stock_expense_tracker.html"
```

Alternatively, double-click `stock_expense_tracker.html` in your file explorer.

---

### Usage
1) In the "Number of Stocks" fields, enter the quantities for Stock 1 and Stock 2.
2) In the "Price per Stock" fields, enter the price for each stock.
3) Click "Calculate Portfolio" to display:
   - Value of Stock 1
   - Value of Stock 2
   - Total Number of Stocks
   - Total Portfolio Value

Input fields accept numeric values. Empty fields are treated as zero.

---

### Project Structure
```
Stock Expense Tracker/
├─ README.md
└─ stock_expense_tracker.html
```

- `stock_expense_tracker.html`: Contains markup, styles (in a `<style>` block), and the calculation logic (in a `<script>` block).

---

### Code Overview
- **UI elements**: Two rows of inputs for quantities and prices, plus a calculate button.
- **Core function**: `calculate()` reads the four inputs, computes totals, and renders a summary into the `.result` element using a template string.
- **Styling**: Modern, card-like layout with a blue accent color and subtle shadows.

---

### Customization
- **Add more stocks**: Duplicate an input row in the HTML and extend the `calculate()` function to read the additional inputs and include them in the sums.
- **Currency formatting**: Wrap calculated numbers with `toLocaleString()` or a formatter before inserting into the DOM, e.g. `total_price.toLocaleString(undefined, { style: 'currency', currency: 'USD' })`.
- **Validation**: Add checks for negative or invalid numbers and show inline messages near inputs.
- **Styling tweaks**: Adjust colors, spacing, and typography inside the `<style>` section.

---

### Accessibility Notes
- Labels are associated with inputs via `for`/`id` attributes.
- Consider adding `aria-live="polite"` to the result container if you want screen readers to announce updates automatically.

---

### Limitations
- Currently supports two stocks by default.
- Calculations assume simple multiplication and addition without fees, taxes, or currency conversion.

---

### Roadmap Ideas
- Support an arbitrary number of stocks with dynamic rows.
- Persist inputs using Local Storage.
- Add currency selection and formatting.
- Export results to CSV.

---

### Contributing
For small changes, open an issue describing the update and submit a pull request. Keep the single-file approach unless there is a clear benefit to refactoring into separate files.

---

### License
This project is licensed under the MIT License. You are free to use, modify, and distribute it under the terms of that license.


