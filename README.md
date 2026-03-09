# NAOMI Beauty - Professional Makeup Artist & Hair Vendor Website

A modern, luxury boutique single-page website for professional makeup artists and hair vendors, featuring responsive design, smooth animations, and premium aesthetics.

## 🎨 Design Features

### Color Palette
- **Soft Nude**: `#F5E6E0` - Primary background
- **Charcoal Black**: `#1A1A1A` - Primary text color
- **Gold**: `#D4AF37` - Accent color and CTAs
- **Light Gray**: `#E8E2DB` - Secondary background

### Typography
- **Headings**: Playfair Display (Serif) - Elegant and luxurious
- **Body**: Poppins (Sans-serif) - Clean and modern

## 📋 Sections Included

### 1. **Navigation Bar**
- Sticky navigation with smooth scroll linking
- Mobile-responsive hamburger menu
- Logo and service links
- "Book Now" CTA button

### 2. **Hero Section**
- Full-height hero with image and overlay
- Compelling headline: "Unveiling Your Natural Radiance"
- Call-to-action button with smooth scroll
- Responsive image gallery

### 3. **The Glow Up Gallery**
- Before & After transformation slider
- Navigation arrows and dot indicators
- Responsive grid layout
- 3 transformation examples with labels

### 4. **Services Menu**
- Three service cards: Bridal Makeup, Wig Installation, Editorial Shoots
- Pricing information with descriptions
- Service icons
- Learn More buttons
- Hover animations and effects

### 5. **Client Testimonials**
- Auto-rotating testimonial slider
- Star ratings
- Client quotes and names
- Professional roles/context
- Dot navigation

### 6. **Footer**
- Quick links
- Social media integration (Instagram, Facebook, TikTok)
- Company info
- Copyright notice

### 7. **Sticky WhatsApp Button**
- Fixed floating button in bottom-right
- Always visible while scrolling
- Direct WhatsApp messaging integration
- Links to: `https://wa.me/1234567890`

## 🚀 Technical Features

### Performance
- Clean HTML5 semantic markup
- Optimized CSS3 with CSS variables
- Lightweight JavaScript (vanilla, no dependencies)
- Fast image loading with external CDN links
- Minimal file size

### Responsive Design
- **Mobile-First approach**
- Desktop: Full navigation menu
- Tablet (768px): Hamburger menu
- Mobile (480px): Optimized layouts
- Touch-friendly buttons and navigation

### Animations
- **Fade-In animations** on scroll
- Smooth transitions on button hover
- Slide transitions for sliders
- Scale and translate effects
- Optimized CSS animations for performance

### Browser Compatibility
- Modern browsers (Chrome, Firefox, Safari, Edge)
- CSS Grid and Flexbox support
- ES6 JavaScript support

## 📁 File Structure

```
naomi-project/
├── index.html      # Main HTML structure
├── styles.css      # All styling and responsive design
├── script.js       # JavaScript functionality
└── README.md       # This file
```

## 🛠️ How to Use

### 1. **Installation**
Simply clone or download the files and place them in your web server directory.

### 2. **Customization**

#### Update WhatsApp Link
In `index.html`, find the WhatsApp button and update:
```html
<a href="https://wa.me/YOUR_PHONE_NUMBER?text=Hello%20Naomi%2C%20I%20would%20like%20to%20book%20a%20session">
```

#### Change Pricing
Find service cards in `index.html` and update prices:
```html
<span class="price">$250</span>
```

#### Update Images
Replace image URLs with your own portfolio:
```html
<img src="YOUR_IMAGE_URL" alt="Description">
```

#### Update Social Links
In the footer, update social media links:
```html
<a href="https://instagram.com/your_handle" target="_blank">
```

#### Adjust Colors
Edit CSS variables in `styles.css`:
```css
:root {
    --soft-nude: #F5E6E0;
    --charcoal: #1A1A1A;
    --gold: #D4AF37;
}
```

## 📱 Mobile Optimization

The site is fully mobile-optimized:
- **Responsive images** scale correctly on all devices
- **Touch-friendly buttons** with adequate spacing
- **Mobile menu** collapses to hamburger on tablets
- **Optimized font sizes** for readability
- **Stacked layouts** on mobile devices

## ✨ Key JavaScript Functions

- `changeSlide(n)` - Navigate gallery slider
- `showTestimonial(n)` - Display specific testimonial
- `autoRotateTestimonials()` - Auto-slide testimonials every 6 seconds
- `observeElements()` - Intersection Observer for scroll animations
- `setupMobileMenu()` - Mobile hamburger menu functionality
- `setupSmoothScroll()` - Smooth scrolling between sections

## 🎯 SEO Features

- Semantic HTML5 markup
- Proper heading hierarchy
- Meta descriptions included in original file
- Alt text for all images
- Structured navigation
- Mobile-friendly design (Google ranking factor)

## 🔒 Security & Best Practices

- No external dependencies (safer)
- Clean, maintainable code
- Semantic HTML
- CSS methodologies followed
- JavaScript best practices

## 📈 Performance Tips

1. **Image Optimization**: Use compressed, appropriately-sized images
2. **Caching**: Enable browser caching on your server
3. **CDN**: Consider using a CDN for global distribution
4. **Minification**: Minify CSS and JS for production
5. **Lazy Loading**: Add lazy loading to images for slower connections

## 🔗 External Resources Used

- **Google Fonts**: Playfair Display & Poppins
- **Font Awesome 6.4**: Icons
- **Unsplash**: Image placeholders (replace with your own)

## 📞 Customization Support

To customize further:
1. Modify colors in the `:root` CSS variables
2. Update service descriptions and pricing
3. Add your own portfolio images
4. Update contact information
5. Customize testimonials with real client feedback

## 📝 License

This template is free to use and modify for personal or commercial projects.

## 🎉 Final Notes

This website is production-ready and can be:
- Hosted on any web server
- Integrated with forms for bookings
- Connected to a payment system
- Enhanced with additional pages
- Optimized further with build tools

---

**Created**: March 2026
**Version**: 1.0
**Premium Luxury Boutique Design**