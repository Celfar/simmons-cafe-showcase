[Leer en español](README.es.md)

# Simmons Café

Website for Simmons Café, a specialty coffee shop and roaster in Resistencia, Argentina: an online coffee catalog with orders, and Club Simmons, a loyalty program with points, rewards and a screen for the baristas. Live at https://simmonscafe.com.ar.

> This is a showcase. The source code is private because it is commercial work for a client. We can walk through it on a call.

## Screenshots

| | |
|---|---|
| ![Home on desktop](screenshots/01-home-desktop.png) | ![Club Simmons](screenshots/02-club-desktop.png) |
| Home: the logo draws itself and then three options appear. | Club Simmons, before signing in with Google. |
| ![Coffee catalog](screenshots/03-catalog-desktop.png) | ![Home on a phone](screenshots/04-home-mobile.png) |
| Coffee catalog. | Home on a phone. |
| ![Club on a phone](screenshots/05-club-mobile.png) | ![A coffee in the catalog](screenshots/06-coffee-card-mobile.png) |
| Club page on a phone: rewards, member promotions and how points work. | One coffee: origin, variety, altitude, roaster and tasting notes. |
| ![Order cart](screenshots/07-order-cart-mobile.png) | |
| Order cart and checkout form. | |

Screenshots of the public site only. The owner's panel and the barista screen show member data and are not included.

## The problem

Simmons roasts and sells coffee beans to take home in Resistencia and Corrientes. It needed a place where people can see which coffees are available today and leave a complete order, without a full online shop or online payments. Then it wanted to reward regular customers, in the shop and online, with points the staff can load in a few seconds at the counter.

## What it does

**Coffee catalog**
- Coffees with photo, origin, variety, altitude, roaster and notes. Sold by the quarter kilo or by the kilo, beans or ground for a chosen brewing method.
- Quantity discounts (combos) set by the owner.
- Each coffee has its own link and QR code, with a preview when shared on WhatsApp. Renaming a coffee keeps old links working.
- The order is saved with a number, stock is deducted, and the shop gets a WhatsApp message through Meta's WhatsApp Cloud API. Payment and delivery are agreed over WhatsApp; the site does not charge.

**Club Simmons**
- Sign in with Google. Points for every purchase, in the shop or online, and rewards to redeem.
- A free welcome coffee to pick up within five business days. The owner marks the holidays when the shop is closed, and those do not count.
- Member promotions by day of the week.
- Members can delete their account from their own page.

**Barista screen**
- Find the member by phone number, enter the ticket amount, add points, redeem a reward.
- Limits per purchase and per day. Tapping twice loads points once. Mistakes can be voided within a short window.
- Since December 2026 the café's point of sale adds points together with the sale, through a private connection between the two systems.

**Owner panel**
- Orders, products, brewing methods, combos and site texts, all editable without touching code. Photos are resized on upload.
- Club settings, rewards, baristas, members with birthday and coupon filters, and the history of every point movement.

**Legal pages** for terms, privacy, cookies, purchase terms, the right to cancel a purchase, support and the Club rules.

## How it is built

- Cloudflare Pages for the site, Pages Functions for the API, D1 (SQLite) for orders, catalog, members and points.
- Plain JavaScript modules, no framework and no build step. Strict Content Security Policy: no inline scripts or styles anywhere.
- Tests with `node --test` and a quality gate before every deploy.

Decisions we can explain:

- **The server sets the price.** The browser only sends coffee id, size, quantity and grind. The server looks up the price in the database and computes the total and the combo discount, so editing the cart in the browser changes nothing.
- **The order is saved before the WhatsApp message.** If Meta's API fails, the order is still in the panel.
- **Points only move from the staff side:** a signed-in barista, the owner's panel, the café's point of sale or a delivered web order. Every load carries a unique reference, so a double tap or a retry cannot add points twice. A member can never add points to their own account.
- **Points expire after 12 months without activity, calculated when read.** No scheduled job is needed and nothing can fall behind.
- **The catalog lives in the database.** The owner changes prices, stock and texts from the panel; there is no second copy of the price list in the page.

## Also built for the same team: Mejor Café NEA 2026

A landing page and pre-registration form for Mejor Café NEA 2026, a regional barista competition held in Corrientes. Same stack (Cloudflare Pages and D1): the email is unique at the database level, a hidden field filters simple bots, the organizer reviews registrations in a panel protected by a key, and optional notices go out by WhatsApp and email. Registration closed on September 4, 2026, once the spots were filled; the form now shows a closing notice and the server rejects new entries.

## Status

The catalog has been online since September 2026, on its own domain since October 2026. Club Simmons has been live since November 2026, with versions published as the shop asks for changes. 63 commits since the project moved to git in late October 2026 and about 760 automated tests.

## Contact

Built by Celfar, Resistencia, Argentina. https://celfar.com.ar
