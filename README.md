# Angular E-Commerce

An online store front end built with Angular 20. It talks to the Route Academy e-commerce REST API and supports English and Arabic.

## Features

- Register, login and forgot password flow
- Route guards: logged-in users see the store, guests see the auth pages
- Home page with main slider, popular categories and popular products
- Products, categories and brands pages
- Product details page
- Cart and wishlist
- Checkout and all orders page
- Search and pagination
- English and Arabic interface (ngx-translate)
- Server side rendering for product details and checkout
- HTTP interceptors for headers, errors and a loading spinner
- Toast messages and responsive layout

## Tech Stack

- Angular 20 (standalone components, lazy loaded routes)
- TypeScript, RxJS
- Tailwind CSS and Flowbite
- ngx-translate, ngx-toastr, ngx-spinner, ngx-pagination, ngx-owl-carousel-o
- Angular SSR with Express

## Getting Started

```bash
git clone https://github.com/IbrahimS369/Angular-Ecommerce.git
cd Angular-Ecommerce
npm install
ng serve
```

Open http://localhost:4200

Build and run the SSR server:

```bash
ng build
npm run serve:ssr:E-commerce
```

## API

Data comes from https://ecommerce.routemisr.com/api/v1/

## Structure

```
src/app/
  core/       auth, guards, interceptors, layouts, services
  features/   home, products, categories, brands, cart, wishlist, checkout, orders
  shared/     navbar, footer, card, input, pipes
```
