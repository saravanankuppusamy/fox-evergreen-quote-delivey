When you assemble the partials, look for `<!-- CONFIG: add bootstrap class here: <class-name> -->` comments. Replace each one's parent element's `class=""` with the listed class. The exact mapping:

| Partial | Element | Class to add |
|---|---|---|
| `header.html` | `<nav>` | `navbar navbar-expand-lg navbar-dark bg-success` |
| `hero.html` | hero `<section>` | `py-5 text-center text-white bg-success` |
| `quote-form.html` | form container `<section>` | `container py-4` |
| `quote-form.html` | `<form>` | `row g-3` |
| `testimonials.html` | `<section>` | `container py-5` |
| `testimonials.html` | testimonial row | `row g-4` |
| `footer.html` | `<footer>` | `py-3 text-center bg-dark text-light` |

To pick up Bootstrap, the skeleton already includes the Bootstrap 5 CDN `<link>` in `<head>`.