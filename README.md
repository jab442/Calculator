# Scientific Calculator

A fully-featured scientific calculator built with HTML, CSS, and JavaScript. This single-file web application provides a modern, responsive interface for performing basic and advanced mathematical calculations.

## Features

### Basic Operations
- Addition, subtraction, multiplication, and division
- Decimal number support
- Parentheses for complex expressions
- Backspace and clear functions

### Scientific Functions
- **Trigonometric**: sin, cos, tan, asin, acos, atan
- **Logarithmic**: log (base 10), ln (natural log)
- **Exponential**: e^x, x^y (power)
- **Other**: square root (√), absolute value (|x|)
- **Constants**: π (pi), e (Euler's number)

### Angle Mode
- Toggle between **DEG** (degrees) and **RAD** (radians) for trigonometric calculations

### Memory Functions
- **MC**: Memory Clear
- **MR**: Memory Recall
- **M+**: Add to memory
- **M-**: Subtract from memory

## Usage

Simply open `calculator.html` in any modern web browser. No installation or build process required.

```bash
# Open directly in your default browser
open calculator.html

# Or serve locally
python -m http.server 8000
# Then visit http://localhost:8000/calculator.html
```

## Design

- Modern, dark-themed interface
- Responsive design that works on desktop and mobile devices
- Color-coded buttons for easy identification:
  - **Orange**: Operators (+, −, ×, ÷)
  - **Blue**: Scientific functions
  - **Purple**: Mode toggle
  - **Yellow/Amber**: Memory functions
  - **Red**: Clear
  - **Green**: Equals

## Browser Compatibility

Works in all modern browsers including:
- Chrome
- Firefox
- Safari
- Edge

## License

This project is licensed under the BSD 3-Clause License. See the [LICENSE](LICENSE) file for details.
