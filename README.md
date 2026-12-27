# Parat bakery

A 3D scroll website for a concept bakery, designed and built by Zyvenor Digital.

**Live site:** https://zyvenordigital.github.io/parat-bakery/

![Parat home page](preview.jpg)

## What it does

- A 3D cake opens into its seven layers as you scroll, then closes again by candlelight
- Visitors can blow out the candles
- A live cake designer: sponge, glaze, size, topping and a message, with the price
- Six small treats as 3D models you can turn
- The order opens as a ready-written WhatsApp message

## How it is built

One `index.html` file, with Three.js 0.170.0 stored in `vendor/`. No build step. All 3D models are made in code.

To change names, prices or colours, edit the block marked `content` in `index.html`.
To receive orders, add the bakery's number after `wa.me/`, for example `wa.me/923001234567`.

Parat is a concept bakery. The menu, prices, address and hours are samples.
