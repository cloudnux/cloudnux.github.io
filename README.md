# CloudNux Documentation

This directory contains the complete documentation for CloudNux, a multi-cloud provider abstraction framework.

## Documentation Structure

- **index.html** - Main landing page with overview and navigation
- **sdk.html** - Comprehensive SDK documentation with all services and APIs
- **api.html** - Detailed API reference with method signatures and examples
- **examples.html** - Real-world examples and use cases
- **getting-started.html** - Step-by-step guide for new users

## Features

- **Responsive Design** - Works on desktop, tablet, and mobile devices
- **Interactive Navigation** - Sticky navigation with smooth scrolling
- **Code Examples** - Syntax-highlighted code blocks with copy functionality
- **TypeScript Support** - Complete type definitions and examples
- **Multi-Cloud Ready** - Examples for local development and cloud deployment

## Bitbucket Pages Setup

This documentation is configured for automatic deployment to Bitbucket Pages:

1. **Automatic Deployment**: Commits to `main` branch trigger automatic deployment
2. **Preview Builds**: Commits to `develop` branch create preview builds
3. **Manual Deployment**: Use the custom `deploy-docs` pipeline for manual deployments
4. **Validation**: Pull requests automatically validate documentation structure

### Configuration

The documentation uses a simple static file structure that works with Bitbucket Pages out of the box:

- No build process required - pure HTML/CSS/JS
- All assets are self-contained
- Cross-browser compatible
- SEO-friendly structure

### Deployment

To deploy manually:

```bash
# Push to main branch for automatic deployment
git push origin main

# Or trigger manual deployment
git push origin main --set-upstream
```

### Local Development

To preview the documentation locally:

1. Open any HTML file in your browser
2. For full navigation, serve the `docs` directory with a local server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx http-server

# Using PHP
php -S localhost:8000
```

Then visit `http://localhost:8000` to view the documentation.

## Content Updates

### Adding New Content

1. Edit the relevant HTML files in the `docs` directory
2. Update navigation links in all files if adding new pages
3. Follow the existing CSS classes and structure for consistency
4. Test locally before committing

### Styling

The documentation uses a custom CSS framework with:

- CSS Grid and Flexbox for layouts
- CSS variables for consistent theming
- Responsive breakpoints
- Smooth animations and transitions

### Code Examples

When adding new code examples:

1. Use the `.code-block` class for syntax highlighting
2. Include both TypeScript and JavaScript examples where applicable
3. Provide complete, runnable examples
4. Add explanatory comments

## Browser Support

The documentation supports:

- Chrome 60+
- Firefox 60+
- Safari 12+
- Edge 79+

## Contributing

To contribute to the documentation:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test locally
5. Submit a pull request

The pull request will automatically validate the documentation structure before merging.

## License

This documentation is part of the CloudNux project and is licensed under the MIT License.