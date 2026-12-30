<a href="https://eolas.cloud"><img src="images/banner.svg" alt="Eolas Cloud: AI that does the job the same way, every time." width="100%"></a>

<p align="center">
  <a href="https://eolas.cloud"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="https://eolas.cloud/docs/"><b>Docs</b></a> &nbsp;·&nbsp;
  <a href="https://eolas.cloud/store/"><b>Workflow store</b></a> &nbsp;·&nbsp;
  <a href="https://www.youtube.com/@eolascloud"><b>YouTube</b></a> &nbsp;·&nbsp;
  <a href="https://www.instagram.com/eolas.cloud"><b>Instagram</b></a>
</p>

**A prompt can answer differently every time. Code never changes, but it can't read a messy email.** Eolas Cloud connects both on one canvas: AI where the job needs judgement, exact steps for everything that has to be right, and your approval wherever you want it.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="images/workflow-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="images/workflow-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="images/workflow-dark.svg">
  <img src="images/workflow-light.svg" alt="A workflow: a new email arrives, code checks it, AI decides if it's a refund, you approve, the reply is sent." width="100%">
</picture>

## SDKs

Build the workflow once, then run it from your own code. Stream text, answer questions and hold live voice calls. All open source.

| | SDK | For |
|---|---|---|
| <picture><source media="(prefers-color-scheme: dark)" srcset="images/logo-javascript-dark.svg"><img src="images/logo-javascript-light.svg" alt="" width="24" height="24"></picture> | **[JavaScript](https://github.com/eolascloud/workflow-sdk-js)** | Websites, Node.js servers and bots |
| <picture><source media="(prefers-color-scheme: dark)" srcset="images/logo-flutter-dark.svg"><img src="images/logo-flutter-light.svg" alt="" width="24" height="24"></picture> | **[Flutter](https://github.com/eolascloud/workflow-sdk-flutter)** | Apps for phones, computers and the web, and Dart servers |
| <picture><source media="(prefers-color-scheme: dark)" srcset="images/logo-php-dark.svg"><img src="images/logo-php-light.svg" alt="" width="24" height="24"></picture> | **[PHP](https://github.com/eolascloud/workflow-sdk-php)** | Websites, Laravel and WordPress |
| <picture><source media="(prefers-color-scheme: dark)" srcset="images/logo-rust-dark.svg"><img src="images/logo-rust-light.svg" alt="" width="24" height="24"></picture> | **[Rust](https://github.com/eolascloud/workflow-sdk-rust)** | Servers, command-line tools and desktop apps |
| <picture><source media="(prefers-color-scheme: dark)" srcset="images/logo-espressif-dark.svg"><img src="images/logo-espressif-light.svg" alt="" width="24" height="24"></picture> | **[ESP32](https://github.com/eolascloud/workflow-sdk-esp32)** | Sensors, buttons, cameras and voice gadgets, with Arduino or PlatformIO |

For example, from Node.js:

```bash
npm install @eolas.cloud/workflow-sdk
```

```js
import { EolasWorkflowClient } from '@eolas.cloud/workflow-sdk';

const client = new EolasWorkflowClient({
  url: process.env.EOLAS_WORKFLOW_URL,
  secret: process.env.EOLAS_WORKFLOW_SECRET, // stays on your server
});

await client.connect();
const { finalOutput } = await client.runAndWait({ email: 'I was charged twice for order #88142' });
console.log(finalOutput);
client.close();
```

[Get your URL and secret](https://eolas.cloud/docs/live-connections#turning-it-on), or [read the full guide](https://eolas.cloud/docs/live-connections).

## Projects

Complete, open-source products made with the SDKs. Use them as they are, or as a start for your own.

<a href="https://github.com/eolascloud/eolas-chatbot-wordpress"><img src="images/project-chatbot.webp" alt="Eolas Cloud Chatbot: AI chat and live calls for WordPress and WooCommerce" width="100%"></a>

<img src="images/project-touch.webp" alt="Eolas Cloud Touch, coming soon: a small friend for your desk that talks, listens and runs your workflows, on an ESP32. White body with orange details, in its charging dock and out of it" width="100%">

## Describe a change, and Eolas Cloud makes it

Build by hand, or tell Eolas Cloud Assist what you want. It edits the workflow, explains what it did, and waits for your review.

<a href="https://eolas.cloud"><img src="images/app.webp" alt="The Eolas Cloud app: a support workflow on the canvas, with Eolas Cloud Assist adding a Slack alert for urgent messages" width="100%"></a>

## Start free

1. [Create your account](https://eolas.cloud/account#signup). No card needed.
2. Describe a job, or start from the [workflow store](https://eolas.cloud/store/).
3. Run it, and see what every step did.

Questions? [Contact support](https://eolas.cloud/support).
