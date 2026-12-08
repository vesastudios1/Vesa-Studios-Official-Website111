# VESA STUDIOS — Defining Brands.

> Bold identities. Sharp websites. Brands built to last.

We are **Vesa Studios** — a creative design studio based in **Pune, Maharashtra, India.**
We build brand ecosystems for businesses that refuse to be forgettable.

---

## 🌐 Live Site

**[vesastudios.site](https://vesastudios.site)**

---

## What We Do

| Service | Description |
|---|---|
| **Logo & Brand Identity** | Timeless marks crafted from your brand's core |
| **Website Design** | Fast, beautiful, conversion-focused websites |
| **Social Media Kits** | Brand-consistent content systems for every platform |
| **Print & Collateral** | Business cards, brochures, packaging — print done right |
| **WhatsApp Automation** | Auto-replies, lead capture bots, broadcast campaigns |
| **AI Integration** | Custom AI trained on your brand — working 24/7 |

---

## Pages

```
index.html              → Homepage
logo-design.html        → Logo & Brand Identity
print-collateral.html   → Print & Collateral
social-media.html       → Social Media Design
websites-gallery.html   → Selected Works / Portfolio
pulse.html              → The Pulse — Editorial & Insights
legal.html              → Terms, Privacy Policy & About
verifications/          → Board Committee Member Verification Portal
data/members.json       → Public Board Committee Member Registry
```

---

## Board Committee Member Verification

The `/verifications/` portal verifies Board Committee credentials against `data/members.json`.

### Adding or Removing a Member
1. Open `data/members.json`.
2. Add or remove a JSON object following this schema (keep only **public** information — never store addresses, ID proofs, or dates of birth):
   ```json
   {
     "id": "VESA-BCM-001",
     "name": "Full Name",
     "designation": "Role on the Board",
     "organization": "Vesa Studios Board Committee",
     "photo": "/assets/members/vesa-bcm-001.jpg",
     "memberSince": "2025-01",
     "status": "active",
     "bio": "Short public bio.",
     "contact": {
       "email": "",
       "phone": "",
       "linkedin": "",
       "website": ""
     }
   }
   ```
3. Use the `VESA-BCM-XXX` ID format. Set `"status"` to `"active"` or `"inactive"`.
4. To remove a member, delete their object from `data/members.json` (or set `"status": "inactive"`).

### Member Photos
- Place member portrait images in `assets/members/` (e.g., `assets/members/vesa-bcm-001.jpg`).
- If a photo file is missing, the verification card and Board Committee 3D ID card automatically fall back to an initials avatar.

### Board Committee 3D ID Cards (`legal.html#about`)
- The 3D interactive ID cards in the About section read from `data/board-cards.json`.
- To add another card, append an object to `data/board-cards.json` with **only masked/public** values (`dob` as `"XX / XX / XXXX"`, `phone` as `"+91 XXXXXXXXXX"`, `address` with street/PIN masked with `X`, and public `@vesastudios.site` email).
- To swap a member's photo (for example, adding Shreyash Dixit's portrait), place the image at `/assets/members/vesa-bcm-005.jpg` — it will automatically replace the `SD` initials avatar.

---

## Tech

- Pure **HTML, CSS, JavaScript** — no frameworks, no dependencies
- Hosted via **GitHub Pages**
- Fonts — Bebas Neue, Cormorant Garamond, DM Sans (Google Fonts)
- Analytics — Google Analytics (GA4)
- SEO — Schema.org JSON-LD, Open Graph, Twitter Card, sitemap.xml, robots.txt

---

## Contact

Got a project in mind?

📲 **WhatsApp** → [+91 92266 34637](https://wa.me/919226634637)
📧 **Email** → [vesastudios1@gmail.com](mailto:vesastudios1@gmail.com)
🌐 **Website** → [vesastudios.site](https://vesastudios.site)

---

<sub>© 2026 Vesa Studios. All rights reserved. Pune, Maharashtra · India</sub>
