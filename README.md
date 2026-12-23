# PriceHunt

A web app that compares grocery prices between UK supermarkets. A personal project and still in progress.

## What it does

- Browse products by category, see each shop's price and open a product page
- Create an account, sign in, reset a forgotten password by email, and edit a profile
- Read reviews, or leave one (it appears after approval)

The product data is a snapshot collected by the scrapers in `backend/scrappers`, not a live feed from the supermarkets.

## How it is built

| Part | Built with |
| --- | --- |
| `frontend` | React 19, Vite, Redux Toolkit, React Router, React Hook Form, Yup, MUI, Tailwind CSS |
| `backend` | Node.js, Express, Prisma with PostgreSQL, express-validator, bcrypt, signed tokens (jose), Nodemailer |
| Scrapers | Puppeteer for shops and discounts; Cheerio for a crawler that follows category links, keeps its place between runs and waits between requests |
| Hosting | Vercel: a static front end and one serverless function for the API |

## Run it

```sh
git clone https://github.com/prkomb/pet-grocery-price-checker.git
cd pet-grocery-price-checker

cd backend && npm install && npm start    # needs a .env with DATABASE_URL and DIRECT_URL (PostgreSQL)
cd ../frontend && npm install && npm start
```

To collect fresh products: `npm run crawl` in `backend`. Add `-- --max-categories=5` for a short run.
