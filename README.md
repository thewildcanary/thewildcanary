# Wild Canary, LLC

**AI-assisted software, web tools, and creative engineering experiments.**
Bristol, Rhode Island

Wild Canary builds small, focused software: browser tools that keep your data on your own device, and extensions that organize everyday work. Much of it is designed, written, and tested with AI assistance, then reviewed before release.

## Projects

| Project | What it is | Stack |
|---|---|---|
| [**PromptShelf**](https://github.com/thewildcanary/promptshelf) | Chrome extension (Manifest V3) that organizes ChatGPT, Claude, and Grok chats into folders and keeps a reusable prompt library with `{{variable}}` placeholders. 100% local storage. | JavaScript, Chrome Extensions MV3 |
| [**BrowserTools**](https://github.com/thewildcanary/browsertools) | Static site of client-side PDF, image, CSV/JSON, and calculator tools. Files are processed in the browser and never uploaded. | JavaScript, esbuild, pdf-lib, pdf.js |
| [**Quantum Casino**](https://github.com/thewildcanary/quantum-casino) | Play-money social casino web app with eleven games across four rooms, using live quantum random numbers and labeled honestly when a local cryptographic fallback is used. Virtual chips have no cash value. | JavaScript, Node.js, Netlify Functions |
| [**Cox Boxing**](https://github.com/thewildcanary/cox-boxing) | Standalone installable play-money arcade boxing game, the arena game from Quantum Casino. Each device gets 3 free bouts, then a one-time $5 unlock. Virtual chips have no cash value. Play it at [wc-cox-boxing.netlify.app](https://wc-cox-boxing.netlify.app). | JavaScript, PWA, Netlify Functions |

## How we build

- **Local-first where possible.** PromptShelf and BrowserTools do their work in the browser; inputs and files stay on the device.
- **Tested.** Each project ships with an automated test suite (`npm test`).
- **Honest labeling.** Interfaces say plainly what they do and where data goes.

## Contact

Wild Canary, LLC · Bristol, RI · [Wild_Canary@anoutsideronthehorizon.com](mailto:Wild_Canary@anoutsideronthehorizon.com)
