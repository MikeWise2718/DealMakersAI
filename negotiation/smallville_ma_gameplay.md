# M&A Negotiation Game: Player Experience Design

## Overview

This document describes the concrete gameplay experience for 1-8 players in the Smallville M&A scenario. Players don't directly control agents—instead, they configure agent personalities, inject information, and use limited interventions to influence emergent negotiations.

---

## Core Gameplay Loop

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│   CONFIGURE  →  OBSERVE  →  INTERVENE  →  OBSERVE  → ...   │
│       ↑                                              │      │
│       └──────────────── BETWEEN DAYS ────────────────┘      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Configure**: Set agent parameters before and between days
**Observe**: Watch agents negotiate, form relationships, spread information
**Intervene**: Use limited action points to influence events
**Repeat**: Adjust strategy based on what you observe

---

## Player Modes by Count

### Solo Mode (1 Player)

**You Are**: The "director" of the entire simulation

**Objective**: Create an interesting negotiation with your desired outcome

**Setup (5-10 min)**:
1. Choose scenario variant (standard, hostile, white knight)
2. Configure ALL agents' parameters via sliders
3. Set initial information asymmetries
4. Define your success criteria

**Gameplay (30-60 min)**:
- Watch the simulation unfold in accelerated time
- Use intervention tokens (5 per day) to nudge events
- Pause anytime to read agent thoughts/memories
- Fast-forward through mundane activities

**Experience**: Like directing a film or playing The Sims. You set up dominoes and watch them fall, occasionally pushing one.

---

### Competitive 2-Player Mode

**Players Are**:
- Player 1: "Advisor" to Tom Moreno (Seller)
- Player 2: "Advisor" to Victoria Chen (Buyer)

**Objective**: Achieve the best deal for your side

**Setup (10 min)**:
1. Each player secretly configures their agent's parameters
2. Each player writes 3 "seed memories" for their agent
3. Players set their personal victory thresholds (price + terms)

**Gameplay (45-90 min)**:

| Phase | Duration | Activity |
|-------|----------|----------|
| Day Start | 2 min | Review overnight reflections, plan interventions |
| Morning | 10 min | Watch simulation, use up to 2 interventions |
| Midday | 5 min | Brief pause, see summary, 1 intervention each |
| Afternoon | 10 min | Watch simulation, use up to 2 interventions |
| Day End | 5 min | Review day's events, see agent reflections |
| Night | 3 min | Secretly adjust 2 parameters for next day |

**Interventions Available**:
- "Inner Voice" (tell your agent something)
- "Tip Off" (give your agent information)
- "Arrange Meeting" (force two agents to encounter each other)
- "Plant Rumor" (introduce information via third party)
- "Emergency Call" (pull your agent out of a conversation)

**Victory**:
- Seller wins: Final price > $950K AND employee retention > 12 months
- Buyer wins: Final price < $850K AND close within 5 days
- Draw: Deal closes between thresholds
- Mutual loss: Deal falls through

---

### Team Mode (3-4 Players)

**Players Are**:
- Player 1: Seller Advisor (Tom)
- Player 2: Buyer Advisor (Victoria)
- Player 3: Community Representative (controls Isabella, Sam, Journalist)
- Player 4 (optional): Employee Representative (controls John, other staff)

**Objective**: Each player has different victory conditions

**Setup (15 min)**:
1. Players draft which agents they influence (snake draft for 4 players)
2. Each player configures their agents secretly
3. Team meeting: Players 1+4 vs Players 2+3 (or free-for-all)

**Gameplay**:
Same structure as 2-player, but with alliance dynamics:
- Players 3 and 4 can be "swing votes" courted by both sides
- Community/Employee players can be bribed with promises
- Shifting alliances as negotiation evolves

**Victory Conditions**:

| Player | Win Condition |
|--------|---------------|
| Seller | High price + good terms |
| Buyer | Low price + quick close |
| Community | Local character preserved OR significant community benefits |
| Employee | Job guarantees + good severance + respect shown |

**Interaction Between Players**:
- Private chat channels for alliance discussions
- Public "press conference" moments where players make statements
- Binding and non-binding promises tracked by game

---

### Full Simulation (5-8 Players)

**Players Are**: Each controls 1-2 agents

| Players | Agent Assignment |
|---------|-----------------|
| 5 | Tom, Victoria, John, Isabella, Sam |
| 6 | + Jane Moreno |
| 7 | + Marcus (Lawyer) |
| 8 | + Journalist |

