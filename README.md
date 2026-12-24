# 247QUALITYMEDS — Medicine Access & Patient Information Website

**"Clear Information. Better Understanding of Medicine Access."**

A responsive medicine information and access website built with HTML5, CSS3, and vanilla JavaScript. Designed to help patients, caregivers, and healthcare readers understand medicine availability, prescription requirements, patient-specific access enquiries, and applicable import processes in India.

The website combines an editorial-style layout with patient-focused content, medicine access guides, and clear navigation.

---

## 📸 Screenshot

![247QualityMeds Homepage Preview](screenshot.png)

## Live Pages

| Page | Description | File |
|---|---|---|
| Home | Featured medicine access guides, popular enquiries, latest articles, and newsletter | [index.html](index.html) |
| Article | Detailed medicine information, access guidance, dosage information, and related articles | [article.html](article.html) |
| Category | Medicine access articles organised by category | [category.html](category.html) |
| About Us | Information about 247QualityMeds, its purpose, approach, and patient enquiry process | [about-us.html](about-us.html) |
| Contact | Contact information and patient enquiry options | [contact.html](contact.html) |

---

## Design Language

247QualityMeds uses an editorial-inspired design adapted for medicine information and patient education.

Key design elements include:

- **Editorial-style navigation** for easy access to medicine guides and patient resources.
- **Featured medicine guides** highlighting relevant access and availability information.
- **Structured article layouts** that organise medicine information into readable sections.
- **Question-based headings** that reflect common patient and caregiver searches.
- **Clear typography** designed for readability across desktop and mobile devices.
- **Responsive article cards** for browsing medicine-related content.
- **Newsletter section** for patient-focused medicine access updates.
- **Consistent contact calls to action** for medicine-specific enquiries.

---

## Tech Stack

- **HTML5** — Semantic markup and accessible page structure.
- **CSS3** — Custom properties, responsive layouts, CSS Grid, Flexbox, and transitions.
- **Vanilla JavaScript** — Interactive navigation, search interface, animations, and form behaviour.
- **Google Fonts** — Lora for editorial headings and Roboto for body text.
- **Local image assets** — Medicine-related article images stored in `assets/img/`.

No JavaScript framework or build process is required.

---

## Getting Started

1. Download or clone the project folder.
2. Keep the `assets` directory alongside the HTML pages.
3. Open `index.html` in a modern web browser.
4. Update the content, images, and navigation links as required.

```bash
cd 247qualitymeds-website
open index.html
```

The website can be hosted on any standard static web hosting service.

---

## Customization

### Colors

Edit the CSS custom properties in `assets/css/style.css` to modify the website's visual identity.

```css
:root {
  --c-dark:   #111827;
  --c-blue:   #2563EB;
  --c-accent: #DC2626;
  --c-gray:   #F3F4F6;
  --c-white:  #FFFFFF;
}
```

### Typography

Update the Google Fonts import and the `--ff-heading` and `--ff-body` CSS variables to change the typography.

### Website Content

- Edit medicine descriptions and article content directly in the HTML files.
- Replace article images in `assets/img/`.
- Update navigation links when adding new pages.
- Update page titles and meta descriptions for individual pages.
- Keep medicine names, strengths, and medical information consistent with reliable product information.

### Brand and Contact Information

Update the website's branding, contact details, and enquiry links wherever required.

Website: https://247qualitymeds.com/

Contact: https://247qualitymeds.com/contact-us/

---

## Website Features

- Featured medicine access guides.
- Popular medicine enquiry sections.
- Latest medicine-related articles.
- Category-based article organisation.
- Responsive navigation and mobile menu.
- Search interface for medicine-related content.
- Newsletter subscription section.
- Article cards with related content.
- About Us and Contact pages.
- IntersectionObserver-based reveal animations.
- `prefers-reduced-motion` accessibility support.
- Semantic HTML and ARIA attributes.
- Dynamic date and year display.
- Responsive layouts for desktop, tablet, and mobile.

---

## File Structure

```text
247qualitymeds-website/
├── index.html
├── article.html
├── category.html
├── about-us.html
├── contact.html
├── README.md
└── assets/
    ├── css/
    │   └── style.css
    ├── js/
    │   └── main.js
    └── img/
        ├── logo.png
        ├── Naxitamab.png
        ├── lazertinib-lazcluz-availability-in-india.png
        ├── canakinumab-availability-in-india-read-blogs.png
        ├── ivonescimab-price-availability-in-india.png
        ├── sacituzumab-trimutican-price-availability-in-india.png
        ├── naxitamab-availability-in-india-read-blog.png
        ├── binimetinib-mektovi-price-availability-in-india.png
        └── iptacopan-price-availability-in-india.png
```

*The image filenames above are examples of assets used in the medicine access pages. Keep the actual filenames and folder paths consistent with your project.*

---

## Content Focus

The website publishes patient-focused information about:

- Oncology medicines and treatment-related information.
- Rare disease medicines.
- Medicine availability and access enquiries in India.
- Named Patient Program (NPP) and Named Patient Import (NPI) information.
- Prescription and medical documentation considerations.
- Medicine strengths, dosage forms, and storage information.
- Medicine pricing and cost enquiries.
- Applicable regulatory and import requirements.

---

## SEO and Content Strategy

The website is structured to make medicine information easier to discover through search engines and answer engines.

Content principles include:

- Question-based headings reflecting real patient searches.
- Descriptive page titles and meta descriptions.
- Clear medicine names, generic names, and strengths.
- Readable paragraphs and organised article sections.
- Internal links between relevant medicine guides.
- Descriptive image alternative text.
- Relevant structured data where appropriate.
- Accurate, useful, and regularly reviewed medical information.

### SEO Keywords

medicine access in India, medicine availability in India, oncology medicines, rare disease medicines, Named Patient Program India, Named Patient Import India, medicine price in India, medicine sourcing enquiry, prescription medicine access,   international medicines in India, patient medicine guides.

---

## Medical Information Disclaimer

Content published on 247QualityMeds is intended for general informational purposes only. It does not replace professional medical advice, diagnosis, or treatment.

Medicine access and supply are subject to prescription review, product availability, and applicable regulatory and import requirements. Patients should consult their treating physician before making any treatment-related decisions.

---

## Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

---

## License

Update this section according to the applicable license and permissions for your website assets and source code.

---

**247QualityMeds — Clear, Patient-Focused Medicine Access Information.**

Website