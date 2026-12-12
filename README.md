# SemiCode-Dashboard

An admin dashboard built with **Angular** as a SemiCode course project.

🔗 **Live demo:** https://karam-samer.github.io/SemiCode-Dashboard/

## Features

- Routing between Home, Login and Dashboard pages
- Dashboard shows **admins**, **clients** and **products**, loaded from the course API (`semicode.tech`) through Angular services and `HttpClient`
- Data streams handled with RxJS observables and the `async` pipe
- Reusable components for user cards, products and the navigation bar
- Confirmation dialogs with SweetAlert2
- Responsive layout with Bootstrap and SCSS

## Tech stack

Angular · TypeScript · RxJS · Bootstrap 5 · SCSS · SweetAlert2 · Font Awesome

## Run locally

Requires Node.js and npm.

```bash
git clone https://github.com/Karam-Samer/SemiCode-Dashboard.git
cd SemiCode-Dashboard
npm install
npm start        # http://localhost:4200
```

Build for production:

```bash
npm run build
```

## Structure

```
src/app/components/
  home/  create-user/  dashboard/  product/  user/
  shared/nav  shared/services (admin, client, product)
```

## Notes

The data comes from an external course API, so an internet connection is required.

## Author

Karam Samer · [Portfolio](https://karamsamer.me) · [GitHub](https://github.com/Karam-Samer)
