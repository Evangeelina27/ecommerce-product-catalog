# ShopEase - E-commerce Product Catalog

This is a Web Development Capstone Project for **Full-Stack Deployment & Project Architecture**.

## Key Features

- Modular React frontend architecture
- Client-side routing using React Router
- Product listing, search, filter and sorting
- Product details page
- Cart management using React Context API
- Optimized lightweight SVG assets
- Production build using Vite
- Deployment-ready for Vercel, Netlify or Render

## Folder Structure

```text
ecommerce-product-catalog/
├── public/
│   └── images/              # Optimized SVG product assets
├── src/
│   ├── components/          # Reusable UI components
│   ├── context/             # Cart state management
│   ├── data/                # Product data
│   ├── pages/               # Route pages
│   ├── App.jsx              # App routes
│   ├── main.jsx             # React entry point
│   └── styles.css           # Main styling
├── index.html
├── package.json
└── README.md
```

## Run Locally

```bash
npm install
npm run dev
```

Open the local URL shown in the terminal.

## Production Build

```bash
npm run build
npm run preview
```

The optimized production files will be created inside the `dist` folder.

## Deploy on Vercel

1. Push this project to GitHub.
2. Open Vercel and import the GitHub repository.
3. Framework preset: `Vite`.
4. Build command: `npm run build`.
5. Output directory: `dist`.
6. Click Deploy.

## Deploy on Netlify

1. Push this project to GitHub.
2. Open Netlify and import the GitHub repository.
3. Build command: `npm run build`.
4. Publish directory: `dist`.
5. Click Deploy.

## Expected Outcome

A live, production-ready web application with a public URL that demonstrates professional-grade web development capabilities.