**Objective**: Achieve your agent's personal goals

**Setup (20 min)**:
1. Players choose or are assigned agents
2. Each player receives secret "true objectives" card
3. Players configure their agents (some parameters hidden from others)
4. 5-minute "backstory" phase where players can establish pre-existing relationships

**Gameplay**:

The simulation runs in "scenes" rather than continuous time:

```
SCENE STRUCTURE (each ~5 min):

1. SETTING ANNOUNCEMENT
   "Morning at Hobbs Cafe. Present: Victoria, Isabella, John"

2. AGENT ACTIONS
   - Agents controlled by present players act
   - Players type dialogue suggestions (agent may or may not use them)
   - Players can use 1 intervention per scene

3. OBSERVATION
   - All players see the conversation unfold
   - Non-present players can "check phone" for rumors

4. REFLECTION
   - Brief pause showing each present agent's private thoughts
   - Only visible to controlling player
```

**Player Input Methods**:

| Method | Description | Frequency |
|--------|-------------|-----------|
| Dialogue Suggestion | Type what you want agent to say | Unlimited, but agent interprets |
| Hard Directive | Agent MUST include this point | 2 per day |
| Inner Voice | Private thought injection | 3 per day |
| Veto | Stop agent from saying something | 1 per day |

**The Twist**: Agents have autonomy. Your "dialogue suggestion" is interpreted by the AI. If you tell Tom to "reject the offer angrily," he might do it politely if his parameters favor diplomacy.

---

## User Interface Design

### Main Screen Layout

```
┌────────────────────────────────────────────────────────────────────┐
│  DAY 3 - 2:30 PM                              ⏸️ Pause  ⏩ Speed  │
├──────────────────────────┬─────────────────────────────────────────┤
│                          │                                         │
│    SMALLVILLE MAP        │         ACTIVE SCENE                    │
│    [Visual town view]    │                                         │
│                          │   Location: Hobbs Cafe                  │
│    🔵 Tom - Market       │                                         │
│    🔴 Victoria - Cafe    │   Victoria: "I understand this store    │
│    🟢 Isabella - Cafe    │   means a lot to the community. That's  │
│    🟡 John - Market      │   why FreshMart wants to preserve..."   │
│                          │                                         │
│    [Click agent for      │   Isabella: "Preserve? Like you         │
│     status popup]        │   preserved Miller's Hardware in        │
│                          │   Oakville? They're a parking lot now." │
│                          │                                         │
├──────────────────────────┼─────────────────────────────────────────┤
│  YOUR AGENTS             │   INTERVENTION PANEL                    │
│  ┌──────────────────┐    │   ┌─────────────────────────────────┐   │
│  │ Tom Moreno       │    │   │ 🎤 Inner Voice [2 remaining]    │   │
│  │ Mood: Anxious    │    │   │ 💬 Suggest Dialogue             │   │
│  │ Trust: ██████░░  │    │   │ 📞 Emergency Call [1 remaining] │   │
│  │ [View Thoughts]  │    │   │ 🗣️ Plant Rumor [1 remaining]    │   │
│  └──────────────────┘    │   └─────────────────────────────────┘   │
│                          │                                         │
│  DEAL STATUS             │   YOUR INTERVENTIONS TODAY: 3/5 used    │
│  Current Offer: $875K    │                                         │
│  Gap: $175K              │                                         │
│  Days Left: 4            │                                         │
└──────────────────────────┴─────────────────────────────────────────┘
```

### Agent Thought Panel (Click to Expand)

```
┌─────────────────────────────────────────────────┐
│ TOM MORENO - Private View (only you can see)   │
├─────────────────────────────────────────────────┤
│ CURRENT THOUGHTS:                               │
│ "Victoria seems more genuine than I expected.   │
│  But Isabella's comment about Oakville worries  │
│  me. I should ask about their track record."    │
│                                                 │
│ RECENT MEMORIES:                                │
│ • Victoria mentioned her grandfather's store    │
│ • Jane said we should take any offer over $900K │
│ • John is worried about his benefits            │
│                                                 │
│ REFLECTING ON:                                  │
│ "Is FreshMart really different from other       │
│  chains, or is Victoria just a good salesman?"  │
│                                                 │
│ [Inject Inner Voice]  [View Full Memory Stream] │
└─────────────────────────────────────────────────┘
```

