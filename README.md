# Krabs Engineering™ — Website

A static, responsive 4-page site: **Home, About, Projects, Contact**.

## Structure
```
index.html       Home
about.html       About
projects.html    Projects
contact.html     Contact
css/style.css    All styling (design tokens at the top)
js/main.js       Nav toggle, scroll reveals, contact form handling
assets/logo.jpg  Brand mark (used as favicon, header, hero, footer)
```

## Running it
No build step needed — open `index.html` in a browser, or serve the folder:
```
npx serve .
```

## Notes
- The contact form is front-end only. To make it functional, replace the
  submit handler in `js/main.js` with a call to your backend, or a form
  service (Formspree, Netlify Forms, etc.), and swap the placeholder map
  embed URL in `contact.html` for your real office location.
- Colors, type and spacing tokens live at the top of `css/style.css` —
  change them there to re-theme the whole site.
- Fonts (Space Grotesk, Inter, JetBrains Mono) load from Google Fonts;
  swap the `<link>` tags in each page's `<head>` if you need to self-host.
