# Frontend Mentor - Testimonials Grid Section

This is my fourth project built using **Tailwind CSS**. It is a modern, responsive testimonials grid section designed to
showcase user reviews dynamically across different screen sizes.

## 🚀 The Challenge

The goal of this project was to replicate a complex grid layout from a design brief, ensuring flawless responsiveness
from mobile devices up to large desktop screens.

### Key Learnings & Focus Areas:

* **Tailwind CSS Grid:** Implementing an asymmetric grid layout using utility classes like `grid-cols-4`, `col-span-2`,
  `row-span-2`, and explicit grid positioning (`lg:col-start-4`, `lg:row-start-1`).
* **Responsive Web Design (RWD):** Smoothly transitioning layouts from a single-column stack on mobile (`grid gap-6`) to
  a multi-column layout on medium screens (`md:grid-cols-2`), and finally the full complex layout on desktop (`lg`).
* **Typography & Component Styling:** Using opacity utilities (`opacity-50`, `opacity-70`) to create a clear visual
  hierarchy and utilizing absolute positioning (`absolute top-4 right-8`) for decorative layout elements like the quote
  icon.
* **Content Control:** Leveraging Tailwind's line-clamping utilities (`md:line-clamp-5`) to keep text lengths uniform
  and tidy across standard card dimensions.

---

## 🛠️ Built With

* **HTML5** - Semantic markup structure.
* **Tailwind CSS** - A utility-first CSS framework for rapid UI development.
* **Google Fonts** - *Alata* and *Barlow Semi Condensed* for clean typography.

---

## 📂 Project Structure

```text
├── index.html          # Main HTML document with Tailwind utility classes
├── css/
│   └── style.css       # Custom styles / Tailwind entry point
└── images/             # Profile pictures and SVG assets

```