### Information Spread Tracker

```
┌─────────────────────────────────────────────────┐
│ INFORMATION: "FreshMart's deadline is Friday"  │
├─────────────────────────────────────────────────┤
│ Origin: Victoria (slipped in conversation)      │
│                                                 │
│ Who Knows:        How They Learned:             │
│ ✓ Victoria        (origin)                      │
│ ✓ Tom             Heard directly                │
│ ✓ Jane            Tom told her at dinner        │
│ ✓ Isabella        Overheard at cafe             │
│ ✗ John            Doesn't know yet              │
│ ✗ Sam             Doesn't know yet              │
│                                                 │
│ Spread Prediction: 80% chance Sam knows by EOD  │
└─────────────────────────────────────────────────┘
```

---

## Session Structures

### Quick Game (30-45 min)
- 3 simulated days
- Accelerated time (1 day = 10 min)
- Fewer intervention points
- Pre-set agent configurations
- Best for: Learning the game, lunch break play

### Standard Game (60-90 min)
- 5 simulated days
- Normal time (1 day = 15 min)
- Full intervention system
- Custom agent configuration
- Best for: Regular play sessions

### Extended Campaign (2-3 hours)
- 7 simulated days
- Detailed time (1 day = 20 min)
- Full configuration + mid-game adjustments
- Includes "night phase" negotiations
- Best for: Dedicated game nights

### Async/Play-by-Post Mode
- 1 day = 24 real hours
- Players submit interventions via app
- Simulation runs overnight
- Morning summary of events
- Best for: Remote groups, busy schedules

---

## Detailed Turn Sequence (Standard 2-Player)

### Day Start Phase (2 min)

**What Happens**:
1. Both players see "overnight summary"
   - What agents thought about while sleeping
   - Any reflections generated
   - Updated relationship graph

2. Players review their intervention tokens
   - 5 tokens refresh each day
   - Unused tokens don't carry over

3. Brief planning moment
   - See today's scheduled events (meetings, etc.)
   - Decide intervention priorities

**Screen Shows**:
```
╔════════════════════════════════════════════════════╗
║  DAWN OF DAY 3                                     ║
╠════════════════════════════════════════════════════╣
║  OVERNIGHT REFLECTIONS:                            ║
║                                                    ║
║  Tom: "Victoria's offer isn't as bad as I          ║
║  thought, but I'm worried about John and the       ║
║  others. Maybe I should talk to them tomorrow."    ║
║                                                    ║
║  Victoria: "Tom is proud but not unreasonable.     ║
║  If I can get the community on board, he might     ║
║  feel better about selling."                       ║
║                                                    ║
║  TODAY'S SCHEDULED EVENTS:                         ║
║  • 9 AM: Tom opens store                           ║
║  • 10 AM: Victoria due diligence at Town Hall      ║
║  • 12 PM: Lunch crowd at Hobbs Cafe                ║
║  • 3 PM: [Nothing scheduled - emergent]            ║
║                                                    ║
║  YOUR TOKENS: 🟡🟡🟡🟡🟡 (5 available)              ║
║                                                    ║
║           [BEGIN DAY 3]                            ║
╚════════════════════════════════════════════════════╝
```

### Morning Phase (10 min real-time)

**What Happens**:
1. Simulation runs from 7 AM to 12 PM game time
2. Players watch events unfold
3. Can pause anytime (costs nothing)
4. Can intervene (costs tokens)

