# Plan — Roshan Rooftop Solar one-page site

## 1. Overview
- **Company:** Roshan Rooftop Solar (fictional), Karachi, Pakistan
- **What it does:** designs and installs rooftop solar systems and battery backup, offers net-metering support, maintenance and cleaning
- **Audience:** Karachi homeowners and small business owners (shops, clinics, small factories) dealing with load-shedding and high electricity bills
- **Goal:** get visitors to email the company
- **Single contact method:** `mailto:hello@roshansolar.example.com`
- **Files:** `index.html` and `style.css` only. A small inline `<script>` in `index.html` toggles the mobile menu, and nothing else uses JavaScript.
- **Content rules:** no invented numbers, statistics, prices, payback periods, warranty years, testimonials, clients or awards. No phone, WhatsApp, address or map.

## 2. Page sections (in order)
1. Header (sticky)
2. Hero
3. Problem / benefit strip
4. Services
5. How it works
6. Why us
7. FAQ
8. Contact
9. Footer

## 3. Exact text per section

### 3.1 Header
- Logo text: **Roshan Solar** (with a small sun mark drawn in CSS: an amber circle)
- Nav links: Why Solar (`#why-solar`) · Services (`#services`) · How It Works (`#how-it-works`) · Why Us (`#why-us`) · FAQ (`#faq`) · Contact (`#contact`)
- Header button: **Email Us** → `mailto:hello@roshansolar.example.com?subject=Rooftop%20solar%20enquiry`
- Mobile menu button label (for screen readers): "Open menu" / "Close menu"

### 3.2 Hero (`#top`)
- Eyebrow: **Rooftop solar for Karachi homes and businesses**
- Headline (H1): **Keep the lights on. Bring the bills down.**
- Subheading: "Roshan Rooftop Solar designs and installs solar systems for Karachi rooftops, from family homes to shops, clinics and small factories, so you depend less on the grid and more on the sun."
- Primary button: **Email us about your rooftop** → mailto (same subject as the header button)
- Secondary link button: **See how it works** → `#how-it-works`

### 3.3 Problem / benefit strip (`#why-solar`)
- Heading (H2): **Why Karachi is switching to solar**
- Card 1: **Power through load-shedding.** "Pair your panels with battery backup so lights, fans and essentials keep running when the grid goes down."
- Card 2: **Lower monthly bills.** "Generate your own electricity during the day and buy less from the grid."
- Card 3: **Put the sunshine to work.** "Karachi gets strong sunlight for much of the year. Your roof can turn it into power instead of just heat."

### 3.4 Services (`#services`)
- Heading (H2): **What we do**
- Intro: "Everything you need to go solar, handled by one team."
- **Home Solar Systems:** "Rooftop systems sized for your household's daily use, designed around your roof's space and direction."
- **Business Solar Systems:** "Solar for shops, clinics, offices and small factories that want lower running costs and fewer interruptions."
- **Battery Backup:** "Store solar power for evenings and outages, so your essentials stay on during load-shedding."
- **Net-Metering Support:** "We help you prepare and submit the paperwork to connect your system to the grid and get credit for extra power."
- **Maintenance & Cleaning:** "Dust and sea air reduce output. We offer cleaning and check-up visits to keep your system performing well."

### 3.5 How it works (`#how-it-works`)
- Heading (H2): **How it works**
- Step 1: **Email us.** "Tell us your area, property type and what your electricity bills usually look like."
- Step 2: **Rooftop visit.** "We visit to check your roof, shading and electrical setup."
- Step 3: **Design & written quote.** "You get a system design and a clear written quote, with no pressure to decide on the spot."
- Step 4: **Installation.** "Our team installs your panels, inverter and any batteries, then tests everything."
- Step 5: **Net-metering & handover.** "We help with net-metering paperwork and show you how to monitor your system."

### 3.6 Why us (`#why-us`)
- Heading (H2): **Why Roshan Solar**
- **Built for Karachi conditions:** "We plan for heat, dust and coastal air when choosing equipment and mounting."
- **Clear, written quotes:** "You see exactly what's included before you agree to anything."
- **Warranty terms in writing:** "Equipment and workmanship warranty terms are explained in your quote, so you know what's covered."
- **Paperwork handled:** "We guide you through net-metering applications from start to finish."
- **Support after installation:** "Questions after handover? Email us and we'll help."

