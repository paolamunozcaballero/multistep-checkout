# Nexus — Book Checkout (Multi-step Form)

A **3-step checkout form** for the Nexus website (a multifunctional space with **coworking, bookstore and café**).  
This component focuses on **UX clarity**, **smooth UI feedback**, and **client-side validation**, built with a responsive **CSS Grid layout system** and **Vanilla JavaScript**.

---

## What’s included
- **Stepper navigation (1–3)** with progress states:
  - `is-active` (current step)
  - `is-done` (completed steps)
- **Accordion-based steps** (expand/collapse) synced with the stepper
- **3-step checkout flow**
  1) Personal details + book selection  
  2) Shipping details + shipping method  
  3) Payment details + terms acceptance
- **Validation logic per step** (users can’t continue until the current step is valid)
- **Inline error messages** + field highlighting (`is-error`)
- **Micro-animations** for feedback:
  - Step pulse animation (`@keyframes pulse`)
  - Error shake animation (`@keyframes shake`)
- **Responsive layout** using a **CSS Grid system** (`.main-grid` + form grid)

---

## UX decisions (why it’s designed this way)
- **Progressive disclosure:** each step shows only the information needed at that moment, reducing cognitive load.
- **Fast error recovery:** inline errors appear near the field, and the first invalid field is focused automatically.
- **Clear sense of progress:** stepper states reinforce confidence and reduce uncertainty in checkout moments.
- **Consistent feedback:** hover/focus styles + subtle animations improve clarity without overwhelming the UI.

---

## How validation works (based on your JS)
Forms use `novalidate` and validation is handled via JavaScript:

- Required fields are checked with `checkValidity()` and empty-string checks.
- Custom messages are displayed per input type:
  - `SELECT` → “Selecciona una opción”
  - `number` (quantity) → “Indica una cantidad válida”
  - checkbox (terms) → “Debes aceptar los términos”
- Radio group validation (shipping method) ensures one option is selected.
- On **Continue**, the current step is validated; if it passes, it opens the next step.

**Key functions:**
- `abrirPaso(step)` → opens the accordion panel + updates stepper
- `pintarStepper(step)` → updates `is-active` / `is-done`
- `validar(panel)` → validates inputs inside the current panel
- `ponerError()` / `quitarError()` → toggles `.is-error` + `.hidden` error text

---

## Layout & styling (CSS Grid)
- Global page layout uses `.main-grid` (multi-column grid with responsive constraints).
- Each form step uses a **2-column grid**:
  - `.formulario { grid-template-columns: repeat(2, 1fr); }`
  - `.col-2` spans full width for larger fields/actions.
- UI uses CSS custom properties (`:root`) for consistent tokens (colors, radius, shadow, font).

---

## File structure (as used in this project)
```txt
.
├─ checkout.html (or index.html)
├─ CSS/
│  └─ style.css
├─ js/
│  └─ style.js
└─ img/
   └─ brand_img/
      └─ nexus_black.svg
