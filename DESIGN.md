---
name: Ismael Marin portfolio
colors:
  background: '#060b13'
  surface: '#0e141c'
  surface-container-lowest: '#090e17'
  surface-container: '#1a2029'
  on-surface: '#dee2ef'
  text-primary: '#ffffff'
  text-secondary: '#cbd5e1'
  text-muted: '#94a3b8'
  primary: '#4cd7f6'
  on-primary: '#003640'
  tertiary: '#ffb59d'
  border-low: rgba(255, 255, 255, 0.12)
typography:
  display-hero:
    fontFamily: DM Serif Display
    fontSize: clamp(2.5rem, 5.4vw, 4.75rem)
    lineHeight: '1.05'
    letterSpacing: -0.02em
  section-title:
    fontFamily: DM Serif Display
    fontSize: clamp(2rem, 4vw, 3rem)
    lineHeight: '1.1'
  entry-title:
    fontFamily: DM Serif Display
    fontSize: 1.5rem
    lineHeight: '1.25'
  body:
    fontFamily: DM Mono
    fontSize: 1rem
    lineHeight: '1.7'
  meta:
    fontFamily: DM Mono
    fontSize: 0.875rem
rounded:
  sm: 0.125rem
  md: 0.375rem
  lg: 0.5rem
spacing:
  container-max: 1100px
  section-gap: 6rem
---

## Purpose

The page has two equal goals: a hiring manager downloads the résumé, and a potential client books a call. Both actions appear side by side in the hero and again under "Work with me". Neither is styled as secondary.

## Style

A dark page that reads like a well-set document. DM Serif Display carries headings; DM Mono carries everything else. Structure comes from type size, one-pixel rules, and space.

## Colors

- **Background** is a flat navy. No gradients, glows, blur, or noise texture.
- **Primary (cyan)** marks things you can act on: links, the résumé button, focus rings, list markers.
- **Off-white** fills the call button, so the two main actions have the same weight in different colors.
- **Tertiary (peach)** appears only in the terminal.
- Body text uses `text-secondary` or `on-surface`. Use `text-muted` only for dates and short notes.

## Layout

- One centered column, 1100px wide at most.
- Experience, projects, and writing share one pattern, `.entries`: a label column on the left, text on the right, a rule between entries. It stacks into one column below 768px. The navigation bar switches to the menu button below 900px.
- Filled boxes are for the two "Work with me" options and the terminal. Don't put lists of projects in cards.
- Body text stays under 70 characters per line.

## Components

- **Buttons:** `.btn-resume` (cyan) and `.btn-call` (off-white) are always the same size. `.btn-ghost` is for the navigation bar.
- **Terminal:** types a short introduction, then accepts commands. With reduced motion on, it prints everything at once. Its `projects` and `skills` output must match the page.
- **Mobile menu:** hidden links stay out of the tab order, and Escape closes the menu.

## Motion

Color changes on hover and the menu slide. Nothing lifts, bounces, or glows. All motion stops under `prefers-reduced-motion`.

## Copy

Say what a thing does in plain words before naming it. Headings have no label above them. Numbers need a source: the PDF résumé for career figures, a dated RubyGems link for downloads.