### 3.7 FAQ (`#faq`)
Built with native `<details>`/`<summary>` (no JS).
- Heading (H2): **Frequently asked questions**
- **How much does a solar system cost?** "It depends on your roof, how much electricity you use, and whether you want batteries. After a rooftop visit we send a written quote. Email us to get started."
- **Will solar work during load-shedding?** "A grid-tied system switches off during an outage for safety. To keep power on during load-shedding you need a hybrid system with battery backup. We'll explain which suits you."
- **What is net metering?** "Net metering lets you send extra solar electricity to the grid and receive credit for it on your bill. We help with the application."
- **How long does installation take?** "It depends on the size of the system and your roof. Your quote will include an expected timeline."
- **What about Karachi's dust?** "Dust reduces how much power panels produce, so regular cleaning matters. We offer cleaning and maintenance visits."
- **I rent my home or shop. Can I still go solar?** "You'll need the property owner's permission. Email us and we can talk through your options."

### 3.8 Contact (`#contact`)
- Heading (H2): **Let's talk about your rooftop**
- Text: "Send us an email with your area, property type (home or business) and a rough idea of your monthly electricity bill. We'll reply to arrange a rooftop visit."
- Button: **Email hello@roshansolar.example.com** → mailto with subject "Rooftop solar enquiry"
- Small note under the button: "We reply by email."
- Contact form (added in feature sprint): Name, Email, Message fields.
  Button: "Send email". Opens the visitor's email app via mailto.
  No phone field, no backend. Keep the existing email button below it.

### 3.9 Footer
- Line 1: **Roshan Rooftop Solar** · Karachi, Pakistan
- Line 2: Email: hello@roshansolar.example.com (mailto link)
- Line 3: © 2026 Roshan Rooftop Solar
- Line 4 (small, muted): "Roshan Rooftop Solar is a fictional company created for a learning project."
- "Back to top" link → `#top`

## 4. Colours
| Role | Name | Hex |
|---|---|---|
| Primary dark (header, footer, headings) | Deep Navy | `#0F2A3D` |
| Accent (buttons, sun mark, highlights) | Solar Amber | `#F5A623` |
| Accent hover | Burnt Amber | `#D98E0F` |
| Page background | Warm Sand | `#FFF8EE` |
| Card / alt section background | White | `#FFFFFF` |
| Body text | Charcoal | `#1E2A33` |
| Muted text | Slate Grey | `#5B6B76` |
| Borders / dividers | Sand Line | `#E8DCC8` |
| Text on navy | Off-white | `#F7F3EC` |

Contrast rule: amber buttons use **Deep Navy text** (`#0F2A3D`), never white. On navy backgrounds, use off-white text and amber links.

## 5. Fonts
- **Headings:** Poppins (600, 700), via Google Fonts
- **Body:** Inter (400, 500), via Google Fonts
- Fallback stack: `system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`
- Sizes: H1 `clamp(2rem, 5vw, 3.25rem)`, H2 `clamp(1.5rem, 3.5vw, 2.25rem)`, body `1rem`/`1.125rem`, line-height 1.6

## 6. Style
- **Feel:** warm, clean, trustworthy and sunny. Lots of whitespace, no stock-photo clutter.
- **Layout:** single column on mobile, grids on wider screens (3 columns for benefits, 3 or 2 columns for services and why-us). Content max-width `1120px`, centred. Section padding about `80px` desktop / `56px` mobile. Main breakpoint `768px`.
- **Alternating section backgrounds:** Warm Sand and White, to separate sections.
- **Cards:** white, `12px` border radius, 1px Sand Line border, soft shadow `0 4px 16px rgba(15,42,61,0.06)`, and a slight lift on hover.
- **Buttons:** pill shape (`999px` radius), amber fill with navy text. The secondary button is an outline (navy border, transparent fill).
- **How it works:** numbered amber circles connected by a thin line (vertical on mobile, horizontal on desktop).
- **Hero:** navy background with a soft amber radial glow in one corner (a CSS gradient, no images) and off-white text.
- **Icons:** simple inline SVG or CSS shapes only. No external image files needed.
- **Header:** sticky with a navy background. On mobile, the nav collapses behind a hamburger button that a small inline script toggles. The script updates `aria-expanded` and closes the menu when a link is clicked.
- **Accessibility:** semantic landmarks (`header`, `nav`, `main`, `section`, `footer`), visible focus outlines in amber, smooth scroll turned off under `prefers-reduced-motion`, one H1 per page.

## 7. Files
- `index.html`: all content and markup, the Google Fonts link, and the inline mobile-menu script
- `style.css`: all styling, with CSS variables for the colours and fonts above

## 8. Verification (once built)
- Open `index.html` in a browser at about 375px, 768px and 1280px wide.
- Every nav link scrolls to its section, and the mobile menu opens, closes, and closes again after a link is clicked.
- Every "Email" button opens the mail client addressed to hello@roshansolar.example.com with the subject "Rooftop solar enquiry".
- FAQ items expand and collapse.
- Read through the page: no numbers, prices, testimonials, phone, WhatsApp, address or map appear.