**Typical Events**:
- Agents do morning routines
- Casual encounters (who's at the cafe?)
- Work activities
- Gossip spreads

**Intervention Example**:

*Player 1 sees Victoria heading to the pharmacy to talk to John*

Player 1 thinks: "I don't want Victoria building rapport with John without Tom present"

Player 1 uses "Arrange Meeting" token:
```
┌─────────────────────────────────────────────┐
│ ARRANGE MEETING                             │
│                                             │
│ Bring together:                             │
│ [Tom Moreno     ▼] and [John Lin       ▼]  │
│                                             │
│ Location: [The Pharmacy Counter       ▼]    │
│                                             │
│ Reason (optional):                          │
│ [Tom remembers he needs to discuss the      │
│  schedule with John                      ]  │
│                                             │
│ Cost: 1 token                               │
│            [CONFIRM]  [CANCEL]              │
└─────────────────────────────────────────────┘
```

Result: Tom suddenly decides to check on John, arriving just as Victoria does. Three-way conversation ensues instead of Victoria-John private chat.

### Midday Break (5 min real-time)

**What Happens**:
1. Simulation pauses at noon
2. Summary of morning events
3. Each player gets 1 free "check-in" with their agent
4. Optional intervention

**Screen Shows**:
```
╔════════════════════════════════════════════════════╗
║  MIDDAY REPORT - 12:00 PM                          ║
╠════════════════════════════════════════════════════╣
║  MORNING SUMMARY:                                  ║
║                                                    ║
║  • Victoria visited Town Hall (due diligence)      ║
║  • Isabella told 3 customers about the sale        ║
║  • Tom, Victoria, and John had conversation        ║
║    at pharmacy (Victoria asked about customers,    ║
║    John was guarded, Tom observed)                 ║
║  • Sam posted on social media: "Watching the       ║
║    Willow Market situation closely"                ║
║                                                    ║
║  DEAL STATUS:                                      ║
║  Current Offer: $850K → No change                  ║
║  Tom's Disposition: Wary but open                  ║
║  Victoria's Confidence: Medium                     ║
║                                                    ║
║  FREE CHECK-IN: What is your agent thinking?       ║
║           [VIEW TOM'S THOUGHTS]                    ║
╚════════════════════════════════════════════════════╝
```

### Afternoon Phase (10 min real-time)

Same structure as morning but often more eventful:
- Formal meetings more likely
- Deadline pressure builds
- End-of-day decisions loom

### Day End Phase (5 min real-time)

**What Happens**:
1. See full day summary
2. Watch agent evening reflections
3. See relationship changes visualized
4. Set up for next day

**Screen Shows**:
```
╔════════════════════════════════════════════════════╗
║  END OF DAY 3                                      ║
╠════════════════════════════════════════════════════╣
║  KEY EVENTS:                                       ║
║  • Formal offer meeting (no change in price)       ║
║  • Victoria earned +10 trust with Isabella         ║
║  • John expressed concerns to Tom privately        ║
║  • Journalist interviewed Victoria                 ║
║                                                    ║
║  RELATIONSHIP CHANGES:                             ║
║  Victoria ←→ Isabella: ░░░▓▓▓░░░ (+10)            ║
║  Tom ←→ Victoria:      ░░░░▓▓▓░░ (+5)             ║
║  John ←→ Victoria:     ░░▓░░░░░░ (-5)             ║
║                                                    ║
║  DEAL PROGRESS:                                    ║
║  [░░░░░░░▓▓▓░░░░░░░░░░] 35% to close              ║
║                                                    ║
║  DAYS REMAINING: 4                                 ║
║                                                    ║
║           [CONTINUE TO NIGHT PHASE]                ║
╚════════════════════════════════════════════════════╝
```

### Night Phase (3 min real-time)

**What Happens**:
1. Agents "sleep" - no active simulation
2. Players can secretly adjust UP TO 2 parameters
3. Players can write 1 "dream seed" (memory injection)

**Strategic Moment**:
This is where players adapt to what they learned:

*Player 2 (Victoria's advisor) thinks: "Isabella is key. Victoria needs to care more about community relations."*

Adjustment:
```
┌─────────────────────────────────────────────┐
│ NIGHT PHASE ADJUSTMENT (Secret)             │
│                                             │
│ You may adjust up to 2 parameters:          │
│                                             │
│ ☑ Community Relations Priority              │
│   [▓▓▓▓▓▓░░░░] 50 → [▓▓▓▓▓▓▓▓░░] 70        │
│                                             │
│ ☑ Information Transparency                  │
│   [▓▓▓░░░░░░░] 30 → [▓▓▓▓▓░░░░░] 50        │
│                                             │
│ ☐ Risk Tolerance (unchanged)                │
│ ☐ Deadline Sensitivity (unchanged)          │
│                                             │
│ DREAM SEED (optional):                      │
│ [Victoria remembers her grandmother saying  │
│  'business is about people, not numbers' ]  │
│                                             │
│           [CONFIRM AND SLEEP]               │
└─────────────────────────────────────────────┘
```

---

## Intervention Types (Detailed)

### Inner Voice (Most Common)
**Cost**: 1 token
**Effect**: Agent receives a thought as if they thought it themselves
**Limitation**: Agent may ignore if contradicts personality

**Examples**:
- "You should ask about the employee retention clause"
- "Victoria seems nervous—maybe she has a deadline"
- "Don't reveal your minimum price yet"

**UI**:
```
┌─────────────────────────────────────────────┐
│ INNER VOICE for Tom                         │
│                                             │
│ Inject thought:                             │
│ ┌─────────────────────────────────────────┐ │
│ │ You should ask Victoria about what      │ │
│ │ happened to the employees at their last │ │
│ │ acquisition.                            │ │
│ └─────────────────────────────────────────┘ │
│                                             │
│ Strength: ○ Suggestion  ● Urge  ○ Compel   │
│ (Compel costs 2 tokens)                     │
│                                             │
│           [INJECT - 1 TOKEN]                │
└─────────────────────────────────────────────┘
```

### Arrange Meeting
**Cost**: 1 token
**Effect**: Two agents encounter each other
**Limitation**: Can't force specific conversation topics

### Plant Rumor
**Cost**: 2 tokens
**Effect**: Information enters circulation via unnamed source
**Limitation**: May be disbelieved or distorted as it spreads

**Example**:
```
┌─────────────────────────────────────────────┐
│ PLANT RUMOR                                 │
│                                             │
│ The rumor:                                  │
│ ┌─────────────────────────────────────────┐ │
│ │ Someone heard that FreshMart's board    │ │
│ │ is unhappy with Victoria's slow         │ │
│ │ progress on acquisitions.               │ │
│ └─────────────────────────────────────────┘ │
│                                             │
│ First recipient: [Isabella Rodriguez  ▼]    │
│                                             │
│ Credibility: ○ Weak  ● Moderate  ○ Strong  │
│ (Strong costs 3 tokens)                     │
│                                             │
│           [PLANT - 2 TOKENS]                │
└─────────────────────────────────────────────┘
```

### Emergency Call
**Cost**: 1 token
**Effect**: Your agent must leave current conversation
**Limitation**: Looks suspicious if overused

### Block Information
**Cost**: 2 tokens
**Effect**: Prevent one piece of information from spreading for rest of day
**Limitation**: Only delays, doesn't prevent permanently

### Public Statement
**Cost**: 2 tokens
**Effect**: Your agent makes a public declaration (e.g., to journalist)
**Limitation**: Creates commitment that agent must honor

---

## Victory & Scoring

### End Game Triggers
1. Deal closes (signed agreement)
2. Deal explicitly fails (walkaway)
3. Time runs out (7 days)
4. Both parties agree to extend (rare)

### Scoring Rubric (2-Player Competitive)

**Seller Score**:
| Factor | Points |
|--------|--------|
| Final Price | (Price - $700K) / $50K |
| Employee Retention | Months × 2 |
| Legacy Preserved | 0-10 based on terms |
| Relationship with Buyer | 0-5 (affects post-deal) |
| Community Standing | 0-10 based on perception |
| **Max Possible** | ~50 points |

**Buyer Score**:
| Factor | Points |
|--------|--------|
| Price Savings | ($1.1M - Price) / $50K |
| Speed | (7 - Days Used) × 3 |
| Clean Deal | 0-10 based on complications |
| Community Relations | 0-10 (affects operations) |
| Employee Cooperation | 0-5 (affects transition) |
| **Max Possible** | ~50 points |

**Winner**: Higher score, OR if deal falls through, neither wins.

### Alternative Victory Conditions

**Cooperative Mode**: Both players win if deal closes with combined score > 60

**Story Mode**: Win by achieving specific narrative moments (e.g., "Victoria and Tom become friends regardless of deal outcome")

**Chaos Mode**: Points for most dramatic/unexpected outcomes

---

## Spectator Features

### For Players Not in Current Scene
- Can view public information
- "Rumor feed" shows what's spreading
- Can bet tokens on predictions
- Can send "tips" to active players (1 per day)

### For Audience (Streaming-Friendly)
- Omniscient view toggle
- Commentary overlay
- Prediction polls
- Key moment highlights

---

## Sample Complete Turn (2-Player)

### The Setup
- Day 4 of 7
- Current Offer: $850K (Tom wants $1M+)
- Victoria is feeling pressure
- Community sentiment: 60% opposed

### Morning Events (Summarized)

**8:00 AM**: Tom opens store. Player 1 sees thought: "I barely slept. Jane thinks I should just take the offer."

**9:30 AM**: Victoria gets coffee at Hobbs. Isabella is cold to her.

**Player 2 intervention**: Inner Voice to Victoria: "Ask Isabella about her business challenges. Find common ground."

**9:45 AM**: Victoria and Isabella have conversation:
```
Victoria: "Running a small business must have its challenges.
How do you handle the competition from chain cafes?"

Isabella: "We survive because people here value community.
Something a chain wouldn't understand."

Victoria: "I grew up in a town like this. My grandmother
had a shop. I do understand."

Isabella: [Slightly softening] "Then you should understand
why people are worried."
```

**10:30 AM**: Tom hears from customer that Victoria was "chatting up Isabella"

**Player 1 intervention**: Arrange Meeting between Tom and Isabella

**11:00 AM**: Tom visits Hobbs Cafe, talks to Isabella:
```
Tom: "I heard Victoria was in here earlier."

Isabella: "She was. I don't trust her, but... she's not
as corporate as I expected."

Tom: [Player 1 sees thought: "If even Isabella is
softening, maybe I'm being too stubborn?"]
```

### Midday Report
- Victoria: Trust with Isabella +15
- Tom: Doubt increased +10
- Information spread: "Victoria has small-town roots" now known by 4 agents

### Afternoon Events

**1:00 PM**: Victoria calls corporate (Player 2 sees private):
```
Victoria's thought: "I need another $50K in authorization
or this deal won't close. But if I ask, they might
pull me from the assignment."
```

**Player 2 decision point**: Does Victoria ask corporate for more money? (This would be a Compel intervention - 2 tokens)

**2:00 PM**: Tom and Victoria have scheduled meeting

**The Negotiation Scene**:
Both players watch. Each can use 1 intervention during the scene.

```
Victoria: "Tom, I've been thinking about what matters
to you. The legacy, the employees. What if we kept the
Willow Market name? 'Willow Market, a FreshMart partner.'"

Tom: "I appreciate that. But what about John and the others?"

[Player 1 Inner Voice: "Ask for 2-year retention guarantees"]

Tom: "I need guaranteed jobs for at least two years.
Not one. Two."

Victoria: [Calculating] "I can do 18 months with a
review process."

[Player 2 Inner Voice: "Offer the 2 years - it's worth it"]

Victoria: "Actually... let me make a call. I think I
can get you the two years."

Tom: [Player 1 sees thought: "She's actually trying.
Maybe this could work."]
```

### Day End

**Deal Progress**: 35% → 58%
**New Offer**: $875K + 2-year employee retention + name preservation
**Remaining Gap**: $125K on price

**Player Reflections**:
- Player 1: "I'm closer but need to push on price. Maybe leverage the community angle?"
- Player 2: "The terms cost me, but Tom is warming up. Time to close."

### Night Adjustments

**Player 1** secretly increases Tom's "confidence" parameter (he's now more willing to negotiate from strength)

**Player 2** injects dream seed: "Victoria remembers her boss saying 'we need this deal by Friday or we move on'"

Day 5 begins...

---

## Physical/Hybrid Play Options

### Digital-Only
- Full UI as described above
- Discord integration for multiplayer voice
- Mobile companion app for interventions

### Tabletop Hybrid
- Central screen shows simulation
- Physical intervention cards (tokens)
- Secret role cards for hidden agendas
- Physical deal tracker board

### LARP Variant
- Players embody agents directly
- AI provides "whispers" (private prompts)
- Structured scenes with free dialogue
- Facilitator manages simulation state

---

## Accessibility & Onboarding

### Tutorial Mode (15 min)
1. Watch pre-recorded negotiation (5 min)
2. Practice interventions with hints (5 min)
3. Play abbreviated scenario with guidance (5 min)

### Difficulty Levels

| Level | Token Count | Agent Autonomy | Time Pressure |
|-------|-------------|----------------|---------------|
| Casual | 8/day | Agents follow suggestions closely | Relaxed |
| Standard | 5/day | Agents interpret suggestions | Normal |
| Expert | 3/day | Agents act independently | Tight |
| Hardcore | 1/day | Agents may ignore you | Very tight |

### Accessibility Features
- Pause anytime (single-player/cooperative)
- Speed controls (0.5x to 3x)
- Text-to-speech for all dialogue
- High contrast mode for UI
- Colorblind-friendly relationship indicators
