# Bluff & Bayes — Pre-Launch UI/UX Audit

**Audited:** 2026-12-01 · `main` @ `d7afaa0`
**Method:** I read all of `static/` (`index.html`, `app.js`, `styles.css`), `app.py`, `engine/action_space.py`, `engine/game_state.py`, `engine/game_engine.py`, and `agents/web_human_agent.py`. Then I ran the app locally and played a 6-seat "Deal Me In" match in Chrome at a desktop viewport (1568×762) and a narrow one (500×667, Chrome's minimum window width). I checked `/api/state` alongside the screen. I also ran one engine script outside the UI to reproduce a betting bug.

**Evidence tags used on every issue:**
- `[CONFIRMED-LIVE]`: reproduced in the browser during the playthrough.
- `[CONFIRMED-CODE]`: deterministic from reading the code or from a script run. I did not hit it in the browser.
- `[RECOMMENDATION]`: a design judgement, not a defect.
- `[UNVERIFIED]`: a plausible risk that I did not reproduce.

**Scope note.** The brief mentions a landing page, registration/login, onboarding, a lobby and table selection. This product has none of those. It is a single-player game against bots with two screens: **Setup** (`#setup-screen`) and **Table** (`#game-screen`), plus a **Game Over** overlay. I audited what exists. I am not recommending accounts or a lobby, because nothing in `PRODUCT.md` needs them.

---

## Verdict

The visual identity, the "Card-Room Ledger" style, is distinctive and deliberate. It does not look like a generic AI-generated project. Keep it.

**The game itself is not trustworthy yet.** In the first two hands of one session I saw all of the following:
- the engine accepted a "raise" that was smaller than the call;
- the board was never drawn on an all-in run-out;
- the header contradicted the result banner by $126;
- my previous hand's hole cards were shown as my current hand;
- a busted seat was given the big blind, so the hand ran without one.

A real player stops trusting a poker app after any one of these. Fix all of Section 1 before touching visual polish.

---

# 1. CRITICAL — FIX IMMEDIATELY

### C1. A "BET 25" raise can be smaller than the amount to call, and the engine accepts it as a raise `[CONFIRMED-LIVE]` `[CONFIRMED-CODE]`
- **Issue:** Bet sizes are computed as `fraction × (pot + to_call)` and committed *as the whole action*. Nothing guarantees the total covers the call.
  - **Live repro:** Hand 1, 6-max. A Wildcard shoved $50 and I faced $50 to call. My buttons were `FOLD / CALL / BET 25`. I clicked `BET 25`: the engine committed **$25.38**, logged it as "bets ¼ pot", and play continued with me under-called.
  - **Script repro:** seat 0 opens `BET_100` to 2.5 and seat 1 faces 2.0. Seat 1's `BET_25` leaves `street_bets = [2.5, 2.0, 1]` and counts as a raise.
- **Location:** `engine/game_state.py:137-155` (`apply_action`), `engine/action_space.py:70-83` (`get_legal_actions`).
- **Why it matters:** It breaks the rules of No-Limit Hold'em and corrupts the hand. Any player who knows poker will see it immediately. Bots can also choose this action, so their play is corrupted too.
- **Recommended fix:** Define every bet or raise as **"raise to"**:
  - `raise_to = current_max_bet + max(last_raise_size, BB, fraction × pot_after_call)`;
  - `amount_committed = raise_to − my_street_bet`;
  - if `amount_committed ≥ my_stack`, the action becomes `ALL_IN`;
  - a size is legal only if `amount_committed > to_call` and `amount_committed < my_stack`.
- **Implementation guidance:**
  - Put the sizing in one helper, `bet_amount(game_state, pid, action) -> float`, in `engine/action_space.py`.
  - Call that helper from both `get_legal_actions` (legality) and `GameState.apply_action` (commit), so the two can never disagree.
  - Remove the duplicated arithmetic at `game_state.py:138-144`.
  - Set `last_bet_size = raise_to − previous_max_bet` (the raise *increment*), not the amount committed.
- **Acceptance criteria:**
  - A unit test in `tests/test_action_space.py` covers four cases: a $50 shove facing a 50-stack hero; a pot-sized open facing a 3-bet; a min-raise preflop; and a short stack where all sizes collapse to `ALL_IN`.
  - The test asserts that every legal `BET_*` leaves the actor's `street_bet` strictly greater than the previous maximum.
  - The existing suite still passes.

### C2. The hero is shown the previous hand's hole cards until their first decision, and never sees their real cards if they don't act `[CONFIRMED-LIVE]`
- **Issue:** `state["hero_cards"]` is written only inside `WebHumanAgent.act()` (`agents/web_human_agent.py:41`) and is never reset between hands.
  - **Live repro:** after "Deal Next Hand", hand 2 showed my hand-1 cards (6♣ 4♥) while three bots acted. They switched to 7♥ 7♦ only when it became my turn.
  - If everyone folds to the hero's big blind, the hero never acts. They never see their real cards, and the result banner shows the stale ones.
- **Location:** `agents/web_human_agent.py:41`, `app.py:_publish_table_snapshot`, `app.py:run_match_thread` (hand start).
- **Why it matters:** It shows wrong information in the core view. Players decide based on cards that are not theirs. It also removes the most basic poker moment: looking at your cards while others act.
- **Recommended fix:** Publish the hero's hole cards as soon as they are dealt, on every snapshot.
- **Implementation guidance:**
  - In `_publish_table_snapshot`, add `state["hero_cards"] = [str(c) for c in game_state.private_cards.get(0, [])]`.
  - At the top of each hand loop in `run_match_thread`, set `state["hero_cards"] = []`, `state["board"] = []`, `state["pot"] = 0`.
  - Delete the write in `WebHumanAgent.act()`, so only one place writes it.
- **Acceptance criteria:**
  - Deal a new hand where the hero is not first to act. The hero's own new cards are visible before the first bot acts.
  - In a hand where everyone folds to the hero's BB, the result banner shows that hand's cards.

### C3. The board is never shown when the hand ends in an all-in run-out, and the street tracker stays on "PRE" `[CONFIRMED-LIVE]`
- **Issue:** `state["board"]` is only updated by `_publish_table_snapshot`, which runs before a seat acts. After the last action (for example, everyone all-in preflop), the engine deals flop, turn and river, but no snapshot follows.
  - **Live repro:** Hand 1 went to showdown with board 10♦ K♣ 4♥ 8♦ Q♦. The felt stayed empty, the tracker read "Hand 1 · Preflop", and the banner said "You win the showdown" with no visible board.
- **Location:** `app.py:run_match_thread`, the `with _state_lock:` block that builds `last_result` (around lines 323-340); `static/app.js:updateUI` board rendering.
- **Why it matters:** The player cannot see *why* they won or lost. That is the most important moment in the hand, and it is the moment the product exists to explain.
- **Recommended fix:** When the hand settles, publish the final board, `street = 4`, the final stacks and the awarded pot.
- **Implementation guidance:**
  - In that lock block, set `state["board"] = [str(c) for c in result["board"]]` and `state["street"] = 4`.
  - Refresh each `state["players"][i]["stack"] = stacks[i]` and zero each `street_bet`.
  - Ideally reveal the run-out card by card: publish flop, turn and river with `time.sleep(0.8)` between them when ≥2 players were all-in before the river.
  - In `renderLedgerHead`, `street === 4` already marks all steps done. Change the label to "Showdown".
- **Acceptance criteria:** Force an all-in preflop. All 5 board cards appear on the felt before the result banner, and the tracker shows every street ticked.

### C4. After a hand, stacks, "Your stack" and "This session" are stale and contradict the result banner `[CONFIRMED-LIVE]`
- **Issue:** The post-hand UI reads `state.players[*].stack` from the last pre-action snapshot.
  - **Live repro:** the banner said "You win the showdown, +101.00". Simultaneously, the header showed "Your stack $24.62 · This session −$25.38", the session net showed **−$25.38**, the seat showed $24.62, and the standings showed busted Wildcards still holding chips. Server truth was `stacks[0] = 151`.
- **Location:** `app.py:323-340`; `static/app.js:renderLedgerHead` (228), `renderSession` (299), `renderSeats`.
- **Why it matters:** It contradicts the money figures on screen. In a game about chips, three numbers that disagree destroy trust.
- **Recommended fix:** Same server change as C3: refresh `players[*].stack` when the hand settles. Client side, prefer `state.stacks[i]` when `state.hand_over` is true.
- **Acceptance criteria:** After any hand, the header stack, hero seat stack, standings row, session net and `last_result.stacks[0]` all match.

### C5. Busted seats keep the button and the blinds, so hands run without a big blind `[CONFIRMED-LIVE]`
- **Issue:** `button = (button + 1) % num_players` rotates through every seat, including seats with 0 chips. `play_hand_multiway` assigns SB/BB by position and `_post` clamps the amount to the stack (0).
  - **Live repro:** hand 2 put the dealer button on a busted Wildcard and the BB on another busted Wildcard. The pot opened at **$0.50**, and later players "called" $0.50 to limp.
- **Location:** `app.py:run_match_thread` (`button = ...`), `engine/game_engine.py:216-245`.
- **Why it matters:** It breaks the rules, and the blinds structure the player was told about ("$0.50 / $1.00") stops being true.
- **Recommended fix:**
  - Skip zero-stack seats when rotating the button.
  - In `play_hand_multiway`, compute SB/BB as the next *funded* seats after the button. Use heads-up rules when only 2 funded seats remain.
- **Implementation guidance:** Add `funded = [i for i in range(n) if seat_stacks[i] > 0]` and select the button, SB and BB from `funded`. In `app.py`, advance `button` to the next seat with `stacks[i] > 0`.
- **Acceptance criteria:** Bust two bots. Every later hand posts exactly $0.50 + $1.00, and the D/SB/BB badges never appear on a busted seat. Add an engine test for this.

### C6. Action buttons show no amounts, and their labels are wrong `[CONFIRMED-LIVE]`
- **Issue:** The buttons read `FOLD`, `CALL`, `BET 25`, `BET 50`, `BET 100`, `ALL IN` (from `act.replace('_',' ')`, `app.js:366`).
  - `CALL` doesn't say how much.
  - `BET 25` doesn't say 25 *what* (it means ¼ pot) or the dollar amount, and it still says "BET" when it is actually a raise.
  - `ALL IN` can be a capped call or a raise, with no indication which.
  - `to_call` is in the state payload, but the client never displays it.
- **Location:** `static/app.js:360-368`; `agents/web_human_agent.py` (payload).
- **Why it matters:** This is the most important control in the product, and the player cannot tell what each button costs. A first-time player hesitates on every action. An experienced player can't size a bet sensibly.
- **Recommended fix:** Labels should state the verb and the amount, and the panel should show the situation:
  - `Fold`
  - `Check`
  - `Call $2.00`
  - `Bet ½ pot · $3.00` / `Raise to $7.50`
  - `All in $151.00`
  - Above the buttons: "**$2.00 to call** · Pot $5.50 · Pot odds 27%".
- **Implementation guidance:**
  - Server: in `WebHumanAgent.act()`, add `state["action_amounts"] = {a: bet_amount(game_state, 0, a) for a in legal}` (the C1 helper) and `state["raise_to"]`. The client must not recompute bet math.
  - Client: add a map `LABEL = {FOLD:'Fold', CHECK:'Check', CALL:'Call', BET_25:'¼ pot', BET_50:'½ pot', BET_100:'Pot', ALL_IN:'All in'}`. Use "Raise to" when `to_call > 0`, otherwise "Bet".
  - Render the amount as a second line (`<span class="amt">`) using `tabular-nums`.
- **Acceptance criteria:**
  - Every enabled action button shows a dollar figure, except Fold and Check.
  - Facing a bet, the bet buttons say "Raise to $X".
  - The amount shown equals the chips that actually leave the stack (check `street_bet` before and after).

### C7. On a standard laptop and on mobile, the action buttons are off-screen when it's your turn `[CONFIRMED-LIVE]`
- **Issue:** At a 1568×762 viewport, the hero panel starts below the fold. The "Pull up a seat" page also leaves you scrolled to the bottom, so the table opens part-way down. On the 500×667 view, `#hero-panel` was at `top: 735px`, so neither the cards nor the buttons were visible.
  - Nothing scrolls them into view, and there is no turn signal for the hero: `.seat.is-hero.acting::after { display:none }`, `styles.css:684`.
  - When it's your turn, the game simply waits silently.
- **Location:** `static/styles.css` (`.table-wrap`, `.hero-panel`, `.leave-row`, the 620px media query), `static/app.js:startGame`.
- **Why it matters:** The player doesn't know it's their turn and doesn't see the controls. It is the most likely reason a new player leaves.
- **Recommended fix:**
  1. Make the hero panel `position: sticky; bottom: 0` (with `env(safe-area-inset-bottom)` padding) on all widths, so cards and actions are always on screen.
  2. Call `window.scrollTo(0,0)` in `startGame()` after showing `#game-screen`.
  3. When it becomes the hero's turn, add a `.your-turn` state: a brass top border on the panel, a "Your turn" label, the hero seat's "To act" tag, and `document.title = '● Your turn — Bluff & Bayes'`, restored afterwards.
  4. On ≤620px, shrink `.table-wrap` to `max-height: calc(100svh − header − hero panel)` so the felt and the controls fit together.
- **Acceptance criteria:**
  - At 1366×768 and 390×844, when `waiting_for_human` flips true, the hero cards, every action button and the pot are visible without scrolling.
  - The page title changes while it's the hero's turn.

### C8. Showdown results are unexplained and sometimes wrong `[CONFIRMED-LIVE]` (no hand names) · `[CONFIRMED-CODE]` ("Split pot")
- **Issue:**
  1. The banner never names hands ("Two pair, kings and fours beats a pair of sevens"). Revealed opponent cards are 27×38px with the rank text set to `font-size: 0`. They are also covered by the "All in" badge, and the upside-down corner text spills below the seat (seen live).
  2. `app.js:386`: `else if (heroDelta === 0) title = 'Split pot'`. When the hero folds without putting chips in (on the button, for example) and two bots go to showdown, the banner says **"Split pot"**.
  3. `r-sub` shows `+101.00` without a `$`, and `−0.00`-style values for zero. It also tells mobile users to "hover".
- **Location:** `static/app.js:378-396`, `.seat-cards .card` (`styles.css:786-787`), `app.py` `last_result`.
- **Why it matters:** "Do I understand why I won or lost?" — currently, no. The wrong "Split pot" label is a factual error in the result.
- **Recommended fix:**
  - Server: for every revealed seat, add `last_result.hand_names[seat] = CATEGORY[evaluate_7card(hole + board) // 1_000_000]`, where `CATEGORY = ['High card','Pair','Two pair','Three of a kind','Straight','Flush','Full house','Four of a kind','Straight flush']`.
  - Add `last_result.pot_won` and `last_result.hero_folded`.
  - Client title logic:
    - the hero won alone → "You win $X with {hand}";
    - a tie including the hero → "Split pot — you take $X";
    - the hero folded → "{winner} wins $X with {hand}" plus "You folded";
    - otherwise → "{winner}'s {hand} beats your {hand}".
  - Show revealed seat cards at a readable size: ≥36×50 desktop, ≥30×42 mobile, with the rank corner visible. Move the `All in` badge above the cards at showdown.
  - Highlight the five winning cards (needs `best_five` from the evaluator; optional, see N3).
- **Acceptance criteria:**
  - Every showdown banner names the winning hand.
  - A hero fold with $0 invested never produces "Split pot".
  - All money in the banner uses `money()`.
  - Revealed ranks are legible at 390px width.

### C9. Refreshing the page abandons the match with no way back `[CONFIRMED-LIVE]`
- **Issue:** I reloaded mid-hand. The setup screen appeared, while `/api/state` still reported `hand_number: 2, num_players: 6`. The client never checks for a running match on boot. The orphaned engine thread stays blocked on `action_event.wait()` with no timeout (`web_human_agent.py:49`).
- **Location:** `static/app.js` boot (`loadPersonalities()`), `agents/web_human_agent.py:49`.
- **Why it matters:** One accidental refresh, back-swipe or tab discard on mobile loses the session's chips and history.
- **Recommended fix:** On boot, `fetch('/api/state')`. If `num_players > 0 && !game_over`, go straight to the table and start polling. Give the human wait a timeout, for example `action_event.wait(timeout=900)`, then auto-fold and set `stop_requested` after repeated timeouts.
- **Acceptance criteria:** Reload during a hand: the same table, stacks and hand number appear within 1 second, and the hero can act. Session P/L history (client-only `sessionLog`) is either rebuilt from the server or noted as lost.

### C10. Network or server failure is silent; the table freezes with no message `[CONFIRMED-CODE]`
- **Issue:** `pollState`, `sendAction` and `requestNextHand` all `.catch(console.error)` or ignore the result. If the server restarts, a new `sid` gives `num_players: 0`, and `updateUI` returns early. The table freezes forever.
  - `sendAction` clears the buttons before the POST. If the POST returns 400 (`Not waiting for action`), the buttons never come back until the state changes.
  - `game_over_reason === 'error'` shows "Table Closed — Come back any time", which hides a crash.
- **Location:** `static/app.js:208-213, 691-703, 413-416`.
- **Why it matters:** Players read a silent freeze as a broken game.
- **Recommended fix:**
  - Count consecutive poll failures. After 3, show a banner: "Lost connection to the table — retrying…" (`role="status"`). Clear it on success.
  - If a poll returns `num_players === 0` while the table is shown, show "This table was closed (the server restarted). Start a new table." with a button.
  - In `sendAction`, if `!r.ok`, re-render the last legal actions and show an inline error.
  - Map `'error'` to "Something went wrong at the table. Your session has ended — start a new table."
- **Acceptance criteria:** Kill the server mid-hand: the banner appears within 2 seconds. Restart it: the "table closed" state appears with a recovery button.

---

# 2. HIGH IMPACT — SIGNIFICANT EXPERIENCE IMPROVEMENTS

### H1. "Deal Me In" seats duplicate bots with identical names `[CONFIRMED-LIVE]`
- **Issue:** `startGame()` fills empty seats with `pool[Math.floor(Math.random()*pool.length)]`, which picks *with replacement*. My 6-max table had **three "Wildcard"s**. The standings, the action log ("Wildcard folds") and the taunts became impossible to tell apart.
- **Location:** `static/app.js:154-159`.
- **Fix:** Shuffle `pool` minus `selectedBots` and take the first `needed`. There are 7 personalities and at most 5 opponents, so duplicates are never needed. If duplicates are ever allowed, suffix them ("Wildcard II").
- **Acceptance:** 20 random 6-max deals produce no duplicate names.

### H2. The dealer button moves to next hand's seat while the result is still displayed `[CONFIRMED-LIVE]`
- **Issue:** `app.py` sets `state["button"] = button` *after* the rotation, while the banner for the finished hand is showing. The "D" jumped from me to the next seat on the result screen.
- **Location:** `app.py` post-hand lock block.
- **Fix:** Don't write `state["button"]` post-hand. The next hand's first snapshot sets it.
- **Acceptance:** The D badge stays on the same seat from deal to "Deal Next Hand".

### H3. "Mucked" is the wrong word, and folded seats are too visible `[CONFIRMED-LIVE]`
- **Issue:** Every preflop fold is stamped "MUCKED" (`styles.css:690`). "Mucked" means discarding at showdown; new players won't know either term. Folded hero cards stay full-colour in the hero panel.
- **Fix:** Label the stamp "Folded". Dim the hero's own cards to `opacity:.45` once `players[0].folded`. In the panel, replace "Waiting on the table…" with "You folded — watching the rest of the hand".
- **Acceptance:** No "Mucked" text remains, and folding visibly changes the hero panel.

### H4. Bet chips, the "All in" tag, revealed cards and taunt bubbles overlap the pot and each other `[CONFIRMED-LIVE]`
- **Issue:**
  - The top seat's `$50.00 / All in` chip sits on the "POT" label.
  - The hero's bet chip (`$25.38`) hangs off the rail below the felt.
  - The "To act" tag covers The Rock's cards.
  - A taunt bubble covered the pot and board at showdown.
  - Bet chips render inside the seat column (`.seat-bet-chip`, order 5) instead of in front of the seat towards the pot.
- **Location:** `static/styles.css` (`.seat`, `.seat-bet-chip`, `.speech-bubble`, `.table-center`); `SEAT_LAYOUTS` in `app.js`.
- **Fix:**
  - Position bet chips absolutely, a set distance from the seat *towards the table centre*. Add a `betOffset` to each `SEAT_LAYOUTS` entry, e.g. `{t,l,bt,bl}`.
  - Keep `.table-center` (pot + board) free: no seat child may intersect it. Give it a higher `z-index` than bubbles, or keep bubbles on the outer side of the seat.
  - Shorten bubble life from 6.5s to 3.5s.
- **Acceptance:** At 2-6 seats, desktop and 390px, with all seats all-in and showing cards, nothing overlaps the pot amount or any board card (check with screenshots).

### H5. Rules, hand rankings and blinds are not explained anywhere `[CONFIRMED-LIVE]`
- **Issue:** The setup screen never states the stakes, the starting stack (50 BB = $50), what "¼ pot" means, or the max-2-raises-per-street cap (`action_space.py`). That cap is non-standard and *will* confuse experienced players when the raise buttons disappear. There is no hand-ranking reference.
- **Fix:**
  - Setup: one line under "Table": "No-Limit Hold'em · Blinds $0.50/$1 · Everyone starts with $50 · Max 2 raises per street".
  - Table: a `How to play` icon button in `.ledger-head` (with `aria-label`) that opens a `<dialog>` with hand rankings (example cards for each) and those four rules.
  - Show the raise-cap message in the action panel when it applies: "Raise cap reached this street".
- **Acceptance:** A first-time player can find the hand rankings in one click from the table, and the raise cap is explained when raise buttons disappear.

### H6. No keyboard shortcuts for actions `[CONFIRMED-CODE]`
- **Fix:** `F` fold, `C` check/call, `1/2/3` for ¼ / ½ / pot, `A` all-in, `Space`/`Enter` deal next hand. Show the keys as small `<kbd>` hints on the buttons (desktop only, `@media (pointer:fine)`). Ignore the keys when focus is in an input.
- **Acceptance:** A full hand can be played without the mouse.

### H7. "Leave Table" sits right under the action buttons and has no confirmation `[CONFIRMED-LIVE]`
- **Issue:** On mobile, "Leave Table" is about 40px below `FOLD`. One tap ends the match immediately (`leaveTable()`).
- **Fix:** Move it to `.ledger-head` (top right). Confirm with a `<dialog>`: "Leave the table? Your $151.00 stack and session will end." with buttons "Stay" and "Leave Table".
- **Acceptance:** One accidental tap cannot end the session.

### H8. The game-over screen promises a rematch but doesn't offer one, and summarises nothing `[CONFIRMED-CODE]`
- **Issue:** The copy says "want a rematch?", but the only button is "Back to Table Setup", which also clears your roster (`resetToSetup` sets `selectedBots = []`).
- **Fix:** Show two buttons, "Rematch — same table" (re-POST `/api/start` with the last `num_players` + bots) and "Change table". Add a summary: hands played, biggest pot won, final net, and who busted you (from `last_result`). Keep the previous roster selected on setup.
- **Acceptance:** A rematch starts in one click with the same opponents.

### H9. The decision rationale is hard to find, and on mobile it sits below the fold `[CONFIRMED-LIVE]`
- **Issue:** The product's main hook ("why did they play that way?") lives in "The Play" column. Below 1000px it drops beneath the table and Leave Table. The result banner says "hover a move", which is wrong on touch screens. Reads are opened one move at a time.
- **Fix:**
  - In the result banner, add "Why they played it that way →", which scrolls to and pins the most significant bot decision (the largest bet or the winner's last action).
  - Change the copy to "Tap or hover a move".
  - On ≤1000px, render The Play as a collapsible `<details>` directly under the result banner.
- **Acceptance:** On 390px, the first bot read can be opened from the result banner in one tap.

### H10. Roster copy contradicts the actual models `[CONFIRMED-CODE]`
- **Issue:**
  - `MODEL_FACT['the-data-scientist']` says "averages … 50/50". `PRODUCT.md` and the agent say it is confidence-weighted, shifting towards the Bayesian model as observations grow.
  - Its tagline in `agents/personalities.py:170`, "Trained on thousands of simulated hands", describes training it doesn't do.
  - The product principle is "honest about scope".
- **Fix:** MODEL_FACT: "Ensemble of Monte-Carlo EV and Bayesian belief; leans on the Bayesian read more as it sees you play." Use a tagline that isn't a false claim.
- **Acceptance:** Every MODEL_FACT matches its agent's implementation.

### H11. The action log says "calls" when the seat actually went all in, and "bets" when it raised `[CONFIRMED-LIVE]`
- **Issue:** Live: the SB Wildcard "calls" in the log but committed its entire $49.50. My under-sized raise was logged as "bets ¼ pot". `moveWord` only says "raise" for the trigger `'raise'`, but app.py emits `raise_25/raise_50/...` (`_trigger_for_action`). So the `e.trigger === 'raise'` check never matches, and `computeTendencies` never counts any bet or raise either.
- **Location:** `static/app.js:427-431, 551-556`.
- **Fix:**
  - Use `t.startsWith('raise')` / `t.startsWith('bet')`.
  - Include the amount in every log entry (server: add `amount` from `betting_history[-1]`) and show it ("raises to $7.50", "calls $2.00").
  - Label a call that empties the stack "calls all in $49.50".
- **Acceptance:** Every move in The Play has a verb and a dollar amount. The tendency gauges appear for aggressive bots after 10 decisions.

### H12. Room rail (standings + session) disappears below 1240px `[CONFIRMED-CODE]`
- **Issue:** `@media (max-width:1240px) { .room-rail { display:none } }`. Common laptop widths (1280 × devicePixelRatio, 1024 tablets) lose the stack ranking and the session history.
- **Fix:** At ≤1240px, move the standings into a compact horizontal strip under `.ledger-head`, or into the How-to/Info dialog. Keep the session net in the header as it is now.
- **Acceptance:** At 1024px, every player's stack ranking is reachable without a page reload.

### H13. Turn feedback for bots is weak, and bot pacing feels slow at 6-max `[CONFIRMED-LIVE]` (feel) · `[RECOMMENDATION]`
- **Issue:** Each bot action plus taunt costs 1.1s + 0.7s (`ACTION_REVEAL_DELAY`, `TAUNT_FOLLOWUP_DELAY`). A 5-bot street takes about 9s of watching, and the only movement is a small "To act" tag.
- **Fix:** Show the last action as a temporary label on the acting seat ("Raise $7.50", fading after 2s). Make taunts non-blocking: drop the 0.7s server sleep and let the client show the bubble alongside the next action. Add a setting, "Bot speed: Normal / Fast", where Fast is 0.5s.
- **Acceptance:** A 6-max preflop with no hero decision takes ≤6s on Normal, and each bot action is readable on its seat.

### H14. Accessibility gaps `[CONFIRMED-CODE]`
- `#log-list`, `#session-list` and `#play-detail` are `aria-live="polite"`, but `#log-list` is rebuilt with `innerHTML` on every poll that changes state, so screen readers re-announce the whole log. Instead, add one visually hidden `aria-live="assertive"` region that announces only "Your turn. $2 to call." and the hand result.
- The roster uses `<div role="button">`. Use a real `<button>` or `<input type=checkbox>` + `<label>`.
- The selection limit is silent: clicking a 4th bot when 3 seats are open does nothing. Announce and show "Table is full — deselect someone first".
- Win/loss relies on green vs oxblood colour (`.is-up/.is-down`). The `+`/`−` sign helps; also add ▲/▼ glyphs or the words "won"/"lost".
- Missing `<meta name="theme-color" content="#3d1c20">` and `color-scheme: dark` on `html`.
- **Acceptance:** VoiceOver announces only turn changes and results, not the log. The roster is operable as native controls.

---

# 3. NICE TO HAVE — PREMIUM POLISH

### N1. Chip movement and pot collection `[RECOMMENDATION]`
Bets currently appear and disappear instantly. Animate `.seat-bet-chip` with `transform` towards `.pot-display` when a street closes. When the pot is awarded, animate it towards the winner and tick their stack up over 600ms. Use `transform`/`opacity` only, and skip it under `prefers-reduced-motion`.
**Acceptance:** At the end of each street, bets visibly slide into the pot; at showdown the pot slides to the winner.

### N2. Card dealing choreography `[RECOMMENDATION]`
Every card uses the same `dealIn` fade. Stagger flop cards by 80ms, deal turn and river individually, and reveal hole cards with a flip (`rotateY`) at showdown. Currently all cards render at once when the board signature changes.

### N3. Highlight the winning five cards `[RECOMMENDATION]`
Return `best_five` from the evaluator for the winner. Add `.card.is-winning` (brass outline) and dim the rest of the board for 2s.

### N4. Pot odds and hand-strength helper (toggleable) `[RECOMMENDATION]`
The product sells "inspectable math". Offer an off-by-default "Show the math" toggle in the hero panel: pot odds, and the hero's equity from `evaluation/monte_carlo.py` at low sample count. It suits the curious-technical audience and teaches new players. Never show bot information mid-hand.

### N5. Hand history `[RECOMMENDATION]`
`sessionLog` rows ("Hand 3 −$2.00") are not clickable. Make each row open that hand's replay: board, revealed cards, The Play with reads. The data is already in each `last_result`, so store it client-side.

### N6. Session stats that matter `[RECOMMENDATION]`
On the game-over screen and in the room rail: hands played, VPIP%, showdowns won, and biggest pot. These are fair and non-manipulative, and they give a reason to play "one more session" to improve. Skip streaks, daily rewards and any currency-purchase loops; this product has no real money, and none of those mechanics fit it.

### N7. Profiler "it's learning you" moment `[RECOMMENDATION]`
The best retention hook is already built: The Profiler adapts per seat. Surface it: after 10 hands, show a one-time note on its seat, "The Profiler now reads you as *loose*". This uses the existing tendency logic plus the BayesianAgent belief.

### N8. Setup screen hierarchy `[RECOMMENDATION]`
"Deal Me In" sits below a 7-row roster, off-screen at 762px height. Make `.setup-actions` sticky at the bottom with the counter ("3 of 5 chosen · rest dealt at random"). Add a "Recommended first table: 4 seats — Calling Station, The Rock, The Mathematician" preset chip for first-time players.

### N9. Copy and typography nits (Vercel Web Interface Guidelines) `[CONFIRMED-CODE]`
- `money()` is hard-coded to `$` + `toFixed(2)`. Use `Intl.NumberFormat('en-US',{style:'currency',currency:'USD'})`. Note: chips aren't real money; consider labelling them "chips" or keeping `$` but stating "play chips" on setup.
- `transition` lists are already explicit: good.
- Fixed-position overlay `#game-over-overlay` lacks `overscroll-behavior: contain`, focus trapping and initial focus. Use a native `<dialog>` with `showModal()`.
- `index.html:16`: `<svg role="img" aria-label="">`. A decorative SVG should be `aria-hidden="true"`.
- Inline `onclick=` attributes in HTML and generated `onclick="sendAction('…')"` strings. Switch to delegated listeners (needed for H6 anyway).
- Add `touch-action: manipulation` on `.action-btn` to remove double-tap zoom delay on mobile.

### N10. Refresh screenshots `[CONFIRMED-CODE]`
`static/screenshots/*` predate the redesign (per `PRODUCT.md`) and currently have uncommitted modifications. Refresh them after Section 1 lands, since the README is the first impression for 2 of the 3 audiences.

---

## What is already good (don't change)
- The Card-Room Ledger identity: Caslon + Franklin, baize/paper/oxblood, engraved bot portraits. It is coherent and memorable.
- The withheld-until-hand-over rationale design (`hand_ctx`). It is correct anti-cheat thinking.
- Seat in-place updates (`seatCache` signatures) avoid jitter. Keep this approach when adding chip animation.
- `prefers-reduced-motion` handling and `:focus-visible` styling are present.
- Card faces are large and readable in the hero panel and on the board.

## Suggested fix order
1. C1 → C5 (engine and state truth; add tests).
2. C2, C3, C4 (one `app.py` pass: publish the full state on every transition).
3. C6, C7, C8 (action panel and showdown UI).
4. C9, C10, H1, H2, H11 (resilience and log correctness).
5. Remaining High Impact items, then Polish.
