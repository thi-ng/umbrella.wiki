Unless otherwise mentioned in the readme of a specific example project, the following instructions are valid for all browser examples included in this repo:

To avoid having to install duplicates of the various dev dependencies for each project, it's best to first build the entire mono repo **once** (takes about 2 mins) and then not require a separate `yarn install` for each example:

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

## Dev version

`yarn start` launches [ParcelJS](https://github.com/parcel-bundler/parcel) in development mode and automatically opens the example in your browser. Most examples also have a simple [Hot module replacement](https://parceljs.org/hmr.html) handler defined.

## Production version

`yarn build` executes Parcel in production mode, producing minified outputs in the example's `/out` directory.

Alternatively, you can run the `build-examples` script from the root dir of the repo:

```bash
scripts/build-examples hdom-basics [...others]
```

The only difference is that several post-processing steps are performed (e.g. gzipping outputs etc.)