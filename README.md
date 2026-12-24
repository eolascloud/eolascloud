<a href="https://eolas.cloud"><img src="images/banner.svg" alt="Eolas: AI that does the job the same way, every time." width="100%"></a>

<p align="center">
  <a href="https://eolas.cloud"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="https://eolas.cloud/docs/"><b>Docs</b></a> &nbsp;·&nbsp;
  <a href="https://eolas.cloud/store/"><b>Workflow store</b></a> &nbsp;·&nbsp;
  <a href="https://www.youtube.com/@eolascloud"><b>YouTube</b></a> &nbsp;·&nbsp;
  <a href="https://www.instagram.com/eolas.cloud"><b>Instagram</b></a>
</p>

**A prompt can answer differently every time. Code never changes, but it can't read a messy email.** Eolas connects both on one canvas: AI where the job needs judgement, exact steps for everything that has to be right, and your approval wherever you want it.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="images/workflow-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="images/workflow-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="images/workflow-dark.svg">
  <img src="images/workflow-light.svg" alt="A workflow: a new email arrives, code checks it, AI decides if it's a refund, you approve, the reply is sent." width="100%">
</picture>

## Add Eolas to your app

Build the workflow once, then run it from your own code. These are open source:

<p align="center">
  <a href="https://github.com/eolascloud/workflow-sdk-js"><picture><source media="(prefers-color-scheme: dark)" srcset="images/card-js-dark.svg"><img src="images/card-js-light.svg" alt="JavaScript SDK: live runs, voice and webhooks in any JS app" width="274"></picture></a>
  <a href="https://github.com/eolascloud/workflow-sdk-php"><picture><source media="(prefers-color-scheme: dark)" srcset="images/card-php-dark.svg"><img src="images/card-php-light.svg" alt="PHP SDK: run workflows from your server, safely" width="274"></picture></a>
  <a href="https://github.com/eolascloud/workflow-sdk-flutter"><picture><source media="(prefers-color-scheme: dark)" srcset="images/card-flutter-dark.svg"><img src="images/card-flutter-light.svg" alt="Flutter SDK: for phone, desktop and web apps, with voice" width="274"></picture></a>
  <a href="https://github.com/eolascloud/workflow-sdk-rust"><picture><source media="(prefers-color-scheme: dark)" srcset="images/card-rust-dark.svg"><img src="images/card-rust-light.svg" alt="Rust SDK: for servers, tools and desktop apps" width="274"></picture></a>
  <a href="https://github.com/eolascloud/eolas-chatbot-wordpress"><picture><source media="(prefers-color-scheme: dark)" srcset="images/card-wordpress-dark.svg"><img src="images/card-wordpress-light.svg" alt="WordPress chatbot: AI chat and live calls for your site or shop" width="274"></picture></a>
</p>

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

## Describe a change, and Eolas makes it

Build by hand, or tell Eolas Assist what you want. It edits the workflow, explains what it did, and waits for your review.

<a href="https://eolas.cloud"><img src="images/app.webp" alt="The Eolas app: a support workflow on the canvas, with Eolas Assist adding a Slack alert for urgent messages" width="100%"></a>

## Start free

1. [Create your account](https://eolas.cloud/account#signup). No card needed.
2. Describe a job, or start from the [workflow store](https://eolas.cloud/store/).
3. Run it, and see what every step did.

Questions? [Contact support](https://eolas.cloud/support).
