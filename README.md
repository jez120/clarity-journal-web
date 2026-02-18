# Clarity Journal - App Store Support Pages

Static website for Clarity Journal app support pages, hosted on GitHub Pages.

## Pages

- **Privacy Policy** (`index.html`) - Required for App Store submission
- **Support Page** (`support.html`) - Required for App Store submission

## Deployment to GitHub Pages

### Option 1: Quick Setup

1. Create a new GitHub repository named `clarity-journal-web` (or `yourusername.github.io` for root domain)
2. Push this folder to the repository:
   ```bash
   cd clarity-journal-web
   git init
   git add .
   git commit -m "Initial commit: Privacy Policy and Support pages"
   git remote add origin https://github.com/YOUR_USERNAME/clarity-journal-web.git
   git push -u origin main
   ```
3. Go to repository **Settings** > **Pages**
4. Under "Source", select `main` branch and `/ (root)` folder
5. Click Save

Your pages will be live at:
- Privacy: `https://YOUR_USERNAME.github.io/clarity-journal-web/`
- Support: `https://YOUR_USERNAME.github.io/clarity-journal-web/support.html`

### Option 2: Custom Domain (Optional)

1. Add a `CNAME` file with your domain: `clarityjournal.app`
2. Configure DNS with your domain provider
3. Enable HTTPS in GitHub Pages settings

## Contact Form Setup

The contact form uses [Formspree](https://formspree.io) for handling submissions:

1. Create a free account at formspree.io
2. Create a new form and get your form ID
3. Replace `YOUR_FORM_ID` in `support.html` with your actual form ID

## URLs for App Store Connect

After deployment, use these URLs in App Store Connect:
- **Privacy Policy URL**: `https://YOUR_USERNAME.github.io/clarity-journal-web/`
- **Support URL**: `https://YOUR_USERNAME.github.io/clarity-journal-web/support.html`

## Customization

Update these items before publishing:
- [ ] Email address in privacy policy and support page
- [ ] Formspree form ID in support.html
- [ ] App Store link when available
- [ ] Add a favicon.png (32x32 or 64x64)
