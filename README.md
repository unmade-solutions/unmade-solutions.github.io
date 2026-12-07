# Unmade website

This repository is the public Unmade website. GitHub Pages publishes it: anything saved to the `main` branch is live within about a minute.

**Live at:** https://unmade-solutions.github.io/

## Change something

Everything is in one file, `index.html`: the words, prices, colours and animations.

1. Open `index.html` here on GitHub and click the pencil icon (Edit).
2. Press Ctrl+F, find the words you want to change, and change them.
3. Click **Commit changes**. The live site updates in about a minute; refresh it to check.

| To change | Search `index.html` for |
|---|---|
| WhatsApp, email and booking buttons | `const CONTACT` |
| A price, or what we sell | `EDIT PRICES HERE`. One list holds the store, every add-on, software and ads service. `once` is the one-time price, `month` is the monthly fee. |
| What the store includes | `bc-list` |
| The ready plans (the round buttons) | `const PRESETS` |
| “What is a listing?” and the marketplace names | `class="explain"` (the names are in `ex-mkts`) |
| The words on the price bar and its button | `pb-note` and `Get my exact quote` |
| The animations | `motion kit`. They switch off by themselves for visitors who ask their device for less motion. |
| Team | `TEAM` |
| Questions and answers | `FAQ` |

## Contact details

Search for `const CONTACT` and fill in:

- `whatsapp`: country code and number, digits only, for example `"919876543210"`
- `email`: the address customers should write to
- `call`: a booking link, for example a Calendly or cal.com link

Until `whatsapp` is filled in, the site's WhatsApp buttons copy the customer's message instead of opening a chat.

## Your own domain

Buy the domain (for example on GoDaddy or Namecheap). Then open **Settings > Pages > Custom domain**, type it in, and follow GitHub's DNS instructions. Tick **Enforce HTTPS** once it appears.

## Rules

- This repository is public: anyone can read everything in it. Only put public things here.
- No client logos, testimonials or results we can't back up.
- Don't change a price without telling the others.
