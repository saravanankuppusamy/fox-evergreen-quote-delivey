# Evergreen Insurance Web Page — Step-by-Step Learning Guide

## 1. Project goal

This project teaches how to assemble a complete responsive web page from smaller reusable HTML fragments called **partials**. You will combine semantic HTML, Bootstrap classes, custom CSS, and JavaScript to create an insurance quote page.

By completing the exercise, a learner practices:

- Reading a project folder and understanding file responsibilities.
- Building a valid HTML5 document.
- Combining partial HTML files into one `index.html` page.
- Applying Bootstrap layout and utility classes.
- Linking an external CSS file and JavaScript file.
- Reading values from an HTML form.
- Validating user input.
- Calling a JavaScript function and displaying its result.
- Testing a responsive page in a browser.

## 2. Final project structure

```text
Fox_FSE_LeadersProject1/
├── index.html                 # Complete page students run in the browser
├── LEARNING-GUIDE.md          # Detailed instructions
├── Readme.txt                 # Original Bootstrap class mapping
├── css/
│   └── theme.css              # Evergreen colors and component styles
├── js/
│   └── quote-calc.js          # Premium calculation function
└── html-partials/
    ├── index-skeleton.html    # Starting HTML document
    ├── header.html            # Navigation fragment
    ├── hero.html              # Hero/banner fragment
    ├── quote-form.html        # Quote form fragment
    ├── testimonials.html      # Testimonial cards fragment
    └── footer.html            # Footer fragment
```

## 3. Understand the role of each technology

### HTML

HTML supplies the page structure and meaning. Examples include `<header>`, `<nav>`, `<main>`, `<section>`, `<form>`, and `<footer>`.

### Bootstrap

Bootstrap supplies ready-made responsive classes. For example:

- `container` centers content and controls its maximum width.
- `row` creates a Bootstrap grid row.
- `col-md-6` uses half the row on medium and larger screens.
- `navbar-expand-lg` collapses navigation below the large breakpoint.
- `py-5` adds vertical padding.
- `text-center` centers text.
- `card` creates a card component.

### Custom CSS

`css/theme.css` changes Bootstrap's default green and adds project-specific styles such as the hero gradient and premium result box.

### JavaScript

`js/quote-calc.js` contains the reusable business calculation. The inline script in `index.html` connects that function to the form and the displayed result.

## 4. Step 1 — Open the skeleton

Open `html-partials/index-skeleton.html`.

Notice the major sections:

1. `<!DOCTYPE html>` declares HTML5.
2. `<html lang="en">` identifies the page language.
3. `<head>` contains metadata, the title, Bootstrap, and the custom stylesheet.
4. `<body>` contains placeholders such as `<!-- INSERT: header -->`.
5. Script elements appear near the end of `<body>` so the HTML loads before JavaScript runs.

Copy the skeleton to the project root and name the copy `index.html`.

## 5. Step 2 — Assemble the header

Open `html-partials/header.html` and copy its contents into the header placeholder.

The original partial contains a configuration comment. Change the navigation element from:

```html
<nav class="">
```

to:

```html
<nav class="navbar navbar-expand-lg navbar-dark bg-success">
```

What the classes do:

- `navbar` activates Bootstrap navigation styling.
- `navbar-expand-lg` displays the menu horizontally on large screens and collapses it on smaller screens.
- `navbar-dark` makes navigation text suitable for a dark background.
- `bg-success` applies the project's green background.

The menu button and Bootstrap bundle work together to show and hide the links on small screens.

## 6. Step 3 — Assemble the hero section

Copy `html-partials/hero.html` into the hero placeholder.

Apply these classes to the section:

```html
<section class="hero py-5 text-center text-white bg-success">
```

Class responsibilities:

- `hero` connects to the gradient rule in `theme.css`.
- `py-5` adds space above and below the content.
- `text-center` centers the heading and paragraph.
- `text-white` creates readable text on the green background.
- `bg-success` supplies a Bootstrap background and a fallback color.

The finished page also includes a **Start Your Quote** link. Its `href="#quote"` moves the browser to the form section whose `id` is `quote`.

## 7. Step 4 — Assemble the quote form

Copy `html-partials/quote-form.html` into the quote-form placeholder.

Update the outer section to use:

```html
<section id="quote" class="quote-form-section container py-4">
```

Update the form to use:

```html
<form id="quote-form" class="quote-form row g-3">
```

Why these classes matter:

