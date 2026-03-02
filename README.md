# GrowthCo Website

A complete multi-page website for a growth investment company, featuring modern design and responsive layout.

## 🎨 Brand Identity

**GrowthCo** - A placeholder brand for a growth investment partner focused on B2B SaaS and service businesses.

### Color Palette
- **Primary Orange**: `#e8500a`
- **Light Orange**: `#f5874d`
- **Ink (Dark)**: `#0e1117`
- **Cream (Background)**: `#f5f2ec`
- **White**: `#ffffff`
- **Muted Gray**: `#6b6b6b`
- **Border**: `#dcd9d2`

### Typography
- **Headings**: Fraunces (serif)
- **Body**: DM Sans (sans-serif)

## 📁 File Structure

```
.
├── index.html          # Homepage (English)
├── index-fi.html       # Homepage (Finnish)
├── about.html          # About/Why Us page (English)
├── about-fi.html       # About/Why Us page (Finnish)
├── portfolio.html      # Portfolio companies (English)
├── portfolio-fi.html   # Portfolio companies (Finnish)
├── contact.html        # Contact form (English)
├── contact-fi.html     # Contact form (Finnish)
├── styles.css          # Global stylesheet
└── README.md          # This file
```

## 🌍 Localization

The website is fully bilingual with English and Finnish versions:

- **English**: `index.html`, `about.html`, `portfolio.html`, `contact.html`
- **Finnish**: `index-fi.html`, `about-fi.html`, `portfolio-fi.html`, `contact-fi.html`

Language switcher is available in the navigation menu on all pages. The switcher maintains context by linking to the corresponding page in the other language.

## 📄 Pages Overview

### 1. Homepage (`index.html`)
- Hero section with value proposition
- Key statistics and metrics
- Three pillars of partnership (Lead, Develop, Grow)
- Portfolio preview
- Call-to-action

### 2. About Page (`about.html`)
- Detailed company overview
- Team profiles
- Tools and methodologies
- Success stories
- The GrowthCo Way (operating principles)

### 3. Portfolio Page (`portfolio.html`)
- Portfolio overview statistics
- 6 portfolio company profiles
- Investment criteria
- Partnership testimonial

### 4. Contact Page (`contact.html`)
- Contact form
- Company contact information
- Process overview
- Business hours and location

## 🎯 Key Features

- **Responsive Design**: Mobile-first approach with breakpoints at 768px
- **Smooth Animations**: Fade-in effects on scroll using Intersection Observer
- **Consistent Navigation**: Fixed header with smooth scroll anchors
- **Professional Layout**: Grid-based layouts with consistent spacing
- **Accessibility**: Semantic HTML and proper contrast ratios

## 🚀 Getting Started

1. Open `index.html` in a web browser
2. Navigate between pages using the top navigation
3. All pages are standalone HTML files with shared CSS

## 🎨 Customization

### Changing Brand Name
Replace "GrowthCo" throughout all HTML files with your brand name.

### Updating Colors
Edit CSS variables in `styles.css`:
```css
:root {
  --ink: #0e1117;
  --cream: #f5f2ec;
  --orange: #e8500a;
  --orange-light: #f5874d;
  --muted: #6b6b6b;
  --border: #dcd9d2;
  --white: #ffffff;
}
```

### Modifying Content
- **Team Members**: Edit the team grid in `about.html`
- **Portfolio Companies**: Update company cards in `portfolio.html`
- **Statistics**: Modify stat boxes throughout pages
- **Contact Info**: Update contact details in `contact.html`

## 📱 Responsive Breakpoints

- **Desktop**: > 768px (full layout)
- **Mobile**: ≤ 768px (stacked layout)

## 🔧 Technical Details

- **No JavaScript Framework**: Vanilla JavaScript for animations
- **No Build Process**: Pure HTML/CSS/JS
- **External Dependencies**: Google Fonts only
- **Browser Support**: Modern browsers (Chrome, Firefox, Safari, Edge)

## 📝 Content Guidelines

All content has been created as generic placeholder text inspired by investment company best practices. Replace with your actual:
- Company information
- Team profiles
- Portfolio companies
- Contact details
- Testimonials

## 🎭 Design Inspiration

The design follows modern B2B SaaS website patterns with:
- Clean, professional aesthetic
- Strong typography hierarchy
- Strategic use of whitespace
- Subtle animations and interactions
- Clear call-to-action placement

## 📄 License

This is a template website. All brand names, company names, and specific content should be replaced with your own information.

---

**Note**: This website uses "GrowthCo" as a placeholder brand name. All company names (Alpha, Beta, Gamma, etc.) and team member names are fictional placeholders.
