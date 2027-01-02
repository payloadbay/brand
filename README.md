<p align="center">
  <a href="https://payloadbay.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/payloadbay/brand/master/dist/logo/payloadbay-logo-dark-transparent.svg">
      <img src="https://raw.githubusercontent.com/payloadbay/brand/master/dist/logo/payloadbay-logo-transparent.svg" alt="Payload Bay" width="420">
    </picture>
  </a>
</p>

<p align="center">
  <strong>Logos, colors and the brand guide for Payload Bay</strong>
</p>

<p align="center">
  <a href="https://github.com/payloadbay/brand/actions/workflows/brand-assets.yml"><img src="https://img.shields.io/github/actions/workflow/status/payloadbay/brand/brand-assets.yml?branch=master&style=flat-square&label=assets&labelColor=09182B" alt="Brand asset checks on master"></a>
</p>

<p align="center">
  <a href="https://payloadbay.dev"><strong>Website</strong></a>
  &nbsp;·&nbsp;
  <a href="BRAND.md"><strong>Brand guide</strong></a>
  &nbsp;·&nbsp;
  <a href="dist"><strong>Files</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/payloadbay/payloadbay"><strong>Payload Bay</strong></a>
  &nbsp;·&nbsp;
  <a href="https://donate.payloadbay.dev"><strong>Donate</strong></a>
</p>

# Payload Bay brand

[Payload Bay](https://github.com/payloadbay/payloadbay) is an open-source webhook gateway: it receives webhooks, stores them and delivers them to your app, even if the app is offline or has no public address.

> A safe landing place for every event.
>
> Receive instantly. Deliver reliably.

<table>
  <tr>
    <td width="50%" align="center"><img src="dist/logo/payloadbay-logo-light-rounded.svg" alt="Payload Bay logo on white" width="360"></td>
    <td width="50%" align="center"><img src="dist/logo/payloadbay-logo-dark-rounded.svg" alt="Payload Bay logo on navy" width="360"></td>
  </tr>
  <tr>
    <td align="center"><img src="dist/icon/payloadbay-icon-light-rounded.svg" alt="Payload Bay icon on white" width="96"></td>
    <td align="center"><img src="dist/icon/payloadbay-icon-dark-rounded.svg" alt="Payload Bay icon on navy" width="96"></td>
  </tr>
</table>

## Use the logo

Read [`BRAND.md`](BRAND.md) first. It covers the name, approved claims, which logo to use where, colors, typography, clear space, minimum sizes, misuse and the brand voice.

Then take a finished file from [`dist`](dist):

| Folder                         | Contents                                                    | PNG sizes                     |
| ------------------------------ | ----------------------------------------------------------- | ----------------------------- |
| [`dist/logo`](dist/logo)       | The complete logo: the mark with the Payload Bay wordmark   | 512, 1024 and 2048 px wide    |
| [`dist/mark`](dist/mark)       | The mark alone, on a transparent canvas                     | 64, 128, 256, 512 and 1024 px |
| [`dist/icon`](dist/icon)       | The mark as an application icon                             | 64, 128, 256, 512 and 1024 px |
| [`dist/favicon`](dist/favicon) | `favicon.ico`, an SVG, and PNGs from the light rounded icon | 16, 32 and 48 px              |
| [`dist/palette`](dist/palette) | SVG swatches of the brand colors                            |                               |

Everything is available as SVG too. Logos and icons come in these variants:

| Variant                 | Background  | Shape             | Artwork        |
| ----------------------- | ----------- | ----------------- | -------------- |
| Original                | Transparent | Original canvas   | Navy and blue  |
| Transparent             | Transparent | No added padding  | Navy and blue  |
| Dark transparent        | Transparent | No added padding  | White and blue |
| Transparent padded      | Transparent | 12.5% padding     | Navy and blue  |
| Dark transparent padded | Transparent | 12.5% padding     | White and blue |
| Light panel or square   | White       | Square corners    | Navy and blue  |
| Light rounded           | White       | 22% corner radius | Navy and blue  |
| Dark panel or square    | Navy        | Square corners    | White and blue |
| Dark rounded            | Navy        | 22% corner radius | White and blue |

Use a panel, square or rounded variant when you don't know the background. The transparent ones need enough contrast around them.

## Change the assets

Files in `dist` are generated, so never edit them by hand. Edit the sources in [`src/assets`](src/assets) instead:

- [`payloadbay-logo.svg`](src/assets/payloadbay-logo.svg): the complete logo
- [`payloadbay-mark.svg`](src/assets/payloadbay-mark.svg): the mark without text
- [`brand-palette.json`](src/assets/brand-palette.json): logo navy, accent blue and white

Then generate and check the files again:

```sh
bun install
bun run assets:generate
bun run assets:check
```

## Product and design references

- [`PRODUCT.md`](PRODUCT.md): what the product is for, who uses it and its personality
- [`DESIGN.md`](DESIGN.md): colors, typography, spacing, shapes, elevation and UI guidance
- [`theme.css`](theme.css): the stylesheet for applications, exported from the [Payload Bay HeroUI design system](https://heroui.pro/ds/8f0da332-3e6b-432a-be89-469be673b68b)

`PRODUCT.md` and `DESIGN.md` are exports from the theme builder and keep its structure, including the SVG data in `PRODUCT.md`. A newer export differs from them, so don't replace them without a review.

Import `theme.css` after the Tailwind, HeroUI base and HeroUI Pro styles, and set `data-theme="light"` or `data-theme="dark"`. Load Inter in your application. The file holds the customized variables only; the base tokens come from the installed HeroUI styles. A copy in an application must name its source and match this file.

## Contributing

Read [`CONTRIBUTING.md`](CONTRIBUTING.md) before you change the brand sources. The general [contribution guidelines](https://github.com/payloadbay/.github/blob/master/CONTRIBUTING.md) apply as well.

## License and trademarks

Terms for the Payload Bay name and visual identity have not been published yet. A software license does not give permission to use the name, logo or mark.
