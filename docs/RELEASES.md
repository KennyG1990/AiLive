# 📦 AiLive Releases & Version History

[![Home](https://img.shields.io/badge/🌌_AiLive_Home-1d3557?style=for-the-badge)](../README.md)
[![Download AiLive](https://img.shields.io/badge/🚀_Download_AiLive-00b4d8?style=for-the-badge)](https://github.com/KennyG1990/AiLive/releases)
[![Player Guide](https://img.shields.io/badge/📖_Player_Guide-f77f00?style=for-the-badge)](PLAYER-GUIDE.md)
[![Read Docs](https://img.shields.io/badge/📚_Read_Docs-2a9d8f?style=for-the-badge)](READ-DOCS.md)
[![Under the Hood](https://img.shields.io/badge/🛠️_Under_the_Hood-e63946?style=for-the-badge)](UNDER-THE-HOOD.md)
[![Feature Notes](https://img.shields.io/badge/📋_Feature_Notes-7209b7?style=for-the-badge)](FEATURES-AND-DEVELOPMENT.md)
[![Discord](https://img.shields.io/badge/💬_Join_the_Fleet-5865F2?style=for-the-badge)](https://discord.gg/5zwxzRvDY)

---

## 🚀 Latest Release: `v3.8.6-rc.1` — *Love Takes Time*

> 📥 **[Download `x4_AiLive-3.8.6.zip` on GitHub Releases](https://github.com/KennyG1990/AiLive/releases/tag/v3.8.6-rc.1)**
> *(Always download the **`x4_AiLive-*.zip`** package under **Assets**—do not download GitHub's automatic "Source code" zip!)*

**Upgrading from `3.8.5` or earlier 3.x:** replace the whole `x4_ai_influence` folder, make sure X4's **Protected UI Mode** is off, then restart X4 and load your save. The extension list shows **3.86**. Keep a backup of your save, and a second save slot.

### ⚠️ Still important if you skipped `2.4.0`: the save-safety fix
Builds **`2.3.0` and earlier** could corrupt AiLive's saved memory if the AI model emitted multibyte typographic characters that were split in half during string truncation. **`v2.4.0-rc.1` and later sanitize every text string before it reaches the save.**

---

## 🗓️ Release Timeline & What's Inside Each Build

### 📦 [`v3.8.6-rc.1` — Love Takes Time](https://github.com/KennyG1990/AiLive/releases/tag/v3.8.6-rc.1) *(Dec 22, 2026)*
**Builds 1196-1229 on top of 3.8.5 RC1.** **A beta: expect bugs.**

* **New (seen in game):** what you say to each other is kept for the whole campaign and found by meaning; romance that is earned step by step, with a wedding, crew who talk, and an end when it is over; shipmates who are people to each other; easier written pasts; your captains choose in a fight and take `/approve` or `/belay`, and may escort a trader under attack; other realms' captains know the odds; a private conversation on your own model (off by default).
* **Settings:** *Word gets around*, *Partners can leave you*, and *Defend allied stations*, now on by default.
* **Built, waiting to be seen:** captains defending a friendly station; a partner hearing of your wedding to another; salvage captains going for a wreck; traders and escorts returning when it is quiet.
* **Known:** romance is for people in your own service; rarely, a save can lose some text when it is written (keep a second save slot).

### 📦 [`v3.8.5-rc.1` — A Crew of Your Own](https://github.com/KennyG1990/AiLive/releases/tag/v3.8.5-rc.1) *(Dec 19, 2026)*
**Builds 1168-1195 on top of 3.8.4 RC1.** **A beta: expect bugs.**

* **New (seen in game):** companions - name anyone in your service your wingman, right hand, friend, family or rival, give them traits and a note, and write their past with 'you pick' blanks that FILL THE BLANKS drafts; WORLD > YOUR PEOPLE finds any captain or crew member by name; a line that would bind them instead of telling their past is set aside; shipmates know each other; personal talk stays personal; memories read like memories and say how long ago.
* **Fixes (seen in game):** AiLive payments show in the Transaction Log; with Player2, quick readings use its decision service by default.
* **Built, waiting to be seen:** bonds and memories no longer fade with time or SETA; shared deeds build closeness; a Beloved companion; THEIR FILE on the channel; a written past for crew below the captain.
* **Known:** companions must be in your own service; rarely, a save can lose some text when it is written (keep a second save slot).

### 📦 [`v3.8.4-rc.1` — Realms That Fight Back](https://github.com/KennyG1990/AiLive/releases/tag/v3.8.4-rc.1) *(Dec 11, 2026)*
**Builds 1141-1167 on top of 3.8.3 RC1.** **A beta: expect bugs.**

* **New (seen in game):** other realms' captains go after the hostiles in their sectors, even far across them, and pull back from fights they cannot win; station managers call on their realm for protection and real ships answer; denunciations make the news; your own captains report straight (docked means docked, honest morale, condition told once, no promised repairs that are not arranged, orders named as the game names them).
* **Fixes (seen in game):** a new order from another realm's captain replaces his previous one; station managers no longer mistake a lost capital ship for a captured one.
* **Built, waiting to be seen:** a badly damaged captain asks your leave to go for repairs.
* **Known:** docking does not repair a ship and no captain can order repairs yet; rarely, a save can lose some text when it is written (keep a second save slot).

### 📦 [`v3.8.3-rc.1` — A Galaxy That Talks Back](https://github.com/KennyG1990/AiLive/releases/tag/v3.8.3-rc.1) *(Dec 11, 2026)*
**Builds 1123-1140 on top of 3.8.2 RC1.** **A beta: expect bugs.**

* **New (seen in game):** other realms' captains who act on their own make the news, with their reason in their own words (several pilots on one event make one story); station managers quote their station's real wares, stock and prices and nothing else; your pilots answer honestly about morale.
* **Fixes (seen in game):** production favors set real stock aside and create nothing; a governorship lost while you were away shows in the governor's own log; clearing an AiLive Logbook tab right after a load works.
* **Built, waiting to be seen:** a captain who acts in your sector hails you himself; no escort class offered without a ship for it; officers' records and council meetings spread over many frames for fewer stutters. Setting: SETTINGS > SOCIAL > WORLD > Hearing of their acts.
* **Known:** most captains' own decisions are still "hold this sector"; rarely, a save can lose some text when it is written (keep a second save slot).

### 📦 [`v3.8.2-rc.1` — A Logbook of Your Own](https://github.com/KennyG1990/AiLive/releases/tag/v3.8.2-rc.1) *(Dec 10, 2026)*
**Builds 1106-1122 on top of 3.8.1 RC1.** **A beta: expect bugs.**

* **New (seen in game):** AiLive reports can go to their own Logbook tabs (government, military, news, economy, personnel) instead of the Messages inbox: set SETTINGS > OTHER > COMMS > AiLive reports go to > AILIVE TABS; governors send a station miner to prospect for the ore their stations need, give way to your urgent orders and wait an hour after you cancel one; a governed station that is destroyed, captured or left without a manager ends the governorship, with a notice.
* **Fixes (seen in game):** reply traffic spread across frames (the longest reply-handling frame went from about 118 ms to about 2 ms in testing); faction names without stray colour codes; governor titles never blank.
* **Built, waiting to be seen:** clearing a whole AiLive tab, show-on-map from a report, a prospecting miner's probe deployment and return to mining.
* **Known:** a single long reply can still cause a brief hitch; rarely, a save can lose some text when it is written (keep a second save slot); a governorship lost while you were away is missing from the governor's own log.

### 📦 [`v3.8.1-rc.1` — Ships for Hire](https://github.com/KennyG1990/AiLive/releases/tag/v3.8.1-rc.1) *(Dec 9, 2026)*
**Builds 1086-1105 on top of 3.8.0 RC1.** **A beta: expect bugs.**

* **New (seen in game):** hire a warship captain's own ship as an escort by conversation, with the price and cancellation terms on a card before anything is charged; captains check what is free as soon as you open the channel; with escort charters off no captain takes your money for one; governors fix what they can at your stations within your allowance and report only what they did.
* **Faster (seen in game):** officers, inbox and world state are back about 3 seconds after a save loads instead of over several minutes; a smaller slowdown in the first minutes after a load.
* **Built, waiting to be seen:** council offensives with real fleets, convoy escorts, passes honoured by police and pirates, refunds paid later, officers held to their word, Jev (optional).
* **Known:** rarely, a save can lose some text when it is written (a game-engine timing issue; this release moves the mod's own messages onto a safer path); keep a second save slot.

### 📦 [`v3.8.0-rc.1` — Their Own People](https://github.com/KennyG1990/AiLive/releases/tag/v3.8.0-rc.1) *(Dec 8, 2026)*
**Builds 1028-1085 on top of 3.7.2 RC1.** **A beta: expect bugs.**

* **New (seen in game):** your own crew take their race's temperament and know what they are by birth; CORPS officers get a life story from their own people; type 1, 2 or 3 to say a suggested line; safe passage agreed in conversation and paid once.
* **Fixed (seen in game):** records the game dropped from a save come back from the mod's backup journal; the journal stays small (420 MB to 33 MB in testing); honours, ranks and service history are kept as earned; your own crew never ask you for payment.
* **Built, waiting to be seen:** escort charters in conversation, council offensives with real fleets, convoy escorts, passes honoured by police and pirates, refunds paid later, officers held to their word, Jev (optional).
* **Known:** rarely, a save can lose some text when it is written (a game-engine timing issue); keep a second save slot.

### 📦 [`v3.7.2-rc.1` — Honest Receipts](https://github.com/KennyG1990/AiLive/releases/tag/v3.7.2-rc.1) *(Nov 30, 2026)*
**Builds 1018-1027 on top of 3.7.1 RC1.** **A beta: expect bugs.**

* **New (seen in game):** realm trade pacts delivered end to end on real freighters - loaded at the seller's factory, sold at the buyer, shipment after shipment.
* **Fixed:** trade deliveries record what the buyer really paid; no denunciation for receiving a gift, a pact or a paid peace; a council called into session really sits and a binding decree is not taken as refused when the council only waits; the news names the realm that spoke out; officers report only on enemies you have observed; no unrelated memories in conversation; ending a blockade no longer cancels a guard's other orders; a test tool that could create ships was removed.

### 📦 [`v3.7.1-rc.1` — Honest Trade](https://github.com/KennyG1990/AiLive/releases/tag/v3.7.1-rc.1) *(Nov 30, 2026)*
**Builds 1011-1017 on top of 3.7.0 RC1.** **A beta: expect bugs. 3.7.0 RC1 users should update.**

* **Fixed:** realms strike trade deals only between stations a freighter can actually reach; a pact that cannot ship says why and lapses; a freighter that reaches a buyer who cannot pay yet waits and tries again before the delivery fails; switching blockades to rivals only stops turning back allies at once, and ending one leaves other operations' orders alone; councils remember their recent spending across a reload; a test command left in 3.7.0 RC1 no longer works for players.
* **Changed:** a station manager's production favour now sets real stock aside for you for two hours instead of creating goods.

### 📦 [`v3.7.0-rc.1` — Real Ships, Real Deals](https://github.com/KennyG1990/AiLive/releases/tag/v3.7.0-rc.1) *(Nov 30, 2026)*
**Builds 988-1010 on top of 3.6.0 RC1.** **A beta: expect bugs.**

* **New (seen in game):** realm trade travels on real freighters that load at the seller and sell at the buyer, paid on arrival - nothing moves by itself; realms only bargain between a station that really sells and one that really buys; a deal that cannot ship lapses and the news says why; a realm's council calls itself into session when something big happens to it, and its captains in the sector hold and fight; blockades - a realm's warships turn back a rival's miners and freighters in its richest sector (POLITICAL > COUNCILS > Realms blockade rich sectors).
* **Built, waiting to be seen:** trade pacts that send their own freighters shipment by shipment; councils spending their treasury on warships from their own yards, aid to allies and new miners and freighters; opt-in error reports to the author (OTHER > CONNECTION, OFF by default; nothing is sent yet).

### 📦 [`v3.6.0-rc.1` — The World Lives](https://github.com/KennyG1990/AiLive/releases/tag/v3.6.0-rc.1) *(Nov 29, 2026)*
**Builds 957-987 on top of 3.5.2 RC1.** **A beta: expect bugs.**

* **New (seen in game):** the galaxy acts on its own - your officers, every realm's council and the station managers who witness an event decide what to do, and each act is real and reported; officers engage attackers when one of your ships is hit; councils publicly denounce the realm that wronged them and the denounced council must answer; realms run multi-step operations with their own warships until they complete; an officer acting on his own never speaks or appoints in your name. Settings: SOCIAL > WORLD (Independent initiative, Who acts on events), MILITARY > AI FORCES (Realm military operations).
* **Built, waiting to be seen:** coalitions that rise over days (murmurs, grievance, a named coalition) and ebb; councils and officers weighing a war by five factors, with Art of War framing for officers who have read it; station managers of other realms reacting to events in their sector; Czech, Polish and other accented letters in the dashboard and news pop-up (thanks MrMikeCZE).

### 📦 [`v3.5.2-rc.1` — Stopped and Searched](https://github.com/KennyG1990/AiLive/releases/tag/v3.5.2-rc.1) *(Nov 29, 2026)*
**Builds 948-956 on top of 3.5.1 RC1.** **A beta: expect bugs.**

* **New (seen in game):** traffic stops hold - with stops set to WHEN ORDERED an escort leaves its post, halts and searches the freighter, waves it on and rejoins its post, and its pilot reports exactly that; a stop that loses its target says so.
* **Built, waiting to be seen:** a ship sent away for a stop is no longer reported as having its escort cancelled; ships on mod orders keep their notes, carrier orders load cleanly, and the workforce scan and other ships' hacks no longer flood the game log.
* **Known:** an officer can still ask which freighter you mean after sending a patrol; a head of state such as Queen Polypheides is spoken to as ordinary crew (being fixed); earnings start empty.

### 📦 [`v3.5.1-rc.1` — Plainly Said](https://github.com/KennyG1990/AiLive/releases/tag/v3.5.1-rc.1) *(Nov 28, 2026)*
**Builds 937-947 on top of 3.5.0 RC1.** **A beta: expect bugs.**

* **New (seen in game):** the simple REALMS page says how each realm's wars are going (winning, bleeding, evenly fought); the simple TODAY page says whether people settle where you are; GOVERNMENT's workers follow real change; POWER > TRADE tidied.
* **Built, waiting to be seen:** an officer no longer reports a running move as cancelled after an escape manoeuvre; councils, governors, station managers, spies, exams, appointments, loans, military requests, trade and inspections read loosely worded model answers more reliably; TODAY lists your laws and FLEET your latest prize; traffic stops (off by default) understand longer orders and travelling patrols.
* **Known:** a traffic stop by an escort defending its commander can be cancelled at once; an officer can call a dispatched stop impossible; "here instead" is not understood yet; earnings start empty.

### 📦 [`v3.5.0-rc.1` — Counting the Cost](https://github.com/KennyG1990/AiLive/releases/tag/v3.5.0-rc.1) *(Nov 28, 2026)*
**Builds 923-936 on top of 3.4.1 RC1.** **A beta: expect bugs.**

* **New (seen in game):** INFLUENCE > THE LEDGER keeps each side's losses in the wars you know of; GOVERNMENT > A PLACE YOU HOLD shows a sector's workers - appeal, labour policy, arrivals and departures, what drives them away; POWER > TRADE shows what your ships and stations earned this week (counting starts at install); the simple TODAY page sums the week; captains' short answers are read more reliably and an unclear one is asked again.
* **Built, waiting to be seen:** prizes taken when a crippled hostile strikes its colours; carriers that keep their distance and recall their wings; industrial espionage (blueprint theft, both ways); recon that pays (scans, anomaly exits, trade subscriptions, discounts); traffic stops for your laws (off by default); a lighter, spread-out world tick.
* **Known:** a traffic stop order can misread a long sentence; an officer can report a move as cancelled while the ship is under way after an escape manoeuvre; earnings start empty.

### 📦 [`v3.4.1-rc.1` — Know the Ground](https://github.com/KennyG1990/AiLive/releases/tag/v3.4.1-rc.1) *(Nov 28, 2026)*
**Builds 912-922 on top of 3.4.0 RC1.** **A beta: expect bugs.**

* **New (seen in game):** DOSSIER > THEIR SPACE lists the sectors you know of a realm as critical, contested, border or core, and every realm's councils, governors and admirals weigh the same map; "all three escort my ship" after a patrol now includes the patrol ship; a new order in mid-operation cancels the old operation's waiting steps.
* **Built, waiting to be seen:** war ledgers tally each side's losses for councils, situation reports and weekly news (runs with POLITICAL > COUNCILS); a time limit in a chained order stays with its own step.
* **Fixed:** an operation confirmed in a second message now waits step by step.
* **Known:** "all three" as a fresh order can miss a ship outside the admiral's wing; a cut-off reply can promise an order that never went out; a return step named by a short sector name can start early; comm END sometimes ignores a click right after a reply

### 📦 [`v3.4.0-rc.1` — Operations in Motion](https://github.com/KennyG1990/AiLive/releases/tag/v3.4.0-rc.1) *(Nov 28, 2026)*
**Builds 894-912 on top of 3.3.0 RC1.** **A beta: expect bugs.**

* **New (seen in game):** give an admiral a whole operation in one message - scout, then patrol, then escort - and each step waits for the one before it to really end; FLEET > OPERATION shows every phase as it happens (MILITARY > ORDERS "A chained order"); timed patrols end on time even when the ship fights; scouts sent into an uncharted sector are refused honestly before anything is ordered; a pilot seated in your chain of command acts as an officer; `/swapcaptains` exchanges two captains by shuttle; an enlisted pilot's refusal names the setting that lets them command; typed text in a conversation stays put.
* **Built, waiting to be seen:** construction sites remember the materials you sold them (ECONOMIC > CONTRACTS "Construction supply deliveries"); faction talks stay inside their councils' decisions; a droneless capital ship is told it cannot buy at a droneless station; councils stop offering deals to realms that cannot answer.
* **Fixed:** an escort ordered to "the Commander" guards your ship; the captain swap reads the real helms.
* **Known:** an operation confirmed in a second message runs all at once (give it in one message for now); comm END sometimes ignores a click right after a reply

### 📦 [`v3.3.0-rc.1` — By Their Own Word](https://github.com/KennyG1990/AiLive/releases/tag/v3.3.0-rc.1) *(Nov 27, 2026)*
**Builds 881-893 on top of 3.2.0 RC1.** **A beta: expect bugs.**

* **New (seen in game):** offer a civilian pilot a commission in conversation and their own answer decides it; civilians are no longer briefed like serving officers; WHAT'S NEW in SETTINGS - each release in plain words, the version you run, CHECK FOR UPDATES and a JOIN THE DISCORD button; a cleaner hub header; Simplified FLEET folds idle ships, TODAY shows what your fleet is doing and nearby enemies, PEOPLE shows loyalty and character with GIVE AN ORDER.
* **Built, waiting to be seen:** allies who come to your defence (POLITICAL > DIPLOMACY "Allied defence"); governors seat captains on their own (ECONOMIC > GOVERNORS); warships sold with promises; starving equipment docks post supply contracts and managers may call you; partly kept supply contracts graded fairly; a newer release previewed on WHAT'S NEW.
* **Fixed:** an accepted commission recorded at once, even right after a load; the settings search while WHAT'S NEW is open.
* **Known:** comm END sometimes ignores a click right after a reply - hold the click, or click the text box first

### 📦 [`v3.2.0-rc.1` — Governors at Work, Civilians at Peace](https://github.com/KennyG1990/AiLive/releases/tag/v3.2.0-rc.1) *(Nov 26, 2026)*
**Builds 870-880 on top of 3.1.0 RC1.** **A beta: expect bugs.**

* **New (seen in game):** civilian ships are civilians - miners, traders and builders fly for you outside the navy (no rank, post, medals, school or eulogies), follow the commander of a fleet you put them in, and join the navy only by taking a commission (MILITARY > PROMOTIONS "Civilian pilots serve as", CIVILIAN CREW now the default); your governor fits cargo drones to his stations at your word, or on his own within ten a review (ECONOMIC > GOVERNORS "Governors fit station drones"); the peace between you and a realm on its DOSSIER; an order to your own governor rolls no dice.
* **Built, waiting to be seen:** your governor seats a captain from a ship's own crew (ECONOMIC > GOVERNORS "Governors seat captains"); ordered cargo drones arriving; a supply contract paid in advance by a realm on good terms with you.
* **Fixed:** the CORPS roster with civilian pilots; a governor's drone order raised twice; the station a governor picks for drones.
* **Known:** comm END sometimes ignores a click right after a reply

### 📦 [`v3.1.0-rc.1` — Peace Has a Price](https://github.com/KennyG1990/AiLive/releases/tag/v3.1.0-rc.1) *(Nov 26, 2026)*
**Builds 861-869 on top of 3.0.9 RC1.** **A beta: expect bugs.**

* **New (seen in game):** buy your way out of a war - offer peace with reparations, a council may name its price, you pay in conversation and the war ends (POLITICAL > DIPLOMACY "Councils may ask you for reparations"); a welcome walkthrough for new saves (how busy the galaxy is and what it costs, how deep command goes, Simplified or Classic); the Simplified interface complete - REALMS, PEOPLE, FLEET and SETTINGS, with counts on the tabs; break-off lines you set are obeyed exactly, and OUR DOCTRINE shows them as STANDING ORDERS; governors' SHIP ORDERS and THE LOG on GOVERNMENT, with ECONOMIC > GOVERNORS "Governors order warships".
* **Built, waiting to be seen:** a ceasefire follows peace with you (POLITICAL > DIPLOMACY); a governor proposing a warship at a yard in his space; supply contracts with an advance (ECONOMIC > CONTRACTS); a set break-off line obeyed in a real fight.
* **Fixed:** the Simplified fold label and the odds while folded; telling an envoy you will pay agreed reparations is no longer read as a lie.
* **Known:** comm END sometimes ignores a click right after a reply

### 📦 [`v3.0.9-rc.1` — A Simpler Way In](https://github.com/KennyG1990/AiLive/releases/tag/v3.0.9-rc.1) *(Nov 25, 2026)*
**Eleven builds on top of 3.0.8 RC1.** **A beta: expect bugs.**

* **New (seen in game):** a Simplified interface beside Classic (OTHER > INTERFACE "Interface": CLASSIC / SIMPLIFIED) - TODAY shows what needs you, what was reported since you last looked, your situation and who to talk to; talking in Simplified shows the person, their post and their mood, with the attempt buttons folded; relations read on the game's own scale; rival spies steal real secrets; the other side at the table knows its real treasury; type a sum at the table; station-for-ware deals; a courier's reply in the carrier's voice; a repeated consult sends a fresh question; storylines name realms as the game does; court "last dealt with" in plain time; a settings row whose master switch is OFF says so.
* **Built, waiting to be seen:** realms bargain over trade (ECONOMIC > MARKETS); politics news once a day; warship-sale prices with separators and "a reported" when unconfirmed; civilian pilots as officers, NCOs or crew (MILITARY > PROMOTIONS, default unchanged).
* **Known:** CIVILIAN CREW does not yet reach the comm window (leave OFFICERS); in Simplified the fold label is cut off and the odds show while folded; comm END sometimes ignores a click right after a reply

### 📦 [`v3.0.8-rc.1` — Know Your Rival](https://github.com/KennyG1990/AiLive/releases/tag/v3.0.8-rc.1) *(Nov 25, 2026)*
**Twelve builds on top of 3.0.7 RC1.** **A beta: expect bugs.**

* **New (seen in game):** THEIR DOCTRINE - rival realms' tenets and changes when you have the intel (POLITICAL > COUNCILS "Rival doctrine visible": WITH INTEL / ALWAYS); a fence on an unknown place warns you; a fairer negotiation table (RESTORE THEIR TERMS, a lost answer costs no round, argument costs written down, the deal's real price cap, ECONOMIC > NEGOTIATION "Credit steps at the table": 10K / 100K / 1M); walking away returns you to the conversation; negotiations use your LEADERS model; officers say truly where their ship is; letters carried by ship report the answer as pending until it is back; destructive switches take two presses; DOSSIER is ready at once after a UI reload.
* **Built, waiting to be seen:** completed supply contracts grade idle hours fairly; plan reviews stop repeating on an unchanged conflict; a courier's answer survives one garbled reply; doctrine-cut plan steps on the officer's record; NEGOTIATE greyed when nobody can sign; a relayed radio answer names whose words it is; "Patrol here" after a gate goes to the new sector.
* **Known:** asking an officer to consult her superior again can return the earlier answer to a different question; comm END sometimes ignores a click right after a reply

### 📦 [`v3.0.7-rc.1` — Officers Who Do What They Say](https://github.com/KennyG1990/AiLive/releases/tag/v3.0.7-rc.1) *(Nov 25, 2026)*
**Seventeen builds on top of 3.0.6 RC1.** **A beta: expect bugs.**

* **New (seen in game):** officers do what they say: on Player2 and OpenRouter a separate step reads your order and the receipt checks it against what the officer said (OTHER > CONNECTION "How orders are written": AUTO / IN THE SAME REPLY); consulted officers remember their superior's answer; governors really file military requests (MILITARY > SUPPORT "Requests to your commanders"; OFF sends them to you in the governor's words); INBOX HAIL works on fleet SITREPs; withheld order steps are remembered; written operation orders show their length; lighter background load
* **Built, waiting to be seen:** hide civilian pilots from promotion lists (MILITARY > PROMOTIONS "Civilian pilots in promotion lists": SHOWN / HIDDEN); rescue after a loss call; adrift pilots never story speakers; AI agents stop re-filing old intel; supplier talks survive a long wait; OFF switches stop their scans; negotiation rounds and hull clauses; doctrine and envoy fixes; re-withdraw under fire
* **Known:** on Player2 a slow order step is skipped after 8 seconds; several items are rare events not yet seen in play

### 📦 [`v3.0.6-rc.1` — Orders You Can Send, and an Inbox That Keeps Them](https://github.com/KennyG1990/AiLive/releases/tag/v3.0.6-rc.1) *(Nov 23, 2026)*
**Thirteen builds on top of 3.0.5 RC1.** **A beta: expect bugs.**

* **New (seen in game):** send a written operation order straight to an officer from DOCTRINE > OPERATION ORDER (MILITARY > DOCTRINE "Operation order SEND": INTO THE CHAT / SENDS AT ONCE); the AiLive INBOX tab - reports sorted into NEEDS YOU / LOSSES / CONTACTS / REPORTS / RECORDS, read, delete, show on map, kept across saves (OTHER > COMMS "AiLive reports go to"); negotiation table: name your freighter after accepting terms, lists that scroll, prices with cents; consulted officers call you back with the answer; newscasts publish reliably; garbled replies never show raw code.
* **Built, waiting to be seen:** the strict hourly allowance reserves what it sends; shorter changes-only plan reviews; order priority keeps untracked orders visible.
* **Known:** an officer can say one thing while his ship does another (root fix in progress - trust the receipt line); an officer can say a consultation has not been answered yet when it has; INBOX HAIL is greyed on consolidated SITREPs.

### 📦 [`v3.0.5-rc.1` — Governors Who Know Their Limits, and Every Button Answers](https://github.com/KennyG1990/AiLive/releases/tag/v3.0.5-rc.1) *(Nov 23, 2026)*
**Ten builds on top of 3.0.4 RC1.** **A beta: expect bugs.**

* **New (seen in game):** governors say when a request is beyond them (warships go to military command; no promised cargo drones); every attempt button beside the chat box answers (GitHub #143); newscasts every half hour (SOCIAL > THE PRESS "Galaxy newscast every": 15 / 30 / 60 MIN); long-serving officers get life stories; "hold for thirty seconds" means seconds; holds are acknowledged only once the ship takes them; your own people are never offered a bribe.
* **Built, waiting to be seen:** plan reviews brief with changes only (MILITARY > ORDERS); scouts report only what their radar sees; commanders' stand-downs; lent ships returning to their fleet; the billet requirement; governors' requests kept; a failing per-layer model falls back to the default and shows as FAILING; radio promises need a sent message; formation counts in consultations; newscast loss counts; clearer SA briefings and war-supply news.
* **Known:** a governor caught promising drones loses his honest warship answer too; a direct order to a captain can read as unconfirmed in his commander's plan review. Fixes in progress.

### 📦 [`v3.0.4-rc.1` — Characters With a Life of Their Own, and Settings You Can Find](https://github.com/KennyG1990/AiLive/releases/tag/v3.0.4-rc.1) *(Nov 22, 2026)*
**Twenty builds on top of 3.0.3 RC1.** **A beta: expect bugs.**

* **New (seen in game):** characters write down their own life the first time you talk to them and answer from it (SOCIAL > CONVERSATION "Characters' life stories"); a search box and starter presets (SIMPLE / STANDARD / FULL MILITARY) in SETTINGS; the hub shows what your OpenRouter replies cost; outgunned ships pull back; an empty answer is asked again; a refused satellite order stays refused.
* **Fixed (checked by tests):** "cut short" on a good answer that came wrapped in an extra layer; officers know every charted sector; "Career requirements" OFF keeps the command limits.
* **Built, waiting to be seen:** routine order results folded into the SITREP; rescue our people (AUTOMATIC / ASK ME / OFF); SAVE KEY checks your OpenRouter key; FLEET > OPERATION; and more in the release notes.
* **Known:** long-serving officers' life stories can't be saved yet (records full; fix next); characters can still agree to things the mod can't do (fix next); "follow you" is refused honestly instead of carried out.

### 📦 [`v3.0.3-rc.1` — No More Career Grind, and Ships That Fight on Their Orders](https://github.com/KennyG1990/AiLive/releases/tag/v3.0.3-rc.1) *(Nov 19, 2026)*
**Ten builds on top of 3.0.2 RC1.** **A beta: expect bugs.**

* **New (seen in game):** switch off the career grind and keep the chain of command (MILITARY > CAREERS "Career requirements"); ships engage raiders in reach on their standing orders instead of waiting for the model (MILITARY > ORDERS "When raiders come in range"); combat reports say when the target left; allied trade pacts run from council vote to fulfilled delivery; crisis supply contracts get posted; a repeated delegation gives one conflict report instead of a flood.
* **Fixed (tests):** a station manager can no longer call a broken supply contract active.
* **Built, waiting:** withdrawal playbooks (MILITARY > ORDERS "How operations advance"), and several witnesses carried from 3.0.2.
* **Known:** officers see only the first 24 sectors you know (fix in progress); "order your ships to follow you" can move the captain instead of her wing.
* Full notes: [the release page](https://github.com/KennyG1990/AiLive/releases/tag/v3.0.3-rc.1).

### 📦 [`v3.0.2-rc.1` — Where Things Stand, and Warships for Sale](https://github.com/KennyG1990/AiLive/releases/tag/v3.0.2-rc.1) *(Nov 19, 2026)*
**Eleven builds on top of 3.0.1 RC1.** **A beta: expect bugs.**

* **New (seen in game):** people are reminded where things stand now before they answer you (SOCIAL > MEMORY "Where things stand now"); outnumbered realms can buy warships too, and a real paid sale moved a destroyer and its price between two treasuries exactly once (ECONOMIC > WARSHIP TRADE "Who may seek warships"); councils are no longer offered moves the game would refuse; council warnings list both demands together; an expired OpenRouter key gives one message instead of silent retries.
* **Fixed:** a gift's goodwill shows its fade and its lasting part (INFLUENCE > THE PEOPLE); CORPS discards saved self-recommendations; no false "link failing" warning on an empty reply; trade is never OVERDUE while its councils are OFF; a stale trade reply can no longer sign terms.
* Full notes: [the release page](https://github.com/KennyG1990/AiLive/releases/tag/v3.0.2-rc.1).

### 📦 [`v3.0.1-rc.1` — Governors You Can Appoint, and a Tested Model for Every Layer](https://github.com/KennyG1990/AiLive/releases/tag/v3.0.1-rc.1) *(Nov 19, 2026)*
Appoint a governor from the GOVERNMENT tab; tested results for every model layer except ORDERS; CORPS fixes. Full notes on the release page.

### 📦 [`v3.0.0-rc.1` — The Right Model for Each Job](https://github.com/KennyG1990/AiLive/releases/tag/v3.0.0-rc.1) *(Nov 18, 2026)*
A model per layer with tested picks. Full notes on the release page.

### 📦 [`v2.9.9-rc.1` — Pick Your Own Models](https://github.com/KennyG1990/AiLive/releases/tag/v2.9.9-rc.1) *(Nov 18, 2026)*
**Twelve builds on top of 2.9.8 RC1.** **A beta: expect bugs.**

* **New:**
  * **OpenRouter as a conversation service** (OTHER > CONNECTION): any OpenRouter model can voice the characters; the key is saved from the clipboard and kept encrypted by Windows, never in your save; the page shows what the last hour cost.
  * **Pick models in game:** REFRESH MODELS lists OpenRouter's text models by cost, reply-format fit, thinking and role-play.
  * **A model for each part of the game** (OTHER > MODELS): talk, officers, leaders, combat, command, strategy, government, economy, intelligence, careers, story and upkeep each take their own model, or the default; per-layer cost; CLEAR ALL LAYERS.
  * **How hard each layer thinks:** AUTO / LOW / MEDIUM / HIGH per layer.
  * **Reasoning models get room to think,** so a council decision is not cut off half-written.
  * **A wing ship you send alone leaves the wing** for that task; "take your wing" keeps it together.
* **Fixed:** a named attack can no longer become another ship's flight (seen in play); gate-tested: sparing a named faction in an attack, a courier keeping your later standing order, the report after a second "Do it anyway", dashes in contract talk, code examples in your message.
* **Known Issues:** an officer can still say she gave an order when none went out (the record line is right); the ORDERS layer's model is not used yet; a FREE OpenRouter model's rate limit pauses OpenRouter for every layer; a lone captain refuses "all ships, attack"; releasing a supply deal by agreement does not go through yet; invented personal details are not remembered; controller use of the hub is untested.

### 📦 [`v2.9.8-rc.1` — Orders With a Spine](https://github.com/KennyG1990/AiLive/releases/tag/v2.9.8-rc.1) *(Nov 17, 2026)*
**Twelve builds on top of 2.9.7 RC1.** **A beta: expect bugs.**

* **New:**
  * **Officers refuse a fight they cannot win, and break off when hurt:** small craft stay off station defences; "Do it anyway" or "That is an order" sends the refused order once; a badly hurt ship withdraws and asks for resupply (MILITARY > ORDERS: Withdraw when badly hurt, Keep small craft off station defences, Break off at hull, Break off at shield).
  * **You are told how to insist** when an order is refused as too risky.
  * **An attack keeps its target:** an order naming the wrong station or faction is refused before anything moves.
  * **Couriers go home** after bringing back an answer (MILITARY > ORDERS: When a courier is back).
  * **SYSTEMS HEALTH says what is probably wrong** and what to do (Player2 outage, a local server error, hotkeys that could not start).
  * **"Fly there and hold"** is one movement order that holds on arrival.
* **Fixed:**
  * Contract talk is no longer read as poaching; a commander's plan never targets his own ships; "without a signed contract" is no claim; the classic MILITARY settings list opens every row again; TRADE's HAIL greys out during a channel; a local server error is never blamed on Player2.
* **Known Issues:** a wing ship given its own patrol is pulled back by its commander after about a minute (fix agreed); after a second "Do it anyway" an officer may deny a running patrol; a lone captain refuses "all ships, attack"; releasing a supply deal by agreement does not go through yet; invented personal details are not remembered; controller use of the hub is untested.

### 📦 [`v2.9.7-rc.1` — Officers Who Are People](https://github.com/KennyG1990/AiLive/releases/tag/v2.9.7-rc.1) *(Nov 17, 2026)*
**Thirteen builds on top of 2.9.6 RC1.** **A beta: expect bugs.**

* **New:**
  * **Talk to your officers as people:** ask about their life, family or home, or invite them to dinner, and they answer as themselves; they serve your own private fleet, never a navy or an empire.
  * **Governors know their stations** from the day they are appointed and answer from today's readings, saying what each station needs (ECONOMIC > GOVERNORS: Station reports, Station watch).
  * **A lone captain really withdraws** when told to; resupply is asked for only once the withdrawal is under way.
  * **On your own server, the briefing follows your question:** the fleet's facts for a fleet question, the officer's character for a personal one, the matching entries from long lists (OTHER > CONNECTION: How much each character is told).
* **Fixed:**
  * On your own server, an order passed down the chain is carried out (a 2.9.6 known issue).
  * Secrets stay secret in long memory; what you told an officer is remembered as your claim; recall stays quiet when nothing fits.
  * No false "Not done" on a relayed hand-off; a governor's first answer comes from his readings.
* **Known Issues:** a lone captain refuses "all ships, attack" when he commands only his own ship; releasing a supply deal by agreement does not go through yet; personal details an officer invents are not remembered yet; a small model can muddle numbers; controller use of the hub is untested.

### 📦 [`v2.9.6-rc.1` — Small Models, Faithful Orders](https://github.com/KennyG1990/AiLive/releases/tag/v2.9.6-rc.1) *(Nov 17, 2026)*
**Thirteen builds on top of 2.9.5 RC1.** **A beta: expect bugs.**

* **New:**
  * **Your own model server at 8K context:** each character is told what fits in the room your server has, and every system keeps running (SETTINGS > OTHER > CONNECTION: How much each character is told).
  * **Orders on your own server are worked out first,** then carried out as worked out or refused - never just promised (How orders are written).
  * **Doctrine by branch:** command doctrine for everyone, plus the branch of what each officer's ship is doing - combat, supply, extraction, construction or reconnaissance (MILITARY > DOCTRINE).
  * **Your direct order stands** against a commander's own plan; **"your ships hold"** holds the whole wing; **wing ships answer through the chain**.
* **Fixed:**
  * **Accords now found for real** - proposal, petition, the council's sitting and the signature, with no more Accords errors in the log.
  * On your own server, an officer recites every doctrine tenet even when the briefing is cut to fit.
* **Known Issues:** on your own server an order passed down the chain ("have Keppel send the Calypso...") is refused - give it to the officer who commands the ship; a small model's speech can be stiff or embellished; controller use of the hub is untested.

### 📦 [`v2.9.5-rc.1` — Your Own Model, and Accords](https://github.com/KennyG1990/AiLive/releases/tag/v2.9.5-rc.1) *(Nov 16, 2026)*
**Nineteen builds on top of 2.9.0 RC1.** **A beta: expect bugs.**

* **New:**
  * **Run AiLive on your own model server.** SETTINGS > OTHER > CONNECTION: PLAYER2 or YOUR OWN SERVER at a typed address (llama.cpp, KoboldCpp, Ollama, LM Studio, or another PC). Qwen3.5-4B with 32K context runs beside X4 on a 12 GB card, replying in 2-8 s; weaker than Player2, so give simple orders.
  * **Small talk stays small talk on small models:** a greeting or a plain question gives no order and rolls no dice.
  * **Accords:** POWER > ACCORDS shows who could found a common-defence Accord with you and the threat you share (see Known Issues).
  * **Player2 keeps trying:** a conversation Player2's own service turns away is retried for up to 15 seconds.
  * **A gift's goodwill partly lasts;** **over-ranked officers are posted up;** **a supply talk shows the other side;** **the GOVERNMENT board lists what your stations need;** **the first-days letter stays on GETTING STARTED.**
* **Fixed:**
  * People you talk to know whose people they are and their own temperament.
  * A held promotion says who the grade's open places are owed to.
  * A supply pitch is heard as one; an unsigned supply talk keeps the manager's own words.
* **Known Issues:** an Accord proposal reaches the council but it cannot answer yet, and the debug log then repeats an Accords error - please do not propose an Accord in this build; rarer orders on a small local model (attack, mine, trade, buy) can come out as a different order; your own officers' conversations need a 32K-context server; a three-letter ship name is not recognised without its ID code; controller use of the hub is untested.

### 📦 [`v2.9.0-rc.1` — Errands and the Whole Fleet](https://github.com/KennyG1990/AiLive/releases/tag/v2.9.0-rc.1) *(Nov 14, 2026)*
**Eleven builds on top of 2.8.0 RC2.** **A beta: expect bugs.**

* **New:**
  * **Delivery errands.** A station manager asks for a set amount within a number of hours; take it by word, every sale by your ships counts, and the manager tells you how it ended. Settings under ECONOMIC > CONTRACTS.
  * **A top-up for an errand kept in full**, up to 25% on what the dock pays, paid by the manager's realm as its treasury can.
  * **Senior officers know the whole fleet.** Asked about the fleet, an officer answers for every ship that answers to them through the corps chain, not only their own wing, and names the day's losses.
* **Fixed:**
  * A supply deal is never signed for more than you offered ("2,000 in total" can no longer become 2,000 an hour).
  * An officer cannot hand down a mission naming a ship the subordinate does not command; they say so.
  * Officers commanding a ship are addressed by their real grade; receipts say "now holding position" and "now moving".
  * No other mod is listed as a dependency.
* **Known Issues:** closing a supply deal is hard in this build (a manager may repeat "I have not signed those terms"); an order for a ship several seats down the chain is relayed officer by officer; a false "Not done" line can appear beside a correct "ACCEPTED - Mission passed"; controller use of the hub is untested.

### 🧭 [`v2.8.0-rc.2` — First Days in Command](https://github.com/KennyG1990/AiLive/releases/tag/v2.8.0-rc.2) *(Nov 14, 2026)*
**Two builds on top of RC1.** Everything in RC1 still applies. **A beta: expect bugs.**

* **Fixed since RC1:**
  * A lone move order now ends: the ship is reported as having reached the sector and ORDER FLOW shows it done.
  * An order cancelled while the ship is in a highway is held until the ship leaves it, then carried out.
  * ORDER FLOW says "now moving" for a move order; the conversation rail names a filed report ("AAR filed", "SITREP filed").
* **Known Issues:** a letter that arrives while the hub is open is easy to miss (it is in Messages); an offer that names a total can be signed as an hourly contract; controller use of the hub is untested.

### 🧭 [`v2.8.0-rc.1` — First Days in Command](https://github.com/KennyG1990/AiLive/releases/tag/v2.8.0-rc.1) *(Nov 13, 2026)*
**A new commander can now find their feet.** The hub opens on nine things to try, your second-in-command writes to you as you do them, orders report how they really ended, and losses are answered for. About 90 builds since 2.7.0. **A beta: expect bugs.**

* **In this build:**
  * **🎓 Getting Started:** nine first-days tasks ticked by really doing them, letters from your second-in-command, a guide page for every part of AiLive and a plain-words glossary (`THE WORLD > GETTING STARTED`).
  * **📡 Orders that tell the truth:** a ship that arrived says so, ORDER FLOW names orders in plain words, orders reach ships down the chain, and a captain can take a matter to their superior and bring back the answer.
  * **🕯️ Losses:** survivors are a call that asks you, the memorial keeps a loss file for each ship, and officers remember where ships were lost.
  * **💰 Trade:** station managers ask you to supply real open orders and thank you on delivery; captains sell as well as buy and can read the local market; `POWER > TRADE > REQUESTS TO YOU`.
  * **🗣️ The People:** what each realm's people believe about you and how far it moves their council (`INFLUENCE > THE PEOPLE`).
  * **💬 Conversations:** the rail names what the other person knows in whole words; the expanded view keeps SEND clear of the video.
* **Built & Gate-Tested (Waiting for First Live Occurrence):** a battle of six or more sides on a news card; a manager's counter-offer; a council hearing the people's pressure again after refusing it.
* **Known Issues:** a letter that arrives while the hub is open is easy to miss (it is in Messages); an offer that names a total can be signed as an hourly contract; a lone move order shows as under way after arrival; controller use of the hub is untested.

### 🌌 [`v2.7.0-rc.1` — The Living Galaxy](https://github.com/KennyG1990/AiLive/releases/tag/v2.7.0-rc.1) *(Nov 11, 2026)*
**The galaxy now has a story you are in the middle of.** Crises between realms run as storylines with chapters, rulers proclaim their moves, a newscast reports them, and your own territory, trade and officers each get their own screens and voices. About 450 changes since 2.6.0. **A beta: expect bugs.**

* **In this build:**
  * **📜 Storylines & Proclamations:** tension, ultimatum, war and peace as chapters (INFLUENCE > STORYLINES); rulers proclaim public moves on a full card (`CTRL+SHIFT+N`); councils sit about every 8 game hours and an ultimatum runs its full deadline.
  * **📰 Galactic News:** an anchor who remembers recent headlines, a weekly summary, and reports on power crises, sector control and epidemics.
  * **🏛️ GOVERNMENT & THE COURT:** your sectors and stations and who governs them, how other realms are ruled, and who speaks for you at each court.
  * **💰 POWER & Trade:** sworn realms, loans, trade pressure, standing supply contracts agreed in conversation with station managers, and "buy nearby, then deliver" orders for captains.
  * **🎓 Fleet School Battle Exam:** officers escort a convoy against raiders on radar alone, with a briefing, questions, a plan and a turn-by-turn review.
  * **🎖️ Officers:** promotions inside the chain, Marine pilots with their own ranks, more mission kinds, and every notice written in a person's own words.
  * **🧹 The Hub:** explainer captions removed from every tab; many fixes.
* **Built & Gate-Tested (Waiting for First Live Occurrence):** an order for a ship further down the chain passed on by your admiral; a captain abroad asking you for orders when an ultimatum lands; a realm with no reserves no longer repeating reinforcement orders; one-message "buy and sell" orders.
* **Known Issues:** the chain of command is hard to learn without a military background and an officer who cannot help does not yet say who can (a fix is planned); controller use of the hub is untested; a 2.6.0 save has not been tested against this build specifically.

### 🧭 [`v2.6.0-rc.1` — The Command Hub](https://github.com/KennyG1990/AiLive/releases/tag/v2.6.0-rc.1) *(Nov 5, 2026)*
**Your whole command on one screen.** The hub (`CTRL+SHIFT+U`) gains a tab for every part of it - FLEET, CORPS, DOCTRINE, DOSSIER, INFLUENCE, INTEL, POWER, THE WORLD, SETTINGS and DEBUG - your officers call you and file routine reports in the native Logbook, and you can write your own lore and rules for how the galaxy tells its story.

* **Proven in Game:**
  * **🧭 The Command Hub:** FLEET (the operations room and the campaigns you uncovered), CORPS (chain of command, insignia, offices, honours, bonds), DOCTRINE (honours, the operation order sheet, ranks), DOSSIER (every realm you know and its representative), INFLUENCE (the councils), INTEL (what you know, what your ships saw, who wants it), POWER, SETTINGS on one page, DEBUG systems health.
  * **🌍 THE WORLD:** HOUSE RULES, PUBLIC FACTS and each people's TRADITIONS reach the characters they touch (an Argon representative quoted the commander's fact back), and never change dice, money, ships or orders.
  * **📞 Officers Call and Report:** an officer's call rings (answer with `CTRL+SHIFT+B`); routine reports go to the **Logbook** with Show on Map; reports carry the engine's own failure records.
  * **🤝 Officer Ties:** your officers know who they served with and where, from the service record ("fifty days within Squadron 1").
  * **🧭 First-Run Guide:** a short setup guide the first time you open the hub on a save.
* **Built & Gate-Tested (Waiting for First Live Occurrence):** earned contacts across a full save/load, council grievance pacing, capture memory, comrades and at-odds ties in conversation.
* **Known Issues:** selling intelligence can show a PAYMENT REQUESTED card with you paying - do not confirm it; an unreachable operation leg is re-issued every review until you stand the operation down; "your wing" can be given to the commander's own ship.

### 🎖️ [`v2.5.0-rc.1` — The Chain of Command](https://github.com/KennyG1990/AiLive/releases/tag/v2.5.0-rc.1) *(Oct 29, 2026)*
**Your officers now serve in a real chain of command.** The CORPS board shows every seat and who holds it, officers learn by doing, a commander forms a wing from the ships you name, people tell fact from rumour, and news travels at the speed of the jump gates.

* **Proven in Game:**
  * **🎖️ The CORPS Board (`AiLive hub > CORPS`):** Every seat from Ship Command to the Fleet, who holds it, acting or in his own right, and who he reports to. Open an officer's file and **HAIL** him from it; **Orders of the Day** list what waits for your decision, and **KEEP ACTING** settles an officer acting above his rank.
  * **📈 Officers Learn by Doing:** Skill rises from the real tasks an officer carries out (seen live: a finished patrol raised a captain's piloting from 0 to 1).
  * **✈️ A Wing From the Ships You Name:** *"Take Dragon Raiders CPJ-448 and RXO-385 under your command as a defence wing for the Aurora"* — the named ships are taken first and the wing holds its defence role.
  * **📰 The Newspaper (`NEWS` tab):** The galaxy's news laid out as THE PRESS.
  * **🛰️ News at the Game's Pace:** Far-off events reach people a quarter of an hour per jump gate later; those who have not heard yet do not know.
  * **💾 Journal Restore:** The backup journal restores AiLive's records end to end.
* **Built & Gate-Tested (Waiting for First Live Occurrence):**
  * **⚓ An Acting Officer Holds His Post in Full:** command, knowledge and the decision under fire follow the post; pay, honours and promotion follow his own rank. New settings: *An acting appointment carries its post's command* and *Ships a post commands* (`SETTINGS > MILITARY > PROMOTIONS`).
  * **🪪 Fleet Rank on the Comm Channel:** your captain's rank first, then his job.
  * **🛡️ Officers Under Fire:** ships defend themselves under your standing orders; a Commander or above decides how to fight or sends a situation report up the chain.
  * **🧠 People Who Think for Themselves:** fact told from rumour, belief shaped by character, bluffs rolled, memories that fade and condense.
  * **🕵️ Spies and Secrets:** named agents with character sheets, factions that decide to spy, security clearances, counter-intelligence run by a named officer.
  * **⚖️ Careers and Justice:** superiors look after careers, promotions by the regulations, and a Code of Service Discipline.
  * **🏛️ Councils and the Economy:** councils cite dated harms, war fatigue wears realms down, every credit you spend lands once in the payee's treasury, and the evening newscast keeps the war fronts its news is about.

---

### 📡 [`v2.4.0-rc.1` — Comms Are a Resource](https://github.com/KennyG1990/AiLive/releases/tag/v2.4.0-rc.1) *(Oct 26, 2026)*
**Who you can reach now depends on where you are.** Beyond your sector comm range, you dispatch physical courier ships that fly through jump gates, track down moving recipients, and return with their answer—and AI faction rulers must do the exact same thing.

* **Proven in Game:**
  * **📡 Comms Range (`SETTINGS > OTHER > Comms range`):** Choose `OFF` (talk anywhere), `ON` (current sector only), or `SATELLITE` (any sector where you own a station or satellite). Toggle anytime via `range off`, `range on`, or `range satellite`.
  * **📨 Physical Messengers (Couriers):** Order any of your pilots to carry one or more letters across the galaxy. Each recipient reads only their own letter. Letters from you carry full command authority (e.g., *"Take this message to Mumi Lu: hold the Erebus where she is"*), and couriers actively hunt moving ships up to one gate away.
  * **🕵️ Courier Interception:** Enemy agents can intercept couriers in transit and leak the dispatches they carry.
  * **⏱️ Delayed Reports Beyond Comms:** Reports from out-of-range officers are held with their ship until they return to comm coverage—or for urgent news, the officer decides whether to hold, send a courier, or fly back in person.
  * **🔍 `whereis <name>` Crew Search:** Searches every ship and station you own to report whether an officer is `AT A POST`, `OFF POST (aboard X)`, or `MISSING`.
  * **🕊️ Envoys Between Realms:** AI faction councils without direct comms must dispatch physical envoy ships across jump gates to propose peace or diplomacy.
  * **👑 The `POWER` Tab, Vassalage & Supply Contracts:**
    * Separate ledger for your holdings, standing, trade contracts, and sworn realms.
    * **Vassalage:** Tribute is paid as a capped share of a vassal's **real income** (never invented money), opening their economy to you while balancing the revolt risk of their **Three Estates (*Society, Military, Leaders*)**.
    * **Standing Supply Contracts:** Station managers sign contracts to buy your deliveries at a real hourly reliability premium tied to actual station shortages.
    * **Political Sway:** Call on sworn realms for a *Call to Arms* or *Counsel of Peace*.
* **Built & Gate-Tested (Waiting for First Live Occurrence):**
  * **🚨 Missing in Action (`ADRIFT` / `RECOVERED` / `FALLEN`):** When a ship goes down, nearby spacesuits are scanned for the commanding officer.
  * **🚧 Doctrine Geofences:** Your Fleet Doctrine can fence off hazardous sectors so officer orders stay out of them.
  * **🧾 The Money Ledger:** Records every single credit moved by AiLive alongside its exact cause.
  * **🤝 Hire in Conversation:** Recruit NPCs directly through live dialogue using X4's native hiring system.

---

### 🎖️ [`v2.3.0-rc.1` — Officers With Judgement](https://github.com/KennyG1990/AiLive/releases/tag/v2.3.0-rc.1) *(Oct 25, 2026)*
**Your officers now come to you with options, not just problems.** They name their ships, plan named operations, and their confidence rises and falls with how the war goes.

* **Proven in Game:**
  * **🧠 Courses of Action, Not Excuses:** When an order can't be fulfilled as given (e.g., ordering a satellite drop with no satellites in cargo), officers explain why in plain speech and propose a real alternative (*"Shall I fetch satellites from the shipyard first?"*).
  * **📈 Confidence & Morale Rail:** Every officer tracks dynamic Confidence (`unsure` / `steady` / `bold`) and Morale on the conversation rail, shifting with promotions, victories, and defeats.
  * **🚢 Officers Name Their Ships & Operations:** Posted or promoted officers christen factory-named hulls in their own voice, assign numbered callsigns to their wing, and register **Named Operations** (e.g., *OPERATION SILENT ORCHARD (Security)*) in the `FLEET` tab and X4's **Mission Manager**.
  * **🔭 Sector Reconnaissance & Standing Withdrawals:** Officers reconnoitre sectors and report what they saw; damaged wings execute vanilla retreats before resuming standing patrol orders.
  * **🏅 Redesigned `HONOURS AND AWARDS` & `DEBUG` Tabs:** Visual ribbon showcase explaining every decoration, plus a ground-truth `DEBUG` inspector for all AI faction fleets and admirals.
* **Built & Gate-Tested:**
  * **🎖️ 22+ New Service Honours:** Including the *Order of Merit*, *Distinguished Command Medal*, *Fleet Cross*, *Silver Nova*, *Bronze Comet*, *Star of the Void*, *Strike Cross*, *Station Command Insignia*, and *Lifeline Medal*—unlocking merit-based promotions above Captain.
  * **⚡ Bold Initiative:** High-confidence officers (75+) execute their best tactical option immediately and inform you, rather than waiting for permission.
  * **🏳️ Foreign Captain Defection & Need-to-Know Ledgers:** Turn rival captains to your banner, and keep secrets compartmentalized on per-person ledgers.

---

### ⚓ [`v2.2.0-rc.1` — The Officer Corps](https://github.com/KennyG1990/AiLive/releases/tag/v2.2.0-rc.1) *(Oct 24, 2026)*
**Your officers are people with careers.** They rise, they fall, they remember who stood beside them—and who didn't.

* **Proven in Game:**
  * **🏛️ The Officer Corps Org Chart:** Billets from **Lieutenant to Admiral**, dynamically sized to your fleet, with full dossiers (loyalty, trust, fear, resentment, engine skills, memories, mess talk, private thoughts, dated citations, and doctrine).
  * **⚔️ Acting Ranks, Succession & Appointment Reviews:** When a commander falls, the senior survivor takes command as **ACTING** immediately. Superior officers review candidates and recommend a permanent replacement—and passed-over officers remember your choice.
  * **🤥 Caught Lies, Threats & Mess Talk:** Officers track fear, resentment, and trust separately, gossip with peers in the mess, and penalize you when caught lying.
  * **📋 Real Order Queue Readbacks:** Ask any captain what their ship is doing and they read back the real X4 order queue and standing mandate.
* **Built & Gate-Tested:**
  * **🏴‍☠️ Recurring Rival Officers:** Enemy captains who clash with your fleet across two real battles become named nemeses tracked by Fleet Intelligence.
  * **⚖️ Friendly-Fire Incidents & Boards of Inquiry:** Grave losses (3+ ships) or friendly-fire incidents trigger formal inquiries before a superior officer.
  * **🎓 Mentors & Protégés:** Senior officers take promising juniors under their wing, passing down combat doctrine.
  * **📻 Unprompted Captain Call-Ins:** Captains hail you when vanilla events trigger (police inspections, contraband found, lockboxes spotted, out of ammo).

---

### 🌌 [`v2.1.0-rc.1`](https://github.com/KennyG1990/AiLive/releases/tag/v2.1.0-rc.1) & [`v2.1.0`](https://github.com/KennyG1990/AiLive/releases/tag/v2.1.0) — *The Galaxy Has Something to Say* *(Oct 23, 2026)*
* Initial public release of the **AiLive** overhaul:
  * Natural-language NPC comm-link (`Speak to AI` in person and `Comm-link (AiLive)` on the sector map).
  * Natural-language captain orders for patrol, escort, follow, movement, and resupply.
  * Three-way espionage framework (player-to-faction, faction-to-player, and faction-to-faction).
  * Galactic News & Chronicle memory driven by real capital ship kills, sector captures, and diplomatic shifts.
  * Direct **Player2** desktop HTTP integration with zero Python bridge required.

---

### ⚡ [`v2.0.2`](https://github.com/KennyG1990/AiLive/releases/tag/2.0.2) & [`v2.0.1`](https://github.com/KennyG1990/AiLive/releases/tag/2.0.1) — *Serverless Standalone Foundation* *(Jul 2026)*
* Removed external Python server dependencies in favor of a self-contained native transport architecture inside `x4_ai_influence/`.
