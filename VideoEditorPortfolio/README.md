# Video Editor Portfolio Website

This repository contains a complete, responsive portfolio website designed for video editors to showcase their work and services to potential clients.

## Features

- Modern, responsive design that works on all devices
- Portfolio gallery with filtering by project type
- Video modal for showing video samples
- Services section to highlight your offerings
- About section with skills visualization
- Testimonials from previous clients
- Pricing plans section
- Contact form for client inquiries
- Smooth scrolling and animations
- Mobile-friendly navigation

## Website Structure

- `index.html` - Main HTML file
- `css/styles.css` - All styling for the website
- `js/script.js` - JavaScript functionality
- `images/` - Directory for all website images

## Customization Guide

### 1. Personal Information

Update the following in `index.html`:

- Your name in the About section: `<h3>Hi, I'm [Your Name]</h3>`
- Your experience description
- Your skills levels in the skill bars
- Contact information in the Contact section
- Social media links

### 2. Portfolio Projects

For each portfolio item in the Portfolio section:
- Update the `data-category` attribute for proper filtering
- Replace image sources with your own project thumbnails
- Update project titles and descriptions
- Replace YouTube links in the `data-video` attributes with links to your videos

### 3. Services

Modify the service cards to reflect the specific video editing services you offer.

### 4. Testimonials

Replace the client testimonials with real feedback from your clients. Update client names, roles, and photos.

### 5. Pricing

Adjust the pricing plans to match your actual service offerings and rates.

### 6. Images

Replace all placeholder images with your own:
- Profile photo in the About section
- Portfolio thumbnails
- Client photos
- Background images

### 7. Branding

- Update the logo text "VideoProEdit" with your business name
- Change the primary and secondary colors in the CSS variables at the top of `styles.css`

## Deploy Instructions

See the `DEPLOY_INSTRUCTIONS.md` file for detailed steps on how to deploy this website to Netlify.

## Credits

- Font Awesome for icons
- Google Fonts for typography
- Placeholder images were sourced from [Unsplash](https://unsplash.com/)

## License

Feel free to use this template for your personal portfolio. Please provide attribution if you use it for commercial purposes.
