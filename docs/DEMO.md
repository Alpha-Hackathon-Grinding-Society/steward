# Demo video: script, shots and publishing

**Target:** 2:45–2:55 (the limit is 3:00). The title is "Steward: your money rules run themselves | Reactive Network".

**The idea.** Open on the result: money saving itself in about 1.5 seconds. Then the problem, then the three rules, each shown working on-chain. The Guardian's full cycle on **mainnet** is the emotional peak. End with proof anyone can check.

**Why it works with judges:**
- real numbers on screen;
- every sped-up wait labelled;
- every claim backed by a transaction they can open.

Every scene has a **fallback** of real on-chain hashes, so a failed live take never blocks the video.

## The finished video: the story cut (made automatically, 2026-11-30)

The submission video, `steward-demo-story.mp4`, runs **2:48** at 1080p. It tells the story in eight parts, and a tracker at the top of the screen (`HOOK · INTRO · PROBLEM · RESEARCH · SOLUTION · DEMO · TAKEAWAY · NEXT`) lights the current one. The voice is "Chris" from ElevenLabs (free plan, credited on the last slide and in the description), reading a first-person script. The whole video uses only the design system's two fonts: Inter, and Roboto Mono for labels, captions included.

| Time | Part | What is on screen |
| --- | --- | --- |
| 0:00 | Hook | A question ("What if your money followed your rules, even when you forget it exists?"), then the real vault: this morning's 0.10 USDC payment on the money map, +0.02 saved one second later. |
| 0:11 | Intro | The logo and "Hi, I'm Daniel": builder and first user, Set It and Forget It track. |
| 0:15 | Problem | Your bank runs money rules for you; your wallet runs nothing unless you sign each time, or a bot holds your key. Savings skipped, vesting unclaimed, family locked out. |
| 0:35 | Research | A bar chart: automatic savers went from 3.5% of pay to 13.6% (Thaler & Benartzi, *Journal of Political Economy*, 2004). Then 3.7 M BTC estimated lost for good (Chainalysis, 2020): "Crypto has no beneficiary form." Sources are on screen. |
| 0:51 | Solution | The three rules, then the architecture with a spotlight that follows the voice. |
| 1:18 | Demo | Setup in `?preview` mode; Rule 1's three mainnet transactions; Rule 2's claims (time-lapse, then all three); the Guardian's Arbitrum activity, the silence time-lapse to `(v) RELEASED`, and the full cycle's three transactions. |
| 2:10 | Demo: evidence | The scoreboard (≈ 1.5 s, 3/3 rules on mainnet, $0.003 a day, 7 limits through 50,000 random calls), the live vault through its `?watch` link, and real `check-live` output from 2026-11-30 (3 splits, all checks passed). |
| 2:32 | Takeaway | "Set your rules once. Your money goes only where you said." You can always withdraw. |
| 2:38 | Next | Try it on testnet, watch the vault live, read the code; "Set your money rules once, and forget them." |

The earlier **STAR cut** (`steward-demo-star.mp4`, 2:40, Situation › Task › Action › Result) is kept as an alternative.

### The STAR cut

`steward-demo-star.mp4` runs **2:40** at 1080p, with an AI voice and burned-in captions. It was produced without filming. It follows **STAR** (Situation, Task, Action, Result) after a short cold open. A tracker at the top of the screen (`SITUATION › TASK › ACTION › RESULT`) lights the current step, so a judge always knows where the story is.

| Time | Step | What is on screen |
| --- | --- | --- |
| 0:00 | Cold open | The real mainnet vault: 1.00 USDC paid, +0.20 saved about 1.5 s later. Then the showcase vault turning `(v) RELEASED`. "No bot. No server. Nobody pressed a button." |
| 0:14 | **S**ituation | Your bank runs money rules for you (standing orders, automatic savings, a beneficiary). Your wallet runs nothing unless you sign each time, or a bot holds your key. Result: savings skipped, vesting unclaimed, family locked out. |
| 0:35 | **T**ask | Three money rules that run themselves. No bot, no server, no hot key. Funds go only to your vault, your cold wallet or your beneficiary. |
| 0:50 | **A**ction | The architecture, with a spotlight that follows the voice: Rulebook, your activity, cron, executor. Then setup in `?preview` mode; Rule 1's three mainnet transactions; Rule 2's last hourly claim as a time-lapse, then all three claims; the Guardian's Arbitrum activity, then silence as a time-lapse to `(v) RELEASED`. |
| 1:54 | **R**esult | The Guardian's full cycle on mainnet (Warning → Released → `VaultReleased`, +0.50 USDC to the beneficiary). Then a scoreboard: ≈ 1.5 s, 3/3 rules on mainnet, $0.003 a day, 7 limits held through 50,000 random test calls. Then the live vault through its `?watch` link, real `check-live` output, and the safety limits. |

