# Swiggy React Clone (No Database)

A food-ordering UI demo with a hard-coded menu. Add meals to the cart, change quantities, and see the total. The cart resets on reload. There is no database, payment flow, or live ordering: the **Order** button does not submit anything.

## Run locally

With Node.js and npm installed, run from the repository root:

```sh
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000).

If `npm start` fails with `ERR_OSSL_EVP_UNSUPPORTED` on Node.js with OpenSSL 3, the locked Webpack 4.44.2 needs the legacy provider. In a POSIX-compatible shell, retry with this temporary workaround for the start command only:

```sh
NODE_OPTIONS=--openssl-legacy-provider npm start
```
