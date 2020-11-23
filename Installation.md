# Installation

## When you just cloned current repo

```shell
npm install && npm run dev
```

or

```shell
npm install && npm run build
```

These steps requires to create `@sapper/server` and `@sapper/app` types in src/node_modules

## Make a repository based on SENT-template

```shell
npx degit "Zimtir/SENT-template" my-app
cd my-app
```

## Make .env based on template.env

```shell
cp template.env .env
```

## Build Fontello fonts and icons
```shell
npm run fontello
```