- `container` aligns the form with other page content.
- `py-4` adds vertical spacing.
- `row` activates the Bootstrap grid.
- `g-3` adds gutters between form fields.
- `col-md-6` and `col-md-3` arrange fields in columns on medium and larger screens.
- On small screens, the columns automatically stack vertically.

### Form controls

The form includes:

- A required full-name text field.
- A five-digit ZIP Code field.
- A required coverage-type selection.
- A range control for coverage amount.
- Submit and reset buttons.

The final page adds `pattern="[0-9]{5}"` to the ZIP Code field. This asks the browser to accept exactly five digits.

### Accessibility improvements

The result box uses:

```html
role="status" aria-live="polite"
```

This allows assistive technology to announce a newly calculated premium without abruptly interrupting the user.

## 8. Step 5 — Assemble testimonials

Copy `html-partials/testimonials.html` into the testimonials placeholder.

Change the outer section to:

```html
<section id="testimonials" class="testimonials container py-5">
```

Change the inner testimonial wrapper to:

```html
<div class="testimonial-row row g-4">
```

Each card uses `col-md-4`, so three testimonials share one row on medium and larger screens. On smaller screens, each card occupies its own row.

`h-100` gives cards equal height within the row.

## 9. Step 6 — Assemble the footer

Copy `html-partials/footer.html` into the footer placeholder and apply:

```html
<footer id="contact" class="site-footer py-3 text-center bg-dark text-light">
```

The footer demonstrates Bootstrap utility classes for padding, alignment, background, and text color.

## 10. Step 7 — Link the custom theme

The skeleton already links the stylesheet:

```html
<link rel="stylesheet" href="css/theme.css" />
```

The path is relative to `index.html`:

1. Begin in the root folder where `index.html` is stored.
2. Enter the `css` folder.
3. Load `theme.css`.

Important rules in the stylesheet include:

- CSS custom properties under `:root` for reusable brand colors.
- Overrides for Bootstrap's `.bg-success` and `.btn-success` classes.
- A gradient background for `.hero`.
- A highlighted result panel for `.premium-box`.

## 11. Step 8 — Understand the premium calculator

Open `js/quote-calc.js`.

The `ratePerThousand` object stores a rate for each coverage type:

```javascript
var ratePerThousand = {
  auto: 1.2,
  home: 0.9,
  renters: 0.4,
};
```

The function receives a coverage type and coverage amount:

```javascript
function calculatePremium(coverageType, coverageAmount) {
  var rate = ratePerThousand[coverageType] || 1.0;
  var thousands = coverageAmount / 1000;
  return Math.round(rate * thousands);
}
```

Example for Auto coverage of $50,000:

1. Auto rate = `1.2`.
2. `$50,000 / 1,000 = 50`.
3. `1.2 × 50 = 60`.
4. Estimated monthly premium = `$60`.

The function is intentionally simple for teaching and is not an actual insurance rating model.

## 12. Step 9 — Load JavaScript in the correct order

Place the supplied JavaScript file before the page-wiring script:

```html
<script src="js/quote-calc.js"></script>
<script>
  // Event-listener and display code goes here.
</script>
```

Order matters because the second script calls `calculatePremium()`. That function must already exist.

## 13. Step 10 — Connect the range control

First, select the required HTML elements:

```javascript
const coverageAmount = document.getElementById("coverageAmount");
const coverageAmountDisplay = document.getElementById("coverageAmountDisplay");
```

Then create a function that formats the current amount:

```javascript
function updateCoverageDisplay() {
  coverageAmountDisplay.textContent = currencyFormatter.format(
    Number(coverageAmount.value)
  );
}
```

Listen for the `input` event:

```javascript
coverageAmount.addEventListener("input", updateCoverageDisplay);
```

The `input` event fires continuously as the slider moves, so the amount shown on the page updates immediately.

## 14. Step 11 — Process form submission

The form's submit listener performs these actions:

1. Stops the browser from reloading the page with `event.preventDefault()`.
2. Checks built-in HTML validation.
3. Reads the selected coverage type.
4. Converts the range value from text to a number.
5. Calls `calculatePremium()`.
6. Formats the result as U.S. currency.
7. Reveals the hidden premium box.

Core code:

```javascript
quoteForm.addEventListener("submit", function (event) {
  event.preventDefault();

  if (!quoteForm.checkValidity()) {
    quoteForm.reportValidity();
    return;
  }

  const coverageType = document.getElementById("coverageType").value;
  const amount = Number(coverageAmount.value);
  const premium = calculatePremium(coverageType, amount);

  premiumValue.textContent = currencyFormatter.format(premium);
  premiumBox.hidden = false;
});
```

