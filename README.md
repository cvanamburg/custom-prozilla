# custom-prozilla
Let's build a custom Prozilla portfolio by starting with a minimal example. Here are the steps we're going to follow:
1. Install the whole ProzillaOS project so we have references for modifying the portfolio. For example, maybe we want to compare config files between portfolios that do and don't have a blog.
2. Install ProzillaOS minimal boilerplate for a portfolio.
3. Modify that boilerplate to match our goals.


# Installing ProzillaOS

1. Clone the repo
```sh
git clone https://github.com/prozilla-os/ProzillaOS.git ProzillaOS
cd ProzillaOS
```

2. Install package manager
```sh
npm install pnpm -g
```

3. Install packages
```sh
pnpm install
```

4. Build packages
```sh
pnpm run packages:build
```

5. Launch local server at [localhost:3000](localhost:3000)
```sh
pnpm start
```



# Installing Portfolio Boilerplate

We'll be downloading boilerplate code for working with the [`prozilla-os`][github] library. It uses React, Vite and TypeScript. This code is found in the repo [ProzillaOS-boilerplate](https://github.com/prozilla-os/ProzillaOS-boilerplate/tree/main).

## Getting started

Requirements: **Node.js**

1. Clone the repo
```sh
git clone https://github.com/prozilla-os/ProzillaOS-boilerplate.git prozilla-os
cd ./prozilla-os
```

2. Install packages
```sh
npm install
```

3. For our case, we're going to want to explicitly install prozilla
```sh
npm install prozilla-os
```

4. Then, we can start the local server
```sh
npm run dev
```

Your website will be available at [localhost:3000][localhost].

## Project structure

This is an overview of the most important files and folders in this project.

```
.
├── /public  ———————————  Static assets (favicons, images, fonts, ...)
│
├── /src
│   ├── /components  ———————  React components
│   │   └── App.tsx  ———————————  App component that renders the ProzillaOS component with optional configs
│   ├── /config  ———————————  Config files for ProzillaOS
│   ├── /styles  ———————————  Stylesheets
│   │   └── index.css  —————————  Global stylesheet
│   ├── /types  ————————————  TypeScript types
│   └── index.tsx  —————————  Main entry point that renders the app
│
├── eslint.config.js  ——  Linting configurations
├── index.html  ————————  HTML file containing metadata and a link to the main script
├── package.json  ——————  Project metadata and dependencies
├── README.md  —————————  You are here
├── tsconfig.json  —————  TypeScript configurations
└── vite.config.ts  ————  Vite configurations
```

## Scripts

- `npm run dev` - Starts the Vite development server at [localhost:3000][localhost].
- `npm run build` - Compiles the project using TypeScript and bundles all files into the `dist` folder.
- `npm run lint` - Runs a linter on all .ts and .tsx files.
- `npm run preview` - Previews the build in the `dist` folder on a local web server at [localhost:3000][localhost].


# Modifications

Finally, let's make some structured modifications to the boilerplate code to fit our purposes.




## Links

- [Website/demo][website]
- [Docs][docs]
- [GitHub][github]
- [npm][npm]

[website]: https://os.prozilla.dev/
[docs]: https://os.prozilla.dev/docs
[github]: https://github.com/prozilla-os/ProzillaOS/tree/convert-to-monorepo/packages/prozilla-os
[npm]: https://www.npmjs.com/package/prozilla-os
[localhost]: http://localhost:3000/
