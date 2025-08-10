# ProFlight Rentals - GitHub Pages Site

This repository contains the GitHub Pages site for ProFlight Rentals, featuring the privacy policy and other legal documentation.

## Overview

The site is built using vanilla HTML with Tailwind CSS (loaded from CDN) and is designed to be lightweight and fast-loading. The main purpose is to host legal documents like the privacy policy that can be linked from the ProFlight mobile app.

## File Structure

```
proflight-rentals/
├── docs/                          # GitHub Pages root directory
│   ├── index.html                 # Main landing page
│   └── privacy-policy/
│       └── index.html             # Privacy policy page
├── .github/
│   └── workflows/
│       └── pages.yml              # GitHub Actions workflow for deployment
└── README.md                      # This file
```

## GitHub Pages Setup

### 1. Enable GitHub Pages

1. Go to your repository settings on GitHub
2. Scroll down to "Pages" in the left sidebar
3. Under "Source", select "GitHub Actions"
4. The site will automatically deploy when you push to the main branch

### 2. Custom Domain (Optional)

If you want to use a custom domain:

1. Add a `CNAME` file to the `docs/` directory with your domain name
2. Configure your DNS settings to point to GitHub Pages
3. Update the repository settings to use your custom domain

## Accessing the Site

Once deployed, your site will be available at:

- Main site: `https://[your-username].github.io/[repository-name]/`
- Privacy Policy: `https://[your-username].github.io/[repository-name]/privacy-policy/`

## Features

### Privacy Policy Page (`/privacy-policy/`)

- Fully responsive design using Tailwind CSS
- Clean, professional layout optimized for readability
- Mobile-friendly navigation and typography
- Includes all standard privacy policy sections:
  - Information collection practices
  - Data usage policies
  - Security measures
  - Children's privacy protection
  - Contact information

### Technologies Used

- **HTML5**: Semantic markup for accessibility
- **Tailwind CSS**: Utility-first CSS framework loaded from CDN
- **GitHub Pages**: Static site hosting
- **GitHub Actions**: Automated deployment

## Customization

### Updating Content

1. **Privacy Policy**: Edit `docs/privacy-policy/index.html`
2. **Main Page**: Edit `docs/index.html`
3. **Styling**: Modify the Tailwind classes or update the config in the `<script>` tag

### Adding New Pages

1. Create a new directory under `docs/`
2. Add an `index.html` file in that directory
3. Follow the same structure as existing pages
4. Update navigation links as needed

### Branding Colors

The site uses a custom color configuration for ProFlight branding:

```javascript
tailwind.config = {
    theme: {
        extend: {
            colors: {
                "proflight-white": "#ffffff",
            },
        },
    },
};
```

Add additional brand colors by extending this configuration.

## Deployment

The site automatically deploys via GitHub Actions when you:

1. Push changes to the `main` branch
2. Manually trigger the workflow from the Actions tab

### Manual Deployment

You can also manually trigger deployment:

1. Go to the "Actions" tab in your GitHub repository
2. Select "Deploy to GitHub Pages"
3. Click "Run workflow"

## Development

### Local Development

To test changes locally:

1. Clone the repository
2. Open `docs/index.html` or `docs/privacy-policy/index.html` in a web browser
3. Since Tailwind is loaded from CDN, the styling will work immediately

### File Organization

- Keep all public files in the `docs/` directory
- Use subdirectories for different pages (e.g., `/privacy-policy/`)
- Maintain consistent HTML structure across pages
- Include proper meta tags for SEO and mobile optimization

## Legal Compliance

The privacy policy is designed to comply with:

- GDPR (General Data Protection Regulation)
- CCPA (California Consumer Privacy Act)
- COPPA (Children's Online Privacy Protection Act)
- Mobile app store requirements

## Contact

For questions about this site or ProFlight Rentals:

- **Email**: support@proflightrentals.com
- **Website**: https://www.proflightrentals.com

## License

This site template is available for use under the MIT License.