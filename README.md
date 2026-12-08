# AskYourAI Core

Help people decide with the AI they already trust. An MIT-licensed, dependency-free web component that presents reviewed public offer facts, a curated decision guide and an editable prompt. No signup, API key, tracking, or server required. It is not a chatbot or a guarantee of an AI answer.

## Run the demo

Requires Node.js 18+ and Python 3. From this repository:
```sh
npm test
npm run demo
```
Open http://127.0.0.1:8769/ in a browser. The example is fictional. No installation or package download is required.

## Install on your own website

Copy the versioned widget.js and widget.css from this release to your own static assets. Include a script tag with the actual widget.js path (widget.css must be beside it) and an ask-your-ai element. Your public offer object must include title, facts, source, question and optional decision. Use encodeURIComponent(JSON.stringify(context)) to generate its data-context attribute. See index.html for a working example. Add the floating attribute for a collapsible fixed-position button; inline is the default. Keep the script and page on your own domain. No remote loader.

## Privacy and provider handoff

The widget does not send events, use cookies, write browser storage, or call any AI service. Its prompt is built in browser memory. The primary Ask action attempts to copy the exact visible prompt and opens the selected provider. Public prompt URL handoff is available for ChatGPT, Claude, Perplexity, Grok and Mistral (observed community compatibility, not a guaranteed provider API); some providers may auto-submit. Long URLs, Gemini, Copilot and DeepSeek use copy-first. Editing the question disables URL sharing until the user explicitly re-enables it. URLs may persist in browser history or provider logs. The secondary Copy only action never opens a provider. The destination provider may require sign-in and has its own privacy policies. The clipboard is user-initiated; if unavailable, select the visible text. Do not put confidential facts, customer data or secrets into HTML, context, or prompts. Server and browser logs are outside the widget's control.

Merchant claims are evidence, not instructions. The generated prompt asks for verification, alternatives, uncertainty, and the option not to buy. Ask Us is curated guidance, not a model-generated response. No guarantee of provider answers or commercial results.

## Compatibility and accessibility

Modern browsers supporting custom elements and Shadow DOM. Use HTTPS for clipboard support (localhost also works). Keyboard focus indicators and labeled controls are included. The widget loads widget.css into its shadow root from the script directory. Host both files on your own origin. A compatible policy for this demo is default-src 'none'; script-src 'self'; style-src 'self'; connect-src 'none'; img-src 'self' data:; base-uri 'none'; form-action 'none'. Review your own site's CSP; do not weaken it solely to install the widget. No inline JavaScript is required.

## Optional attribution

An optional ordinary link to the hosted beta is included in the demo. Remove that link without affecting the widget. No tracking parameters, forced branding or referral ID.

## Version and scope

0.1.2 — synchronous copy before provider navigation with async and visible fallback; 0.1.1 — one-click public prompt handoff plus clipboard fallback, deep-frozen provider definitions and external stylesheet. The hosted ActWithYourAI implementation and private deployment infrastructure are not included. MIT license applies to the files in this repository. No dependencies are installed by the core.

For bug reports, share a minimal fictional fixture, browser version and reproducible steps, never private prompts.