How both cuts were made:

- **Voice:** ElevenLabs' "Chris" for the story cut (word timings from its character alignment); Microsoft's "Andrew" through edge-tts for the STAR cut. The word timings cut each scene and time the captions and on-screen animations.
- **App footage:** recorded by Playwright from the production build, at 140% zoom. The real mainnet vault is shown through its read-only `?watch` link; the setup form in `?preview` mode, where nothing is signed.
- **Cards:** in Steward's style, rendered frame by frame for the story cut (a paused clock stepped 1/30 s at a time), so a busy machine cannot put them out of sync with the voice. Every number and hash on them is real, taken from `scripts/check-live.mjs`, the claim scan and this repo's docs.
- **Time-lapses:** frames of the showcase vault's watch page, one every 3 minutes from 20:56 to 00:04 UTC on 2026-11-27/28. They cover the last hourly claim (21:12), `[!] WARNING` (22:17) and `(v) RELEASED` (23:35).
- **Files:** local, not in the repo. `steward-demo-story.mp4` is the submission cut (2:48); `steward-demo-star.mp4` is the STAR cut (2:40); `steward-demo.mp4` is the first, 2:18 cut; `steward-showcase/timelapse.mp4` is the time-lapse alone.

The script below is the longer manual version. Use it to re-shoot any scene live.

---

## 1. Before filming

### Accounts and funds (already prepared)

| Account | Used in | Funded | Notes |
| --- | --- | --- | --- |
| Main wallet `0x810f…3276` (Steward Test) | Scenes 1, 7, 8 | yes | Your real mainnet vault. 0.00019 ETH on Arbitrum for the Scene 7 signature. |
| Steward Payer `0x69Df…32c9` | Scene 1 | 0.40 USDC on Base | Its daily 0.10 USDC payment to the main wallet *is* the hook. |
| Fresh account `0xD822…5d87` | Scenes 4–5 | 0.002 Base Sepolia ETH, 0.95 lREACT | Testnet setup, **one take only** (one vault per address) |
| PC wallet `0x1501…0502` | Scene 5 (pays the fresh account), Scene 6–7 footage (owns the showcase vault) | yes | `make pay-test-usdc` runs from it on cue |

### Screen
- **OBS Studio:** 1920×1080, 30 fps, one scene per window.
- **Browser:** zoom **125%**, bookmarks bar hidden, other extensions' icons hidden.
- **Terminal:** font size **20** or more, dark theme, repo root.
- **Cursor:** turn on a cursor highlight (OBS "Cursor highlight" plugin, or PowerToys "Mouse highlighter").
- Close notifications. Use the dark Windows theme.

### Tabs to have open, in this order

1. App, testnet, fresh account: https://steward-reactive.vercel.app/
2. Your mainnet vault, read-only: https://steward-reactive.vercel.app/?watch=0x810fCBF8A695Ffa0e4480207c667995139F33276&net=mainnet
3. The showcase vault, read-only: https://steward-reactive.vercel.app/?watch=0x1501D3884C2bEBefBfe4D4B3D026E84c9Cfb0502&net=mainnet
4. Your mainnet Rulebook on Reactscan: https://reactscan.net/address/0x90104E9200e95D46E85c2Bdb14d223A60Ec5D31a
5. The showcase Rulebook on Reactscan: https://reactscan.net/address/0x4461142Af87f775242Ff27B0aBB7Ac8b7BFA9686
6. Arbitrum USDC, Write as Proxy: https://arbiscan.io/address/0xaf88d065e77c8cC2239327C5EDb3A432268e5831#writeProxyContract
7. Basescan, the OrdersExecutor's verified code: https://basescan.org/address/0xEaA3CB8cdE5d079CC6da775d21517F7770712036#code

