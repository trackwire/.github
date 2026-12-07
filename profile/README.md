<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/images/banner/dark/banner.svg">
    <img alt="Trackwire: one event, every analytics service, consent first" src="./assets/images/banner/light/banner.svg">
  </picture>
</p>

**Driver-based, consent-aware analytics tracking for the browser, with first-class Nuxt support.**

Dispatch an event once. Every installed driver turns it into its own service's event, and a driver's scripts and listeners stay silent until the visitor grants its consent category.

```ts
tracker.dispatch('checkout.purchase', { value: 42, transactionId: 'order-1' });
// Google Analytics: purchase · Meta Pixel: Purchase · TikTok Pixel: Purchase · Umami: checkout.purchase
```

### Packages

| Package | Description | Version |
|---|---|---|
| [`@trackwire/core`](https://github.com/trackwire/core) | Tracker, dispatcher, event catalog, consent manager | [![npm](https://img.shields.io/npm/v/@trackwire/core?label=&color=0d9488)](https://www.npmjs.com/package/@trackwire/core) |
| [`@trackwire/nuxt`](https://github.com/trackwire/nuxt) | Nuxt module | [![npm](https://img.shields.io/npm/v/@trackwire/nuxt?label=&color=0d9488)](https://www.npmjs.com/package/@trackwire/nuxt) |
| [`@trackwire/google-analytics`](https://github.com/trackwire/google-analytics) | Google Analytics and Google Tag Manager driver | [![npm](https://img.shields.io/npm/v/@trackwire/google-analytics?label=&color=0d9488)](https://www.npmjs.com/package/@trackwire/google-analytics) |
| [`@trackwire/meta-pixel`](https://github.com/trackwire/meta-pixel) | Meta Pixel driver | [![npm](https://img.shields.io/npm/v/@trackwire/meta-pixel?label=&color=0d9488)](https://www.npmjs.com/package/@trackwire/meta-pixel) |
| [`@trackwire/tiktok-pixel`](https://github.com/trackwire/tiktok-pixel) | TikTok Pixel driver | [![npm](https://img.shields.io/npm/v/@trackwire/tiktok-pixel?label=&color=0d9488)](https://www.npmjs.com/package/@trackwire/tiktok-pixel) |
| [`@trackwire/umami`](https://github.com/trackwire/umami) | Umami driver | [![npm](https://img.shields.io/npm/v/@trackwire/umami?label=&color=0d9488)](https://www.npmjs.com/package/@trackwire/umami) |
| [`@trackwire/consentos`](https://github.com/trackwire/consentos) | ConsentOS consent driver | [![npm](https://img.shields.io/npm/v/@trackwire/consentos?label=&color=0d9488)](https://www.npmjs.com/package/@trackwire/consentos) |
| [`@trackwire/capacitor`](https://github.com/trackwire/capacitor) | Capacitor integration: App Tracking Transparency and platform parameter | [![npm](https://img.shields.io/npm/v/@trackwire/capacitor?label=&color=0d9488)](https://www.npmjs.com/package/@trackwire/capacitor) |

### Get started

- **Nuxt:** start from [`@trackwire/nuxt`](https://github.com/trackwire/nuxt#readme).
- **Any other framework:** start from [`@trackwire/core`](https://github.com/trackwire/core#quick-start-without-a-framework).
- **Another service:** [write a driver](https://github.com/trackwire/core#writing-a-driver) in a few dozen lines.

<sub>MIT licensed.</sub>
