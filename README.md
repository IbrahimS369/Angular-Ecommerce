# Angular E-Commerce

An online store I built with Angular. It uses the Route Academy e-commerce API for products, cart and orders.

## What you can do

- Register, log in, and reset your password
- Browse products, categories and brands
- Open a product to see its details
- Add products to the cart or the wishlist
- Checkout and see your past orders
- Search and use pagination
- Switch the site between English and Arabic

Pages are protected with route guards, so you need to log in to see the store.

## Built with

Angular 20, TypeScript, RxJS, Tailwind CSS and Flowbite. I also used ngx-translate for the languages, ngx-toastr for messages and ngx-spinner for loading. The product details and checkout pages use server side rendering.

## Run it on your machine

```bash
git clone https://github.com/IbrahimS369/Angular-Ecommerce.git
cd Angular-Ecommerce
npm install
ng serve
```

Then open http://localhost:4200

## API

https://ecommerce.routemisr.com/api/v1/

## Folders

- `core`: auth, guards, interceptors, layouts and services
- `features`: home, products, categories, brands, cart, wishlist, checkout and orders
- `shared`: navbar, footer, product card and pipes
