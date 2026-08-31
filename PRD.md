# Thrive — Product Requirements Document

**Status:** Concept phase  
**Last updated:** 2026-08-31

---

## 1. Overview

**Thrive** is a wellness RPG mobile game that transforms real-world health data into RPG progression. Sleep, steps, heart rate zones, and recovery metrics become the fuel for leveling up a character, completing quests, and raiding bosses with friends — without requiring a gym identity or structured training plan.

The core thesis: **gamification should serve the health, not the other way around.** The aesthetic is modern wellness-first, not retro gaming.

---

## 2. Design Decisions (Locked)

| # | Question | Decision |
|---|----------|----------|
| Q1 | Goal discovery — what if users don't know their fitness goal? | **Option A: 3-question quiz before class select**, auto-suggests a class based on activity type, frequency, and focus area. Users who do know can skip or override. |
| Q2 | Class scope — casual gym goers who don't fit an archetype? | **Option A: Keep 3 classes for MVP.** Berserker covers gym + HIIT broadly. Explorer (4th class, general fitness) deferred to post-MVP. |

---

## 3. User Flow

```
WELCOME → DEVICE SELECT → [GOAL QUIZ (if "Not sure?")] → CLASS SELECT → CHARACTER REVEAL → MAIN APP
```

### Onboarding steps

1. **Welcome** — Logo, tagline, Get Started CTA
2. **Device Select** — Apple Watch / Garmin / Samsung / Fitbit pairing
3. **Goal Quiz** *(optional — triggered by "Not sure?" on class select)* — 3 questions:
   - What kind of activity do you mostly do? (outdoor cardio / gym & HIIT / mindful/recovery)
   - How often per week? (1–2 / 3–4 / 5+)
   - What's your main focus? (build endurance / build strength / improve sleep & recovery)
   → Auto-suggests a class; user can override before confirming
4. **Class Select** — Choose Ranger / Berserker / Monk (free choice, or pre-selected from quiz)
5. **Character Reveal** — Animated reveal of the character at Lv.1 with starting stats
6. **Enter App**

### Main app screens

| Screen | Purpose |
|--------|---------|
| Home | Character avatar + XP bar, overnight recovery card (🌙 While You Slept), step & sleep stats, daily quests preview, friend feed |
| Quests | Daily quest list (sleep, steps, zone 2, etc.), boss raid card |
| Social | Activity feed, Clubs tab, Leaderboard tab (cross-device) |
| Profile | Character card in XP ring, class stat bars, achievements, connected devices |

---

## 4. Classes (MVP)

### Ranger
- **Identity:** Outdoor cardio athlete — runners, cyclists, hikers
- **Primary stat:** Endurance (fueled by steps and GPS routes)
- **Bonuses:** +15% steps XP, route-bonus eligible
- **Visual:** Forest green athletic wear, leaf emblem

### Berserker
- **Identity:** Strength & HIIT — gym workouts, weight training, interval sessions
- **Primary stat:** Strength (fueled by workout intensity and duration)
- **Bonuses:** +15% workout XP, heavy gear unlocks
- **Visual:** Dark tactical athletic wear, headband, flame emblem
- **Note (Q2):** Also the recommended class for casual gym users who don't identify with Ranger or Monk. Broad enough for MVP; Explorer class deferred to v2.

### Monk
- **Identity:** Mindful recovery — sleep optimization, HRV tracking, stress management
- **Primary stat:** Recovery (fueled by sleep score, HRV, and rest days)
- **Bonuses:** +20% sleep XP, faster mana regen
- **Visual:** Flowing indigo robe, glowing orb, crescent moon emblem

### Explorer *(Post-MVP — deferred)*
- General fitness, no fixed archetype
- Covers casual gym + mixed activity users who don't identify with any class
- Deferred to post-MVP pending validation that class abandonment/skip rate is meaningfully high

---

## 5. Character Design Direction

**Style: Smooth illustrated figures — not pixel art.**

Pixel art signals *retro game* and clashes with the wellness tone. The approved direction is:

- Clean bezier curves, no pixel grid
- Warm skin tones, class-specific color accents
- Each class has a distinct silhouette and nature-element motif (leaf / flame / moon)
- Wellness-first aesthetic: approachable, modern, friendly — not armor-heavy or combat-first
- Final character art to be produced by a designer from this direction brief

---

## 6. Overnight Mechanic — "While You Slept"

A card that appears each morning summarizing what happened overnight based on sleep data:

- MP restored based on sleep duration and quality
- Crafted items from recovery (e.g., "2× Focus Elixir")
- Sleep stage breakdown (Deep / Light / REM)

This mechanic rewards consistent sleep and makes the first moment of the day engaging.

---

## 7. Weekly Boss Raid

A cooperative mechanic across friend groups:

- A boss (e.g., "The Sedentary Dragon") appears each week with a shared HP pool
- Each completed quest contributes damage
- All party members' contributions are visible
- Failure to complete quests = the boss attacks back (XP loss or debuff)
- Resets weekly

---

## 8. Color Palette

| Name | Hex | Use |
|------|-----|-----|
| Forest Green | `#4ADE80` | Steps, movement, growth, primary actions |
| Ocean Blue | `#38BDF8` | Hydration, recovery, social, water |
| Sunrise Amber | `#FBBF24` | XP, streak, energy, level badges, rewards |
| Moonlight Lavender | `#C084FC` | Sleep, REM, rest, overnight mechanic, boss raids |
| Coral Challenge | `#F87171` | Boss HP, danger, heart rate zones |

**Background system:** Deep organic darks (`#060D0A` base) — immersive but feels botanical/natural rather than synthetic.

---

## 9. Cross-Device Strategy

All supported devices compete on the same leaderboard and social feed:
- Apple Watch ⌚
- Garmin 🟠
- Samsung / Fitbit 💠

