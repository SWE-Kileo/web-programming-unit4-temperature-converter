# Temperature Converter: Variables, Control Structures, Functions, and Event Listeners

Week 4 assignment for **CS 2205: Web Programming** at the University of the People.

A web-based converter between Celsius and Fahrenheit. The visitor types a temperature, chooses a direction, and presses **Convert**. The page shows the result, or an error message when the entry cannot be converted.

**Live demo:** https://swe-kileo.github.io/web-programming-unit4-temperature-converter/ *(after enabling GitHub Pages, see below)*

## Features

- Two conversions: Celsius to Fahrenheit and Fahrenheit to Celsius
- Formulas: `F = (9/5) × C + 32` and `C = (5/9) × (F − 32)`
- Results rounded to two decimals (a tiny negative result is shown as `0.00`, not `-0.00`)
- Input validation with clear messages for:
  - an empty entry
  - non-numeric text (a regular expression accepts values like `36`, `-4.5`, `+0.5`, `.5`)
  - numbers too large to handle
  - temperatures below absolute zero (-273.15 °C or -459.67 °F)
- Separate display areas for results and errors, so the two never show together
- Press **Enter** in the text box to convert, and changing the direction clears the old message
- The input is `type="text"` on purpose so the script, not the browser, performs the numeric check
- Accessible: hidden labels, `role="status"` and `role="alert"` message areas

## Concepts practiced

| Concept | Where it appears |
|---|---|
| Variables and data types | constants for absolute zero, a regex, string-to-number conversion |
| Control structures | `if / else if / else` in validation and in picking the formula |
| Functions | `convertCelsiusToFahrenheit`, `convertFahrenheitToCelsius`, `validateTemperatureInput`, `handleConvert` |
| Event listeners | `click` on Convert, `keydown` for Enter, `change` on the drop-down |

## Technologies

HTML5, CSS3, and vanilla JavaScript in a single file. No libraries or build step.

## Run it

1. Clone the repo:
   ```bash
   git clone https://github.com/SWE-Kileo/web-programming-unit4-temperature-converter.git
   ```
2. Open `index.html` in any modern browser.

## Project structure

```
.
├── index.html   # markup, styles, and script
├── .gitignore
└── README.md
```

## Author

Innocent Exaud Kileo, Computer Science, University of the People

## Publish with GitHub Pages (optional)

In the repository, go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save. The live demo link above will work after a minute or two.
