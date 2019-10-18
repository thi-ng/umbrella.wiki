Unless otherwise mentioned in the readme of a specific example project, the following instructions are valid for all browser examples included in this repo:

To avoid having to install duplicates of the various dev dependencies for each project, it's best to:

- first build the entire mono repo **once** (takes about 2 mins) and
- then not require a separate `yarn install` for each example

```bash
git clone https://github.com/thi-ng/umbrella.git

# first build the entire mono-repo
yarn install
yarn build

# then run example
cd umbrella/examples/<example>
yarn start

# or build production version
yarn build
```

This way (and *without* running `yarn install` in an examples folder), the latest versions of all thi.ng packages will be used (i.e. those stored under `/packages` in the umbrella repo root).

## Dev version

`yarn start` launches [ParcelJS](https://github.com/parcel-bundler/parcel) in development mode and automatically opens the example in your browser. Most examples also have a simple [Hot module replacement](https://parceljs.org/hmr.html) handler defined.

I often just run the dev server like this:

```bash
# from the repo root
(cd examples/porter-duff && yarn start)
```

## Production version

`yarn build` executes Parcel in production mode, producing minified outputs in the example's `/out` directory.

Alternatively, you can run the `build-examples` script from the root dir of the repo:

```bash
scripts/build-examples hdom-basics [...others]
```

The only difference is that several post-processing steps are performed (e.g. gzipping outputs etc.)

Alternatively, some (not all) examples incl. build config for `webpack`, which generally seems more reliable / less error prone (see section below). The can be built like:

```bash
# from the repo root
(cd examples/porter-duff && yarn build:webpack)
```

Note, that these webpack configs are very bare bones and do not create an output version of the `index.html`...

## Troubleshooting

Due to [an issue with Parcel's tree shaking implementation](https://github.com/parcel-bundler/parcel/issues/2513) the following examples (possibly more) produce corrupted outputs in their minified versions built with Parcel:

- geom-knn
- geom-tessel
- gesture-analysis
- hdom-canvas-shapes
- hdom-class
- xml-converter

A possible current workaround is to use WebPack instead of Parcel. Most of the problematic examples have been updated to add a `yarn build:webpack` command, but you could also try to build manually like so (webpack packages have been temporarily added as devDependencies to the mono repo itself, so are available for all examples if the initial instructions above have been followed):

```bash
# from the umbrella root dir
(cd examples/<example>/ && \
  ../../node_modules/.bin/webpack-cli \
  --entry ./src/index.ts \
  --resolve-extensions .js,.ts \
  --module-bind ts=ts-loader \
  --output out/index.min.js \
  --mode production)
```

Note: This will only build the JS file in the `/out` folder, but **not** create/transform the wrapper HTML file...