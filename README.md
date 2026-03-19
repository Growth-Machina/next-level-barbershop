# Next Level Dominican Barbershop & Salon - Website

A complete, professional multi-page barbershop website built for **Next Level Dominican Barbershop & Salon** in Monroe, NC. This is a demo/pitch site designed to showcase the business and attract clients.

## Pages Included

1. **index.html** - Homepage with hero, featured barbers, services preview, reviews, and gallery
2. **barbers.html** - Full team showcase with all 8 barbers
3. **barber-profile.html** - Individual barber profile page (demo for Sammy Styles)
4. **services.html** - Complete services menu with pricing
5. **gallery.html** - Filterable gallery of work
6. **about.html** - Business story, values, and team information
7. **contact.html** - Contact form and business information

## Design Features

### Color Palette (Modern Urban)
- Dark background: `#222222`
- Primary blue: `#0077b6`
- Light background: `#f8f9fa`
- Gray: `#adb5bd`
- Accent green: `#90be6d`

### Typography
- **Headings**: Oswald (Google Fonts)
- **Body**: Open Sans (Google Fonts)

### Design Style
- Inspired by Rudy's Barbershop design approach
- Clean grid-based layout
- Dark neutrals with vibrant accent colors
- Professional, contemporary feel
- Mobile-first responsive design

## Technical Stack

- **HTML5** - Semantic markup
- **Tailwind CSS** - Via CDN for rapid styling
- **Vanilla JavaScript** - No frameworks, pure JS
- **Google Fonts** - Oswald + Open Sans

## Features

### Interactive Elements
- Mobile hamburger menu
- Filterable gallery (All, Fades, Beards, Designs, Before/After)
- Modal lightbox for gallery images
- Contact form with validation
- Smooth scrolling
- Scroll animations
- WhatsApp floating button
- Sticky header

### Business Integration
- All "Book Now" buttons link to Booksy: https://booksy.com/en-us/1535494_next-level-dominican-barber-shop-salon_barber-shop_27085_monroe
- Phone number: (704) 635-8147
- WhatsApp integration
- Instagram links: @nextleveldominicanbarbershop
- Address: 1829 Dickerson Blvd, Monroe, NC 28110

## File Structure

```
site/
├── index.html              # Homepage
├── barbers.html            # All barbers page
├── barber-profile.html     # Individual barber demo
├── services.html           # Services and pricing
├── gallery.html            # Portfolio gallery
├── about.html              # About us
├── contact.html            # Contact page
├── js/
│   └── main.js            # All interactive functionality
└── README.md              # This file
```

## Deployment

This site is ready to deploy to **GitHub Pages** or any static hosting service:

1. Push all files to a GitHub repository
2. Enable GitHub Pages in repo settings
3. Set source to main branch / root or /docs folder
4. Site will be live at: `https://username.github.io/repo-name/`

### Alternative Hosting Options
- **Netlify**: Drag and drop the `site` folder
- **Vercel**: Connect GitHub repo
- **Cloudflare Pages**: Connect GitHub repo
- **Traditional hosting**: Upload via FTP to any web host

## Customization

### To Add Real Photos
1. Create an `images/` folder
2. Add photos with descriptive names (e.g., `fade-1.jpg`, `barber-sammy.jpg`)
3. Replace placeholder gradient divs with `<img>` tags
4. Update `src` attributes to point to image files

### To Add More Barbers
1. Open `barbers.html`
2. Copy an existing barber card div
3. Update name, specialty, bio, and gradient colors
4. Add corresponding profile page or link to booking

### To Update Services
1. Open `services.html`
2. Edit pricing, descriptions, or add new service cards
3. Keep the same card structure for consistency

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Android)

## Notes for Client

This is a **static demo website** for pitch purposes. The site includes:
- Professional design ready for deployment
- All business information integrated
- Mobile-responsive layout
- Call-to-action buttons linking to Booksy booking system

### Next Steps for Production
- Replace placeholder images with real photos
- Set up contact form backend (e.g., Formspree, Netlify Forms)
- Add Google Analytics tracking
- Set up custom domain
- Add SEO meta tags and structured data
- Consider adding blog section for content marketing

## Credits

Built by Viola for Jason Morrison / Growth Machina
Design Date: March 2024
For: Next Level Dominican Barbershop & Salon pitch

---

**Ready to deploy and impress!**