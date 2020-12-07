Unless otherwise mentioned in the readme of a specific example project, the following instructions are valid for all browser examples included in this repo:

To avoid having to install duplicates of the various dev dependencies for each project, it's best to:

- first build the entire mono repo **once** (takes approx. 5 mins on MBP2019) and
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

This way (and *without* running `yarn install` in an examples folder!), the latest versions of all thi.ng packages will be used (i.e. those stored under `/packages` in the umbrella repo root).

## Dev version

As of 2020-12-06 all examples have been updated to use [Snowpack](https://snowpack.dev) (previously we've used Parcel, but had various issues). `yarn start` launches Snowpack and its server in development mode and then automatically opens the example in your browser.

I often just run the dev server like this:

```bash
# from the repo root
(cd examples/porter-duff && yarn start)
```

## Production version

`yarn build` executes Snowpack and Webpack in production mode, producing minified outputs in the example's `/build` directory.

**Note: Temporarily not working...**

~~Alternatively, you can run the `build-examples` script from the root dir of the repo:~~

```bash
scripts/build-examples hdom-basics [...others]
```

The only difference is that several post-processing steps are performed (e.g. gzipping outputs etc.)

## Troubleshooting

Please submit an issue should you run into build problems with any of the examples.