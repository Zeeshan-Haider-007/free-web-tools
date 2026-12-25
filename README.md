# Free web tools

Small browser tools for online sellers, freelancers and web developers, made by [Zeeshan Haider](https://zeshanhaider.com/), web designer and developer, n8n and GoHighLevel expert.

Each folder holds one `index.html` with everything inside it: no build step, no sign-up, no tracking. What you type stays in your browser. One tool, audio to text, downloads a speech model first ([details below](#audio-to-text-what-it-downloads)).

The hosted versions, with guides and FAQs, are at **[zeshanhaider.com/tools](https://zeshanhaider.com/tools/)**.

## Selling and freelancing

| Tool | What it does | Hosted |
|---|---|---|
| [eBay fee & profit calculator](ebay-fee-calculator/) | Final value fees, ad fees and profit per sale | [Open](https://zeshanhaider.com/tools/ebay-fee-calculator/) |
| [Etsy fee & profit calculator](etsy-fee-calculator/) | Listing, transaction, processing and Offsite Ads fees, with profit per sale | [Open](https://zeshanhaider.com/tools/etsy-fee-calculator/) |
| [PayPal fee calculator](paypal-fee-calculator/) | Fees on any payment, or what to ask for to receive a set amount | [Open](https://zeshanhaider.com/tools/paypal-fee-calculator/) |
| [Fiverr fee calculator](fiverr-fee-calculator/) | What a seller keeps after fees and withdrawal costs, and what the buyer pays | [Open](https://zeshanhaider.com/tools/fiverr-fee-calculator/) |
| [Profit margin & markup calculator](profit-margin-markup-calculator/) | Margin, markup and price from cost | [Open](https://zeshanhaider.com/tools/profit-margin-markup-calculator/) |
| [Time zone converter](time-zone-converter/) | Up to six cities on one draggable timeline, the best time to call, and a link to share | [Open](https://zeshanhaider.com/tools/time-zone-converter/) |

Marketplace fees change. Each calculator says when its rates were checked.

## CSS and design

| Tool | What it does | Hosted |
|---|---|---|
| [CSS clamp() generator](css-clamp-generator/) | Fluid font sizes and spacing between two screen widths | [Open](https://zeshanhaider.com/tools/css-clamp-generator/) |
| [px to rem converter](px-to-rem-converter/) | Converts a value or a whole CSS snippet at any root size | [Open](https://zeshanhaider.com/tools/px-to-rem-converter/) |
| [CSS clip-path generator](css-clip-path-generator/) | Polygon shapes you edit by dragging | [Open](https://zeshanhaider.com/tools/css-clip-path-generator/) |
| [CSS box-shadow generator](css-box-shadow-generator/) | Layered shadows with presets | [Open](https://zeshanhaider.com/tools/css-box-shadow-generator/) |
| [CSS gradient generator](css-gradient-generator/) | Linear and radial gradients | [Open](https://zeshanhaider.com/tools/css-gradient-generator/) |
| [Color contrast checker](color-contrast-checker/) | WCAG 2.2 AA and AAA, and the nearest color that passes | [Open](https://zeshanhaider.com/tools/color-contrast-checker/) |
| [SVG sparkline generator](svg-sparkline-generator/) | Small trend charts as SVG or CSS | [Open](https://zeshanhaider.com/tools/svg-sparkline-generator/) |

## Audio

| Tool | What it does | Hosted |
|---|---|---|
| [Audio to text](audio-to-text/) | Speech to text in almost 100 languages. Edit it, then save TXT, SRT or VTT | [Open](https://zeshanhaider.com/tools/audio-to-text/) |

## Using a tool

Download the folder you want and open its `index.html`, or put it on your own site.

## Audio to text: what it downloads

This copy runs the speech model in your browser, so your audio is never uploaded. The hosted version runs on Cloudflare instead and needs no download.

The first time you press Transcribe it fetches code and a model: about 110, 330 or 590 MB depending on the setting. The browser keeps them for next time.

- [Transformers.js](https://github.com/huggingface/transformers.js) by Hugging Face (Apache-2.0), from jsDelivr
- [Whisper](https://github.com/openai/whisper) by OpenAI (MIT), converted by the [ONNX Community](https://huggingface.co/onnx-community), from Hugging Face

Recording from the microphone needs `https://` or `localhost`, so serve the folder (for example `npx serve audio-to-text`) rather than opening the file directly.

## Licence

MIT, see [LICENSE](LICENSE). A link back is appreciated but not required.