### Voice and music
- **Voice:** record your own (a quiet room, phone close to your mouth), or use ElevenLabs' free tier with a calm, warm voice at 0.95× speed. Paste the voiceover below one scene at a time.
- **Music:** one calm electronic track from the YouTube Audio Library (free), at about −22 dB under the voice. Fade it out over the last 3 seconds.
- **Captions:** burn them in (CapCut "Auto captions", then correct the crypto words). Many people watch with the sound off.

---

## 2. Scenes

Voiceover is about 390 words. At a calm 145 words a minute that is about 2:42, which leaves room for pauses. **On-screen text** is a short overlay in the app's style: mono, uppercase, white on black, bottom left.

### Scene 1: hook (0:00–0:08)
**Show:** a split screen. On the left, MetaMask on Steward Payer sends **0.10 USDC** to your main wallet. On the right, tab 2, your real vault. When the payment lands, the vault balance ticks up by **0.02**. Then zoom in on the balance.
**On-screen text:** `REAL MAINNET · 1.5 S FROM PAYMENT TO SAVINGS`
**Voiceover:** "I just got paid. Before I even looked, twenty percent was already in my savings. No app open. No bot. No server."
**Film it:** this is today's daily payment, so record it whenever you send one. The page refreshes every 15 s; press F5 right after the payment for an instant update.
**Fallback:** the money map's payment panel on tab 2, opened on the 1.00 USDC payment.

### Scene 2: the problem (0:08–0:22)
**Show:** black screen, with three lines typing in one after another in mono:
```
SAVE PART OF EVERY PAYCHECK.
CLAIM YOUR VESTED TOKENS.
MAKE SURE YOUR FAMILY CAN REACH YOUR CRYPTO.
```
**Voiceover:** "We all know the rules. Save part of every paycheck. Claim your vested tokens. Make sure your family can reach your crypto if something happens to you. We mean to. Most of us never do."

### Scene 3: what Steward is (0:22–0:32)
**Show:** tab 1, freshly loaded, so the boot animation plays. Then the money map, with the architecture image (`docs/architecture.png`) for 2 seconds.
**On-screen text:** `STEWARD · BUILT ON REACTIVE NETWORK`
**Voiceover:** "Steward turns those rules into contracts that run themselves. Every decision lives in your own Rulebook on Reactive Network, watching your wallets on Base and Arbitrum."

### Scene 4: setup in three signatures (0:32–0:55)
**Show:** tab 1 on testnet with the fresh account. Click `[ SET UP YOUR RULES ]` and fill in:
- share **20%**
- who pays you: `0x1501D3884C2bEBefBfe4D4B3D026E84c9Cfb0502`
- cap 25 per 30 days, budget 100
- claim off; Guardian on at 90 and 14 days
- beneficiary `0x810fCBF8A695Ffa0e4480207c667995139F33276`
- REACT 0.5

Then hold on the `// REVIEW` panel. Sign the three steps, and hold on each `(~) PENDING → (v) SUCCESS` row.
**On-screen text:** `TESTNET · SPED UP 2×` (speed up the waits only)
**Voiceover:** "Setting up takes one page. I choose who pays me, how much to save, and who should receive my savings. I sign a capped USDC permit, create my vault on Base, and deploy my own Rulebook on Reactive. Three signatures, and I never have to touch it again."
**Fallback:** the Phase 5 setup in `docs/TX_HASHES.md`.

