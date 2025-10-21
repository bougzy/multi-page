
## Features

### Home Page (index.html)
- Responsive landing page with gradient background
- Accessible navigation menu
- Feature highlights with animated buttons
- Call-to-action buttons

- Live Demo https://multi-page-mu.vercel.app/

### Contact Page (contact.html)
- Accessible form with proper labels and ARIA attributes
- Client-side validation for all fields:
  - Full name (required)
  - Email (valid format)
  - Subject (required)
  - Message (minimum 10 characters)
- Real-time error messages with proper data-testid attributes
- Success message upon valid submission
- Keyboard navigation support

### About Page (about.html)
- Semantic HTML structure with proper sections
- Reflective content organized in cards
- Responsive design for all screen sizes
- Consistent color scheme and styling

## Technical Requirements Met

### Semantic HTML
- Proper use of HTML5 semantic elements (`<main>`, `<section>`, `<nav>`, `<footer>`)
- Logical heading structure (`<h1>` to `<h3>`)
- Accessible form labels and descriptions

### Accessibility
- ARIA attributes for form validation
- Keyboard navigation support
- Focus indicators for interactive elements
- Proper color contrast ratios
- Screen reader compatible structure

### Responsive Design
- Mobile-first approach
- Flexible layouts using CSS Grid and Flexbox
- Media queries for different screen sizes
- Touch-friendly interactive elements

### Form Validation
- Required field validation
- Email format validation
- Minimum character length for messages
- Real-time error feedback
- Accessible error messages

### Data-testid Attributes
All required data-testid attributes are implemented:
- Contact form: `test-contact-name`, `test-contact-email`, `test-contact-subject`, `test-contact-message`, `test-contact-submit`, `test-contact-error-*`, `test-contact-success`
- About page: `test-about-page`, `test-about-bio`, `test-about-goals`, `test-about-confidence`, `test-about-future-note`, `test-about-extra`

## Color Scheme
- Primary: `#667eea` (Purple-blue)
- Secondary: `#764ba2` (Deep purple)
- Background: Gradient from `#667eea` to `#764ba2`
- Text: `#333` (Dark gray) and `#555` (Medium gray)
- White: `#ffffff` for cards and backgrounds

## Browser Compatibility
Tested and compatible with:
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Setup Instructions

1. Clone or download the project files
2. Ensure all HTML files are in the same directory
3. Open `index.html` in a web browser
4. Navigate between pages using the navigation menu

## Deployment
The application can be deployed to any static hosting service:
- Netlify
- GitHub Pages
- Vercel
- AWS S3

Simply upload all HTML files to your chosen hosting platform.

## Development Notes
- Built with vanilla HTML, CSS, and JavaScript
- No external dependencies or frameworks
- Mobile-first responsive design
- WCAG accessibility guidelines followed
- Clean, maintainable code structure

## Author
HNG Internship Participant

## License
This project is created for the HNG Internship program.
