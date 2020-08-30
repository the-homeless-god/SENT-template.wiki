## Useful commands 

### Installation commands

[Installation wiki](https://github.com/Zimtir/SENT-template/wiki/Installation)

### Running the project without Docker

However you get the code, you can install dependencies and run the project in development mode with:

```shell
cd my-app
npm install # or yarn
npm run dev
```

Open up [localhost:3000](http://localhost:3000) and start clicking around.

Consult [sapper.svelte.dev](https://sapper.svelte.dev) for help getting started.

## Docker

[Docker wiki](https://github.com/Zimtir/SENT-template/wiki/Docker)

## Formatter usage

```shell
# TypeScript/JavaScript/Svelte files
npm run prettier

# TypeScript files
npm run prettier:typescript

# JavaScript files
npm run prettier:javascript

# Svelte files
npm run prettier:svelte
```

## Linter usage

```shell
# run the linting
npm run eslint

# show configuration of ESLint
# may be useful at pipeline usage
npm run eslint:dump

# fix code by ESLint
npm run eslint:fix
```

## Storybook usage

```shell
# run the storybook
npm run storybook
```

## Fontello usage

```shell
# any new icons can be added by update of fontello.config.json
# all icons placed at http://fontello.com/

# build icons & fonts based on fontello.config.json
npm run build
```

## Update packages

```shell
# show all packages that can be updated
npm run update:pull

# increase and install versions of packages
npm run update:install
```