Device icons shown next to every social feed entry and leaderboard row so users understand activity context.

---

## 10. Stats System

Each class has three stats that level up based on real-world activity:

| Stat | Fueled by | Primary for |
|------|-----------|-------------|
| Endurance | Steps, GPS distance, cardio duration | Ranger |
| Strength | Workout intensity, weight training sessions, HIIT | Berserker |
| Recovery | Sleep score, HRV, rest day compliance | Monk |

All classes accumulate all three stats; each class just gets a multiplier bonus on their primary stat.

---

## 11. Open Items (Post-MVP)

- Equipment screen: gear unlocked from raids, crafted from recovery
- Explorer class (4th class, general fitness)
- Goal quiz UX detail: exact question wording, skip flow, override UX
- Onboarding animation for character reveal
- Club challenges and cross-club leaderboards
- Notification strategy for quest deadlines and boss attack warnings
- Health-reactive quest generation: daily quest set adapts based on recovery score (rest-day set when low, boss raid unlocked when excellent)
- Activity summary card: full-screen card when a workout syncs (stats, map if GPS, XP earned, boss damage dealt)
- Streak / consistency calendar on Profile: shows which days quests completed vs. missed — data only, no accusatory language

---

## 12. UX Patterns — Competitor-Informed Design

*Source: competitive analysis against Habitica, Strava, Apple Fitness+, Whoop, Zombies Run!, Pikmin Bloom.*

### 12.1 Home Screen — Boss Raid Widget

The boss raid card lives on the **Home screen**, not only in Quests. Placement: below "While You Slept," above the daily quest preview.

- Boss HP bar + party member avatar icons in a row (class icon + device icon per member)
- Greyed-out party member icon = that member has not contributed today — no text label needed; absence communicates accountability passively
- When a member completes a quest, their icon briefly animates (pulse or glow, < 1s)
- Days remaining shown as a countdown chip

**Why:** Habitica proved this pattern changes real-world behavior. Users avoid being the greyed-out icon without any notification or nagging.

---

### 12.2 "While You Slept" — Animated Morning Hero Moment

First app open each morning triggers a **full-screen or near-full-screen reveal sequence**, not a static card:

1. Character icon fades in with a Moonlight Lavender (`#C084FC`) glow halo
2. MP restored bar fills with an animated sweep
3. Crafted items drop in one by one (staggered, ~200ms apart)
4. "Claim Rewards" button appears — tapping it collapses the card into the home screen

Sleep data drives the content: MP restored, items crafted, sleep stage breakdown (Deep / Light / REM), HRV delta.

**Design note:** The reveal should feel like opening a gift, not reading a report. This is the single highest-polish screen in MVP.

---

### 12.3 Quest Completion Pulse

When a quest completes (step goal hit, workout synced, sleep target reached), a **micro-animation fires in-context** — no modal, no full screen interruption:

- Quest icon scales up briefly (~1.1×) with a glow ring
- XP value floats upward and fades (`+120 XP` in Sunrise Amber `#FBBF24`)
- Stat bar fills with a brief glow
- Optional haptic feedback
- Total duration: under 1.5 seconds

**Why:** Apple Fitness+ proved a single well-placed micro-animation at completion drives daily habit. The precise moment the loop closes is when the reward signal must fire.

---

### 12.4 Quest Mission Start Card

Tapping a quest item opens a **mission card** before the activity begins:

| Element | Detail |
|---------|--------|
| Quest name | Bold, large type |
| Quest description | One line max |
| XP reward | Sunrise Amber, prominent |
| Boss raid contribution | "Deals X DMG to [Boss Name]" — ties personal action to group goal |
| Begin Quest CTA | Primary button |

Five elements maximum. Dark background, one accent color. Dismisses on Begin or swipe down.

**Why:** Zombies, Run! showed reframing "going for a run" as "starting a mission" measurably increases follow-through. The boss damage line adds social weight to an individual choice.

---

### 12.5 Social Feed Identity Badges

Every activity card in the Social feed and Leaderboard displays **two badges per player**:

1. **Class icon** — 🌿 Ranger / 🔥 Berserker / 🌙 Monk (small, inline with name)
2. **Device icon** — ⌚ Apple Watch / 🟠 Garmin / 💠 Samsung / 💪 Fitbit

The combination creates a visual fingerprint per player at a glance without reading the full name. A Garmin/Berserker and an Apple Watch/Monk are immediately distinguishable by icon pair.

**Why:** Strava's device icon on feed cards is widely cited as the feature that makes multi-device clubs feel legitimate. Thrive extends this with the class layer.

---

### 12.6 One-Tap Social Interaction (Missing from MVP — Add)

Every activity in the Social feed needs a **one-tap acknowledgement** — equivalent to Strava's "Kudos":

- A single emoji reaction (fire, lightning, moon — class-aligned)
- No downvote, no comment required, no count anxiety
- Displayed as a small reaction chip on the activity card

**Why:** Lowest-friction social interaction in the category. Strava proved that removing barriers to acknowledgement increases feed engagement and retention.

---

### 12.7 Design Principles (Locked)

| # | Principle |
|---|-----------|
| 1 | **Character is the home screen.** The avatar with XP ring is the player's identity — not decoration. Every home screen open leads with the character. |
| 2 | **Morning is the most important moment.** "While You Slept" is the primary daily retention hook. It gets the most production polish of any single screen. |
| 3 | **Boss raid card is always visible from Home.** Passive social accountability must not require navigation. |
| 4 | **Every completed workout produces something.** XP, crafted item, boss damage dealt — loot-drop psychology drives return sessions. |
| 5 | **Guild scope is the default leaderboard.** Global leaderboards demoralize the majority. Friend/club is the default; global is always reachable. |
