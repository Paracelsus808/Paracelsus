# Reddit drafts

Zero-PII. Brand handle: `Paracelsus808`. Read each subreddit's self-promotion rules before posting. Lead with the engineering story. Replace placeholders. Do not add a personal name, email, phone, or location.

Suggested links:

- Repo: https://github.com/Paracelsus808/Paracelsus
- Pages (after it is enabled): https://paracelsus808.github.io/Paracelsus/
- Waitlist / storefront placeholder: `[your-gumroad-or-itch-link]`

---

## r/LocalLLaMA

**Title:** Local Token-Saver routing in front of a multi-model assistant (Ollama-friendly offload)

**Body:**

I have been working on a voice-first assistant suite where routine prompts stay local and heavier prompts route out only when they need to.

The piece I care about most is the Token-Saver path:

- Everyday requests offload to a local model, with an Ollama-friendly route.
- The UI does not ask people to micromanage models for ordinary tasks.
- Complex reasoning can still go to a stronger model when the local path is the wrong fit.
- The same routing sits under three different interfaces, so the local-first behavior is an engine concern rather than a skin.

The surrounding system is owner-paired and LAN-aware (KDE Connect for local device control). Advanced diagnostics stay in an opt-in Power Deck so the default surface does not turn into a model dashboard.

Repo and notes: https://github.com/Paracelsus808/Paracelsus

I would especially like critique on fail-closed behavior: if the local model is down, should the request queue, degrade, or ask before leaving the machine?

---

## r/cyberDeck

**Title:** Flower of Life radial wheel + hidden Power Deck on a Flipper-style phone deck

**Body:**

Building a cyberpunk deck UI called The Rose of Paracelsus.

The interaction I wanted:

- A Flower of Life radial wheel for thumb-first actions: voice, LAN pairing, local AI routing, macros.
- A dark, Flipper-inspired surface that stays sparse by default.
- A strictly opt-in Power Deck for diagnostics and deeper tools. It stays hidden until a deliberate toggle.

Under that skin is a device-agnostic core shared with two calmer companion UIs. Local Token-Saver routing and KDE Connect LAN pairing are engine features, not deck-only tricks.

If you have built radial or gesture decks, I would like notes on petal density, accidental opens, and how much status belongs on the default wheel versus the hidden deck.

Repo: https://github.com/Paracelsus808/Paracelsus

---

## r/selfhosted

**Title:** KDE Connect LAN pairing with a plain-language heads-up when a VPN hides the phone

**Body:**

A recurring self-hosted annoyance: local pairing works until a VPN comes up, then the phone silently disappears from the LAN.

I am building a small assistant suite that treats that as a UX problem, not just a networking footnote:

- Device control prefers KDE Connect on the local network.
- If a VPN is hiding the phone from LAN peers, the app says so in one sentence: "Your VPN is hiding your phone from the local network."
- It offers a jump to settings and a short explanation of Allow LAN and split tunneling.
- Deeper network diagnostics stay behind an opt-in power layer.

The same core also does local Token-Saver model routing, so ordinary assistant work can stay on hardware you control.

Repo: https://github.com/Paracelsus808/Paracelsus

Curious how others handle the VPN-plus-LAN case in self-hosted phone/desktop setups.

---

## r/privacy

**Title:** Local-first assistant routing, LAN pairing, and VPN warnings that do not try to scare you

**Body:**

Privacy notes from a project I am building under the handle Paracelsus808.

Design choices:

- Routine assistant prompts can offload to local models (Token-Saver routing, Ollama-friendly).
- Device pairing prefers the local network via KDE Connect rather than a cloud relay.
- Advanced diagnostics are opt-in and hidden by default.
- If a VPN blocks LAN discovery, the warning is plain and calm: "Your VPN is hiding your phone from the local network." No fake urgency, no dark-pattern panic.
- The public landing page is a single static file with no forms, no trackers, and no third-party scripts.

This is not a finished audit or a threat model. It is a product direction: keep ordinary work local when possible, explain network side effects in everyday language, and keep power tools behind a deliberate toggle.

Repo: https://github.com/Paracelsus808/Paracelsus

Feedback welcome on what a privacy-minded user would still want disclosed before trusting local routing and LAN pairing.