## 15. Step 12 — Reset the form

The reset listener restores the default amount and hides the previous result:

```javascript
quoteForm.addEventListener("reset", function () {
  window.setTimeout(function () {
    updateCoverageDisplay();
    premiumBox.hidden = true;
    premiumValue.textContent = "$0";
  }, 0);
});
```

`setTimeout(..., 0)` lets the browser reset the form controls before the script reads their new values.

## 16. Step 13 — Run the project

### Simple method

Double-click `index.html` or open it from a browser.

### Recommended local-server method

Using Visual Studio Code:

1. Open the project folder.
2. Install the **Live Server** extension if needed.
3. Right-click `index.html`.
4. Select **Open with Live Server**.

Using Python, run this command from the project directory:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000` in a browser.

An internet connection is needed for Bootstrap because this project loads Bootstrap from a CDN.

## 17. Step 14 — Functional test cases

### Test 1: Default Auto quote

1. Enter a name.
2. Enter a valid five-digit ZIP Code.
3. Select Auto.
4. Leave coverage at $50,000.
5. Select **Calculate Premium**.
6. Expected result: `$60`.

### Test 2: Home quote

- Coverage: Home
- Amount: $100,000
- Calculation: `0.9 × 100`
- Expected result: `$90`.

### Test 3: Renters quote

- Coverage: Renters
- Amount: $30,000
- Calculation: `0.4 × 30`
- Expected result: `$12`.

### Test 4: Required fields

Submit the form without entering values. The browser should identify the first missing required field.

### Test 5: ZIP validation

Enter fewer than five digits or use letters. The form should not submit.

### Test 6: Reset

Calculate a result and then select **Reset**. The result box should disappear and the slider should return to $50,000.

### Test 7: Responsive layout

Use browser developer tools and test widths such as:

- 375 pixels for a phone.
- 768 pixels for a tablet.
- 1440 pixels for a desktop.

Confirm that the navigation collapses and the form/testimonial columns stack properly.

## 18. Common problems and solutions

### Bootstrap styles do not appear

Check the Bootstrap `<link>` and verify internet access. Also confirm it is inside `<head>`.

### Custom colors do not appear

Confirm that the path is exactly:

```html
<link rel="stylesheet" href="css/theme.css" />
```

### The calculator does not work

Open browser developer tools and inspect the Console. Confirm that:

- `js/quote-calc.js` exists.
- The script path is correct.
- It loads before the inline script.
- HTML element IDs match the JavaScript selectors.

### Mobile menu does not open

Confirm that the Bootstrap bundle is loaded near the end of `<body>` and that `data-bs-target="#navMain"` matches `id="navMain"`.

### Result remains hidden

Confirm that the submit listener includes:

```javascript
premiumBox.hidden = false;
```

## 19. Suggested student exercises

1. Add a fourth coverage type named Travel with a rate of `0.6`.
2. Add an email field and use HTML email validation.
3. Show the customer's name in the result message.
4. Add a second result for the estimated annual premium.
5. Disable the submit button until required fields are valid.
6. Move the inline page-wiring script into `js/app.js`.
7. Add a coverage information section using Bootstrap cards.
8. Add a light/dark theme toggle.
9. Save the last quote in `localStorage`.
10. Write unit tests for `calculatePremium()`.

## 20. Learning review questions

1. Why is a web page divided into partial files during development?
2. What is the difference between Bootstrap CSS and `theme.css`?
3. Why does `col-md-4` stack on a phone?
4. Why is `event.preventDefault()` needed in this demonstration?
5. Why must `quote-calc.js` load before the inline script?
6. What type does `coverageAmount.value` return?
7. What is the purpose of `Number()`?
8. What does the `hidden` attribute do?
9. How do `required` and `pattern` support validation?
10. Why is this calculator described as an illustrative estimate?

## 21. Completion checklist

- [ ] `index.html` includes all five partials.
- [ ] All configuration comments have been translated into Bootstrap classes.
- [ ] Bootstrap CSS and JavaScript are linked.
- [ ] `css/theme.css` is linked.
- [ ] `js/quote-calc.js` is linked before the form-wiring code.
- [ ] The coverage amount display updates as the slider moves.
- [ ] Valid form submission displays a premium.
- [ ] Invalid form input is rejected.
- [ ] Reset hides the previous result.
- [ ] The mobile navigation works.
- [ ] The page is readable on phone, tablet, and desktop widths.
