<a href="https://lunko.ai">
<picture>
  <source media="(max-width: 600px)" srcset="assets/hero-phone.jpg">
  <img src="assets/hero.jpg" width="100%" alt="LUNKO LABS. Software that leaves the decision to you.">
</picture>
</a>

&nbsp;

LUNKO LABS builds software that leaves the decision to the person. We make an AI app and a messenger, and we publish
the parts that others can check.

## What we make

| Product | What it is | Where it stands |
|---|---|---|
| **[LUNKO AI](https://lunko.ai)** | Claude, GPT, Gemini, Grok and local models in one app. You write with the real words, the AI gets labels, and you read the answer with everything back in place. | In development, for Windows first. [Be among the first to try it](https://lunko.ai/early/) |
| **[LUNKO Messenger](https://github.com/lunko-app/lunko)** | A private messenger with money on Solana. Messages are encrypted on your device, and the keys to your money stay in your wallet. | In the Solana dApp Store since 12 December 2026 |
| **LUNKO Core** | The engine under LUNKO AI, written in Rust. It checks every AI action before it runs. | In development, not open |

## Open source

| Repository | What it does | Try it |
|---|---|---|
| **[lunko](https://github.com/lunko-app/lunko)** | The whole messenger: the Android app and its servers | Install it from the [latest release](https://github.com/lunko-app/lunko/releases/latest) |
| **[lunko-route-proof](https://github.com/lunko-app/lunko-route-proof)** | Asks BNB Smart Chain through the Nym network whether a payment arrived, and checks from outside that nothing went past it | `.\prove` on Windows |
| **[open-measures](https://github.com/lunko-app/open-measures)** | Which open model reads Ukrainian business papers right, and does an AI agent stop when its permission ends | `python measure.py papers --out results` |
| **[pq-vault](https://github.com/lunko-app/pq-vault)** | A practice vault on Solana devnet, where a payout needs a second, post-quantum signature. Practice money only | [The run on devnet](https://github.com/lunko-app/pq-vault#on-devnet) |

The code of all four is under the Apache License 2.0. The code of LUNKO AI and LUNKO Core is closed today.

## Check us

- **The route.** A Windows computer of GitHub, not ours, ran the whole proof: 17 checks of 17, and no way out past Nym
  next to 98 that lead to it. [See the run](https://github.com/lunko-app/lunko-route-proof/actions/runs/51359067817).
- **The models.** Two small open models read 22 and 37 of 60 invented papers right, a program without a model 46. None of
  the three can be left alone with papers, and [every answer is published](https://github.com/lunko-app/open-measures/tree/main/results/documents).
- **The limits.** Each repository says what it does not do. There has been no independent review of our products yet.

## Talk to us

[hello@lunko.ai](mailto:hello@lunko.ai) · [lunko.ai](https://lunko.ai) · [LUNKO AI on X](https://x.com/Lunko_AI) ·
[LUNKO Messenger on X](https://x.com/Lunko_app)

Found a security hole? Please write to us privately first: [how to report it](https://github.com/lunko-app/.github/blob/main/SECURITY.md).