### Scene 5: pay yourself first, live (0:55–1:20)
**Show:** the new dashboard. Run **`make pay-test-usdc TO_ADDRESS=<fresh account> PAY_AMOUNT=100`** (it sends 100 test USDC from the listed sender). The vault card shows **20.00 USDC** and the money map gains a payment. Then three explorer tabs side by side: the payment on Base Sepolia, `SplitRequested` on Lasna (it names the payment's hash), and `SplitExecuted` on Base Sepolia.
**On-screen text:** `3 TRANSACTIONS · 2 CHAINS · ~2 S`, then `MAINNET: 1.5 S`
**Voiceover:** "Now someone on my list pays me a hundred test USDC. Reactive sees the payment, my Rulebook takes twenty percent and sends a callback to Steward's executor on Base, which moves twenty USDC into my vault. Three transactions, two chains, about two seconds. On mainnet, with real money, it took one and a half."
**Fallback:** README testnet row "Rule 1 split" (`0x36a4…` → `0xda7a…` → `0x5dfc…`).

### Scene 6: claim and secure, on mainnet (1:20–1:40)
**Show:** the showcase time-lapse clip (`steward-showcase/timelapse.mp4`): tab 3's vault balance rising with each hourly claim. Cut to Reactscan (tab 5) and open one `ClaimRequested` transaction, then its `ClaimExecuted` callback on Basescan.
**On-screen text:** `MAINNET · REAL USDC · OPENZEPPELIN VESTINGWALLET · 1 HOUR = 1 SECOND`
**Voiceover:** "Claim and secure works on a clock. This vault on Base mainnet holds a real OpenZeppelin vesting contract. Every hour, a cron tick on Reactive claims whatever has vested and moves it into the vault. No one presses anything."
**Fallback:** README testnet row "Rule 2 claim" (`0x4a62…` → `0xabf2…`).

### Scene 7: the Guardian, a full cycle on mainnet (1:40–2:15)
**Show, in three beats:**
1. **Activity on a second chain.** Tab 6 (Arbiscan, connected to your main wallet): `approve`, spender = your own address, value `0`, then sign. Switch to tab 2: the Guardian card reads **Arbitrum: a few seconds ago**.
2. **Silence, then Warning.** The time-lapse continues: the showcase vault's Guardian card turns from `(v) ACTIVE` to `[!] WARNING`, and the countdown to release appears.
3. **Release.** The card shows `(v) RELEASED`. Cut to Basescan: the `VaultReleased` callback and the USDC arriving at your main wallet.

**On-screen text:** `4 HOURS OF SILENCE · 1 HOUR GRACE · SPED UP`, then `RELEASED TO THE BENEFICIARY · MAINNET`
**Voiceover:** "And this is the Guardian. It watches for anything I sign, on every chain I use. Here I sign one action on Arbitrum, and a second later my clock resets on Reactive. If I go silent, it doesn't act right away. It warns first, and any activity clears the warning. Only after a full grace period of silence does the vault go to the person I chose. Here is that full cycle on mainnet: active, warning, released, and the money arrives with my beneficiary."
**Hashes:** see "Mainnet showcase" in `docs/TX_HASHES.md`: Warning at 22:17:33 UTC, release at 23:35:44 UTC, 0.5 USDC to the beneficiary at 23:35:46 UTC (2026-11-27).
**Fallback:** README testnet rows "Guardian warning", "cleared by activity on a second chain" and "release".

### Scene 8: proof (2:15–2:35)
**Show:**
- Tab 2: scroll to `// SAVING DAYS` (the streak, days with money in), then the `>> WATCHING` note.
- The terminal: `node scripts/check-live.mjs --mainnet`. Let the `ok` lines scroll, then hold on `All checks passed.`
- Tab 7: Basescan "Contract Source Code Verified".
- Your quote on screen.

**On-screen text:** `ANYONE CAN CHECK · NO KEYS NEEDED`, then `≈ $0.003 A DAY TO RUN`, then the quote:
> "I just need to transfer to my wallet, and Steward saves for me without me knowing." (Daniel, builder and first user)

**Voiceover:** "This is my own vault, running on mainnet since November twenty-sixth. Every day money comes in lights up here. Anyone can open it read-only, and one command re-checks every transaction from public data. It costs about a quarter of a cent a day to run."

### Scene 9: safety limits and close (2:35–2:50)
**Show:** three lines in mono on black, then the logo with the two links:
```
FUNDS GO ONLY TO YOUR VAULT, YOUR COLD WALLET, OR YOUR BENEFICIARY.
A RELEASE NEEDS A WARNING AND A FULL GRACE PERIOD.
YOU CAN ALWAYS WITHDRAW, EVEN WHILE PAUSED.

steward-reactive.vercel.app
github.com/Alpha-Hackathon-Grinding-Society/steward
```
**Voiceover:** "Funds only ever go to my vault, my cold wallet, or my beneficiary after a full Guardian cycle, and I can always withdraw. Steward: set your money rules once, and forget them."

---

## 3. Film in this order (not story order)

1. **Scenes 6–7 footage:** done. The time-lapse and the showcase hashes were captured on 2026-11-27, and the release landed at 23:35 UTC.
2. **Scene 7, beat 1:** the Arbitrum signature (2 minutes, any time).
3. **Scenes 4–5:** the testnet setup and live split with the fresh account. Run the pay command at the right moment.
4. **Scene 1:** during your next daily payment from Steward Payer.
5. **Scenes 2, 3, 8, 9:** screen-only shots, any time.
6. **Voiceover**, then edit to the voice: cut each scene's footage to its voice line.

## 4. Editing checklist

- [ ] Length 2:45–2:55
- [ ] Every sped-up or cut wait is labelled on screen
- [ ] Captions burned in and checked (Reactive, USDC, Rulebook, Arbitrum)
- [ ] Zoom in (CapCut "zoom" keyframes) on the numbers that matter: 1.5 s, +0.02, 20.00 USDC, WARNING, RELEASED, All checks passed
- [ ] No private data on screen: no seed phrases, no `.env`, no full-screen MetaMask account list
- [ ] Music under the voice, faded out at the end
- [ ] Export 1080p, then upload to YouTube as **Unlisted** or **Public**

---

## 5. Publishing on YouTube

**Title:**
```
Steward: your money rules run themselves | Reactive Network
```

**Description:**
```
Steward: set your money rules once, and they run themselves on-chain.

Every user gets a savings vault on Base and their own Rulebook, a reactive contract on Reactive Network that watches their wallets on Base and Arbitrum and makes every decision. No bot, no server, no hot key.

1. Pay yourself first: when a listed sender pays you USDC, a share you choose moves to your vault. Live on mainnet: about 1.5 seconds from payment to savings, across two chains.
2. Claim and secure: vested tokens are claimed on a schedule from a real OpenZeppelin VestingWallet.
3. Guardian: if you go silent on every chain, it warns, waits a full grace period, then releases your vault to the person you chose. Shown here on mainnet with real USDC.

Chapters:
00:00 What if your money followed your rules?
00:15 The problem: your bank runs money rules, your wallet doesn't
00:35 The research: automatic saving works, and crypto has no beneficiary form
00:51 The solution: three rules, and how they run on Reactive Network
01:18 Demo: setup, pay yourself first, claim and secure
01:45 Demo: the Guardian's full cycle on mainnet
02:10 The numbers, and a live vault anyone can check
02:32 The takeaway, and how to try it

Try it: https://steward-reactive.vercel.app/
See the builder's real mainnet vault, read-only: https://steward-reactive.vercel.app/?watch=0x810fCBF8A695Ffa0e4480207c667995139F33276&net=mainnet
Code, tests and every transaction hash: https://github.com/Alpha-Hackathon-Grinding-Society/steward
Check every claim yourself, no keys: node scripts/check-live.mjs

Built for the Reactive Omni Buildathon, Set It and Forget It track.

Voice: Chris, by ElevenLabs.

Research cited: Thaler & Benartzi, "Save More Tomorrow", Journal of Political Economy, 2004 (savings rates 3.5% → 13.6%). Chainalysis, 2020 (about 3.7 million BTC untouched for 5+ years, estimated lost).

What is real and what is sped up: every transaction shown is on Base, Arbitrum and Reactive mainnet with real USDC. The setup form is shown in preview mode, where nothing is signed. The Guardian demo vault uses short timers (4 hours of silence, 1 hour of grace) and is shown as a time-lapse; the builder's own vault uses 90 days and 14 days. Small, unaudited amounts only.

#ReactiveNetwork #Base #Arbitrum #DeFi #Savings #Buildathon
```

**Thumbnail:** `docs/video/thumbnail.png` (1280×720).

**After upload:** paste the link into `README.md` ("Demo video"), `JUDGES.md` and `docs/SUBMISSION.md`, and on the DoraHacks page.
