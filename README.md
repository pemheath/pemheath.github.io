# Personal Website

A Jekyll-based personal portfolio website using the minimal-mistakes theme, fully containerized with Docker for easy development and deployment.

## Features

- **Modern Jekyll Setup**: Built with Jekyll 4.3.4 and the popular minimal-mistakes theme
- **Docker Development Environment**: Complete Docker setup for consistent development
- **Responsive Design**: Mobile-first design that looks great on all devices
- **SEO Optimized**: Built-in SEO tags and sitemap generation
- **Portfolio Pages**: Pre-configured About, Resume, and Projects pages
- **Social Media Integration**: Easy social media links configuration

## Quick Start

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

### Getting Started

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd personal-website
   ```

2. **Start the development server**
   ```bash
   docker-compose up
   ```

   This will:
   - Build the Jekyll site
   - Install all Ruby dependencies
   - Start the development server with live reload
   - Make the site available at http://localhost:4000

3. **Access your site**
   - Website: http://localhost:4000
   - Live reload will automatically refresh the browser when you make changes

### Stopping the Development Server

```bash
docker-compose down
```

## Customization

### Personal Information

1. **Update `_config.yml`**
   - Change `title`, `description`, `url`
   - Update author information (name, bio, avatar, social links)
   - Modify footer links

2. **Replace placeholder content**
   - Update `index.md` with your personal introduction
   - Customize `_pages/about.md` with your background
   - Modify `_pages/resume.md` with your experience
   - Update `_pages/projects.md` with your work

3. **Add your photo**
   - Add your profile photo to `assets/images/bio-photo.jpg`
   - Update the `avatar` path in `_config.yml` if using a different filename

### Adding Content

#### Creating Blog Posts

Create new posts in the `_posts` directory with the naming convention: `YYYY-MM-DD-title.md`

```markdown
---
title: "Your Post Title"
date: 2024-01-01
categories:
  - blog
tags:
  - tag1
  - tag2
---

Your post content here...
```

#### Adding New Pages

Create new pages in the `_pages` directory:

```markdown
---
permalink: /your-page/
title: "Your Page Title"
---

Your page content here...
```

### Theme Customization

The site uses the minimal-mistakes theme. You can:

1. **Change the skin**: Edit the `minimal_mistakes_skin` value in `_config.yml`
   - Options: `"default"`, `"air"`, `"aqua"`, `"contrast"`, `"dark"`, `"dirt"`, `"neon"`, `"mint"`, `"plum"`, `"sunrise"`

2. **Custom CSS**: Add custom styles to `assets/css/main.scss`

3. **Custom layouts**: Override theme layouts by creating files in `_layouts/`

## Project Structure

```
personal-website/
├── _pages/              # Static pages (About, Resume, Projects)
├── _posts/              # Blog posts (create this directory if needed)
├── assets/
│   └── images/          # Images and media files
├── _config.yml          # Jekyll configuration
├── docker-compose.yml   # Docker development setup
├── Gemfile             # Ruby dependencies
├── index.md            # Homepage content
└── README.md           # This file
```

## Development

### Making Changes

1. Edit files in your local directory
2. Changes will automatically trigger a rebuild (watch for console output)
3. Refresh your browser to see changes (or wait for live reload)

### Installing New Gems

If you need to add new Jekyll plugins:

1. Add the gem to `Gemfile`
2. Restart the Docker container:
   ```bash
   docker-compose down
   docker-compose up
   ```

### Debugging

- **Check the Docker logs**: `docker-compose logs jekyll`
- **Access the container**: `docker-compose exec jekyll bash`
- **Clear Jekyll cache**: Delete `_site` directory and restart

## Deployment Options

### GitHub Pages

1. Push your code to a GitHub repository
2. Enable GitHub Pages in repository settings
3. Choose "Deploy from a branch" and select your main branch
4. Your site will be available at `https://yourusername.github.io/repository-name`

### Netlify

1. Connect your GitHub repository to Netlify
2. Set build command: `bundle exec jekyll build`
3. Set publish directory: `_site`
4. Deploy automatically on every push

### Other Hosting

Build the site locally and upload the `_site` directory:

```bash
docker-compose run jekyll bundle exec jekyll build
```

## Customization Checklist

- [ ] Update personal information in `_config.yml`
- [ ] Replace placeholder content in all pages
- [ ] Add your profile photo to `assets/images/`
- [ ] Update social media links
- [ ] Customize color scheme/theme skin
- [ ] Add your projects and experience details
- [ ] Update repository URLs in projects page
- [ ] Test all links and functionality
- [ ] Set up analytics (Google Analytics) if desired

## Support

For Jekyll and minimal-mistakes theme documentation:
- [Jekyll Documentation](https://jekyllrb.com/docs/)
- [Minimal Mistakes Documentation](https://mmistakes.github.io/minimal-mistakes/)

## License

This project is open source and available under the [MIT License](LICENSE).