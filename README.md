# Institute of Digital Risk (IDR) - Homepage Project

This project is a high-performance, responsive single-page website for the **Institute of Digital Risk (IDR)**. It was built using vanilla HTML5, CSS3, and JavaScript, following a "Neo-Tech" design aesthetic.

## 🎨 Design Note (Mandatory Submission)
> "The brand identity utilizes a rigid, geometric structure to symbolize the resilience and secure environments required in digital risk management. I chose a primary palette of **Electric Orange, Black, and White** to represent the intersection of high-energy innovation and industry authority. The use of sharp-edged cards and a linear deployment pipeline mirrors the 'cube' concept, suggesting that IDR provides a solid, multi-dimensional foundation for the future of cyber and AI risk."

---

## 🛠 Technical Architecture & Patterns

### 1. HTML5 (Structure)
- **Semantic Tags:** I used `<header>`, `<main>`, `<section>`, and `<footer>` to ensure the site is accessible and SEO-friendly.
- **Sectioning:** The page is divided into five mandatory areas (Hero, About, Services, Community, and Contact) to provide a logical user flow from "Introduction" to "Action."

### 2. CSS3 (Layout & Design)
- **Glassmorphism:** The navigation bar uses `backdrop-filter: blur()` and semi-transparent backgrounds. This creates a modern, premium "tech" feel where content stays visible but readable as the user scrolls.
- **Flexbox & Grid:** - **CSS Grid** was used for the "About" and "Services" sections to handle complex multi-column layouts that stack perfectly on mobile.
    - **Flexbox** was used for the "Pipeline" and Navigation to align elements precisely along a single axis.
- **Micro-Interactions:** I implemented `transition` properties on all buttons and cards. The `.card:hover` effect uses a `translateY` transform to provide tactile feedback to the user.
- **Responsive Design:** Using `clamp()` for typography and Media Queries (@media) ensures the site is fully functional on devices ranging from mobile phones to ultra-wide monitors.

### 3. JavaScript (Interactivity)
- **Intersection Observer API:** Instead of simple scroll listeners, I used the `Intersection Observer` to trigger "Reveal" animations. This is more performance-efficient and ensures elements fade in gracefully as they enter the viewport.
- **Sticky Header Logic:** A scroll event listener dynamically adjusts the padding and opacity of the header to maximize screen real estate as the user explores the page.
- **Form Validation:** Basic JavaScript prevents the default form submission to provide an instant "Success" message, simulating a real-world user experience.

---

## 🚀 Key Features
- **Visual Pipeline:** A custom-coded "Train-Hire-Innovate-Deploy" flow representing the IDR business model.
- **Neo-Tech Aesthetic:** Dark-mode dominant theme with high-contrast orange accents.
- **No Frameworks:** Built entirely without Bootstrap or Tailwind to demonstrate deep knowledge of CSS fundamentals.