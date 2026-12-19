# Show HN draft

Zero-PII. Brand handle: `Paracelsus808`. Replace placeholder links before posting. Do not add a personal name, email, phone, or location.

## Title

Show HN: Paracelsus – one device-agnostic core, three UIs, local Token-Saver routing

## URL

https://github.com/Paracelsus808/Paracelsus

If a live demo or GitHub Pages build is up, you can use that instead:

https://paracelsus808.github.io/Paracelsus/

## First comment

I have been building a small suite around one constraint: the engine should stay the same even when the interface should not.

Paracelsus, Willow Pro, and Nexari Dad share a unified, device-agnostic core. The first is a Flipper-style power deck with a Flower of Life radial wheel. The second is a frosted-glass workspace with native-style `NavigationSplitView` sidebars. The third is calmer Android-made-easier help, written so network warnings never sound like a scam.

Architecture notes, in case they are useful:

- **Unified core.** Voice-first control and owner-paired device state live below the UI layer, so desktop and mobile can share the same engine without vendor lock-in.
- **Token-Saver local routing.** Routine prompts offload to local models, including an Ollama-friendly path. Heavier work routes to the model that fits, instead of sending every request through the most expensive path.
- **KDE Connect LAN pairing.** Device control stays on the local network when it can. No extra cloud relay is required for the common case.
- **Opt-in Power Deck.** Diagnostics, overrides, and deeper tools stay hidden until a deliberate toggle. The default surface stays quiet.
- **Calm VPN/LAN UX.** If a VPN hides the phone from the local network, the apps say that in plain language: "Your VPN is hiding your phone from the local network." Then they offer a jump to settings and a short note on Allow LAN and split tunneling. Full diagnostics stay in the opt-in layer.

This is early. The repo currently holds the product framing, store copy, and launch materials. I am looking for architecture feedback more than launch applause: where local routing should fail closed, how LAN pairing should behave when a VPN is up, and whether the three-UI split is the right way to keep power tools from leaking into everyday use.

Repo: https://github.com/Paracelsus808/Paracelsus

— Paracelsus808
