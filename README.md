# Shri Ashirvaad Website

A responsive, single-page storefront website for **Shri Ashirvaad**, A.T. Road, Tinsukia.

## Features

- Responsive layout for desktop, tablet and mobile
- Boutique-inspired maroon, cream and gold visual theme
- Featured categories: sarees, salwar suits, bed sheets and more
- Separate order and general enquiry forms
- Form submissions open WhatsApp with a pre-filled message for the customer to review and send
- Floating WhatsApp chat shortcut
- No backend, database, build step or paid dependency required

## Contact details used

- WhatsApp: +91 88110 61679
- Address: Mahan Market, A.T. Road, Near Railway Station, Tinsukia
- With regards: Sunil Agarwal & Nitin Beria

## Run locally

Open `index.html` in a browser, or run a local static server:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deployment

This is a static website and can be hosted on GitHub Pages, Cloudflare Pages or Netlify.

For GitHub Pages:
1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and `/ (root)`.
4. Save and wait for GitHub Pages to publish the site.

The repository is currently private. Check the Pages availability and plan restrictions for private repositories, or make the repository public if you want public GitHub Pages on a plan that requires it.

## Form behaviour

The forms do not silently submit data to a server. They validate the required fields, construct a message, and open WhatsApp at the configured business number. The visitor must review and press Send in WhatsApp.

## Credits

Website developed by **Subir Sutradhar**.
