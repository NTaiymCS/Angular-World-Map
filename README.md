# Interactive World Map

An Angular application with an SVG world map. Selecting a country loads country information and GDP-per-capita data from the World Bank API.

## What it includes

- An interactive SVG map with selectable countries
- Country information from the World Bank API
- GDP-per-capita data used to shade countries on the map
- An Angular service for the API requests

## Technologies

- Angular
- TypeScript
- HTML and CSS
- SVG
- World Bank REST API

## Run locally

Install dependencies:

```bash
npm ci
```

Start the development server:

```bash
npm start
```

Create a production build:

```bash
npm run build
```

The map needs an internet connection to retrieve current data from the World Bank API.

## Live version

[Open the deployed map](https://ntaiymcs.github.io/Angular-World-Map/).