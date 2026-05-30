# Fluxio — AI Automation Landing Page

Landing page for [Fluxio](https://fluxio.ai), an AI workflow automation service.

## Setup

### Connect the waitlist form

The email form uses [Formspree](https://formspree.io) — free for up to 50 submissions/month.

1. Go to [formspree.io](https://formspree.io) and create a free account
2. Create a new form and copy your form ID (looks like `xabc1234`)
3. Open `index.html` and replace `YOUR_FORM_ID` with your form ID:

```js
const FORMSPREE_ENDPOINT = 'https://formspree.io/f/xabc1234';
```

### Run locally

```
python3 -m http.server 3000
```

Then open [http://localhost:3000](http://localhost:3000).

## Deploy

Drag the folder into [Netlify Drop](https://app.netlify.com/drop) for instant free hosting — no account required.
