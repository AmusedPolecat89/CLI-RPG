# CLI-RPG: Shadows of Eldoria - Implementation Plan

## Executive Summary

This document outlines the complete architecture and implementation strategy for a terminal-based RPG game. The recommended technology stack is **Python 3.11+ with Textual/Rich ecosystem**, providing the best balance of development speed, cross-platform compatibility, and rich terminal UI capabilities.

---

## 1. Technology Stack

### Recommended Stack: Python 3.11+ with Textual/Rich

| Language/Framework | Pros | Cons | Verdict |
|-------------------|------|------|---------|
| **Python + Textual/Rich** | Rapid development, excellent TUI libraries, 16.7M colors, mouse support, cross-platform, large community | Slower than compiled languages | **RECOMMENDED** |
| Rust + crossterm/ratatui | High performance, memory safety, great for real-time | Steeper learning curve, slower iteration | Good alternative |
| C# .NET Console | Good performance, decent libraries | Less TUI sophistication than Python | Viable option |
| Go + termbox | Fast, simple concurrency | Fewer game-specific libraries | Less suitable |

### Core Dependencies

```toml
# Production Dependencies
textual = ">=0.47.0"          # Modern TUI framework
rich = ">=13.7.0"             # Rich text formatting and tables
pydantic = ">=2.5.0"          # Data validation and serialization
click = ">=8.1.0"             # CLI argument parsing
platformdirs = ">=4.0.0"      # Cross-platform config directories
orjson = ">=3.9.0"            # Fast JSON serialization

# Development Dependencies
pytest = ">=7.4.0"            # Testing framework
pytest-asyncio = ">=0.23.0"   # Async test support
mypy = ">=1.8.0"              # Type checking
ruff = ">=0.1.0"              # Fast linting
coverage = ">=7.4.0"          # Test coverage
```

### Platform Compatibility

- **Linux**: Full support (native terminal)
- **macOS**: Full support (Terminal.app, iTerm2)
- **Windows**: Full support via Windows Terminal (Windows 10+)
- **Legacy Windows**: Limited colors (16-color fallback)

---

## 2. Core Game Systems Design

### 2.1 Character System

```
Character
├── Identity
│   ├── name: str
│   ├── class_type: CharacterClass
│   ├── level: int
│   └── experience: int
├── Attributes
│   ├── strength: int      # Physical damage, carry capacity
│   ├── dexterity: int     # Speed, dodge, critical hit
│   ├── constitution: int  # Health, resistances
│   ├── intelligence: int  # Magic power, skill points
│   ├── wisdom: int        # Magic defense, MP regen
│   └── charisma: int      # NPC prices, persuasion
├── Derived Stats
│   ├── max_hp: int
│   ├── current_hp: int
│   ├── max_mp: int
│   ├── current_mp: int
│   ├── armor_class: int
│   └── speed: int
├── Equipment Slots
│   ├── weapon: Weapon | None
│   ├── armor: Armor | None
│   ├── helmet: Armor | None
│   ├── boots: Armor | None
│   ├── accessory_1: Accessory | None
│   └── accessory_2: Accessory | None
└── Progression
    ├── skill_points: int
    ├── learned_abilities: list[Ability]
    └── unlocked_skills: dict[str, int]
```

**Character Classes:**

| Class | Primary Stat | Role | Special Mechanic |
|-------|-------------|------|------------------|
| Warrior | Strength | Tank/Damage | Rage (builds during combat) |
| Rogue | Dexterity | Burst Damage | Stealth (surprise attacks) |
| Mage | Intelligence | Spell Damage | Mana management |
| Cleric | Wisdom | Healer/Support | Divine favor system |
| Ranger | Dex/Wis | Hybrid | Pet companion |

### 2.2 Combat System

**Turn-Based with Speed Priority Queue**

```
Combat Flow:
1. Initiative Roll (Speed + d20)
2. Priority Queue Formation
3. Turn Execution Loop:
   ├── Display battlefield status
   ├── Determine current actor
   ├── If Player:
   │   ├── Present action menu
   │   ├── Execute chosen action
   │   └── Apply effects
   └── If Enemy:
       ├── AI decision making
       └── Execute enemy action
4. Status effect processing
5. Victory/defeat check
6. Experience/loot distribution
```

**Combat Actions:**
- **Attack**: Basic weapon attack
- **Defend**: +50% armor until next turn
- **Skills**: Class-specific abilities (costs MP/resources)
- **Items**: Use consumables from inventory
- **Flee**: Dexterity check to escape

**Damage Formula:**
```python
base_damage = weapon_damage + strength_modifier
critical_check = random(1, 100) < (dexterity / 2 + weapon_crit_bonus)
if critical_check:
    base_damage *= critical_multiplier
final_damage = max(1, base_damage - target_armor)
```

### 2.3 Inventory System

```
Inventory
├── capacity: int (base 20 + strength * 2)
├── gold: int
├── items: list[InventorySlot]
│   └── InventorySlot
│       ├── item: Item
│       ├── quantity: int
│       └── equipped: bool
└── Operations
    ├── add_item(item, quantity)
    ├── remove_item(item, quantity)
    ├── equip(item)
    ├── unequip(slot)
    ├── use_consumable(item)
    └── sort(method)
```

**Item Categories:**
- **Weapons**: Swords, Axes, Staves, Bows, Daggers
- **Armor**: Heavy, Medium, Light (with slot types)
- **Consumables**: Health potions, mana potions, buffs
- **Quest Items**: Story-essential, non-droppable
- **Materials**: Crafting components
- **Miscellaneous**: Sellable treasures

### 2.4 Quest System

```
Quest
├── id: str
├── name: str
├── description: str
├── type: QuestType (main, side, daily, bounty)
├── status: QuestStatus (available, active, completed, failed)
├── objectives: list[QuestObjective]
│   └── QuestObjective
│       ├── type: ObjectiveType (kill, collect, deliver, explore, talk)
│       ├── target: str
│       ├── required_count: int
│       ├── current_count: int
│       └── is_complete: bool
├── prerequisites: list[str]  # Quest IDs
├── rewards: QuestRewards
│   ├── experience: int
│   ├── gold: int
│   ├── items: list[Item]
│   └── reputation: dict[str, int]
└── dialogue_on_complete: str
```

### 2.5 World Exploration

```
World
├── regions: list[Region]
│   └── Region
│       ├── id: str
│       ├── name: str
│       ├── description: str
│       ├── locations: list[Location]
│       └── travel_connections: dict[str, int]  # location_id: travel_time
│
└── Location
    ├── id: str
    ├── name: str
    ├── type: LocationType (town, dungeon, wilderness, special)
    ├── description: str
    ├── npcs: list[NPC]
    ├── enemies: list[EnemySpawn]
    ├── items: list[LootSpawn]
    ├── shops: list[Shop]
    ├── quests_available: list[str]
    ├── discovered: bool
    └── events: list[LocationEvent]
```

### 2.6 NPC and Dialogue System

```
NPC
├── id: str
├── name: str
├── role: NPCRole (merchant, quest_giver, trainer, innkeeper)
├── dialogue_tree: DialogueTree
├── disposition: int  # Relationship level
├── shop_inventory: list[ShopItem] | None
└── services: list[NPCService]

DialogueTree
├── nodes: dict[str, DialogueNode]
│   └── DialogueNode
│       ├── text: str
│       ├── speaker: str
│       ├── responses: list[DialogueResponse]
│       │   └── DialogueResponse
│       │       ├── text: str
│       │       ├── next_node: str
│       │       ├── conditions: list[Condition]
│       │       └── effects: list[Effect]
│       └── effects: list[Effect]
└── entry_point: str
```

### 2.7 Save/Load System

```
SaveGame
├── metadata
│   ├── version: str
│   ├── created_at: datetime
│   ├── modified_at: datetime
│   ├── play_time: timedelta
│   └── save_slot: int
├── player: CharacterState
├── inventory: InventoryState
├── quest_log: QuestLogState
├── world_state: WorldState
│   ├── discovered_locations: set[str]
│   ├── defeated_bosses: set[str]
│   └── triggered_events: set[str]
├── npc_relationships: dict[str, int]
└── game_flags: dict[str, Any]
```

**Save Location (platform-specific using `platformdirs`):**
- Linux: `~/.local/share/cli-rpg/saves/`
- macOS: `~/Library/Application Support/cli-rpg/saves/`
- Windows: `%LOCALAPPDATA%/cli-rpg/saves/`

### 2.8 Economy System

```
Economy
├── Currencies
│   ├── gold: int (primary)
│   └── special_tokens: dict[str, int] (faction currencies)
├── Shop System
│   ├── base_prices: defined in item data
│   ├── buy_multiplier: 1.0 (affected by charisma)
│   ├── sell_multiplier: 0.5 (affected by charisma)
│   └── haggle_system: skill check for better prices
└── Value Modifiers
    ├── charisma_discount: charisma * 0.02 (max 20%)
    ├── reputation_discount: faction_rep * 0.01 (max 15%)
    └── item_condition: durability_percent (if implemented)
```

---

## 3. Game Content Design

### 3.1 Story Structure

**Three-Act Narrative:**

**Act 1: The Awakening (Levels 1-10)**
- Player awakens in a small village with amnesia
- Learn basic mechanics through tutorial quests
- Discover a dark power is spreading across the land
- Defeat the first minor boss, revealing a larger threat

**Act 2: The Journey (Levels 11-25)**
- Travel across multiple regions
- Build relationships with factions
- Collect artifacts needed to confront the main threat
- Face challenging mid-game bosses

**Act 3: The Reckoning (Levels 26-40)**
- Confront the source of darkness
- Make meaningful story choices
- Multiple possible endings based on player decisions
- Final boss with multiple phases

### 3.2 Enemy Design

```
Enemy Types:
├── Common (75% spawn rate)
│   ├── Slime (very weak, tutorial enemy)
│   ├── Goblin (weak, swarm tactics)
│   ├── Wolf (moderate, pack bonuses)
│   └── Bandit (moderate, uses items)
├── Uncommon (20% spawn rate)
│   ├── Skeleton (resistant to pierce)
│   ├── Orc (high HP, heavy attacks)
│   └── Dark Mage (magic attacks)
├── Rare (5% spawn rate)
│   ├── Elemental (immunity to element)
│   ├── Vampire (life drain)
│   └── Golem (very high armor)
└── Boss (scripted encounters)
    ├── Goblin King (Act 1)
    ├── Dragon (Act 2)
    └── Dark Lord (Act 3)
```

**Enemy AI Behaviors:**
- **Aggressive**: Always attacks, prioritizes low HP targets
- **Defensive**: Uses buffs, heals allies
- **Tactical**: Targets healers first, uses crowd control
- **Cowardly**: Flees when HP is low

### 3.3 Skill Trees

Each class has 3 specialization branches:

**Warrior:**
- **Berserker**: Offense-focused, rage mechanics
- **Guardian**: Defense-focused, damage mitigation
- **Weapon Master**: Balanced, weapon-specific bonuses

**Mage:**
- **Elementalist**: Fire/Ice/Lightning spells
- **Arcane**: Raw magic damage, utility
- **Enchanter**: Buffs and crowd control

**Rogue:**
- **Assassin**: High burst damage, poison
- **Shadow**: Evasion, debuffs
- **Trickster**: Traps, utility skills

**Cleric:**
- **Holy**: Healing specialization
- **Smite**: Offensive divine magic
- **Protection**: Shields and buffs

**Ranger:**
- **Beastmaster**: Pet companion bonuses
- **Marksman**: Ranged damage
- **Survivalist**: Traps, nature magic

### 3.4 World Map Design

```
WORLD: Eldoria
│
├── Whispering Woods (Starting Region, Levels 1-5)
│   ├── Thornvale Village (starting town)
│   ├── Forest Path (travel route)
│   ├── Goblin Caves (first dungeon)
│   └── Ancient Shrine (story location)
│
├── Sunstone Plains (Levels 5-12)
│   ├── Riverside Town
│   ├── Abandoned Farm
│   ├── Bandit Fortress (dungeon)
│   └── Trade Road
│
├── Ironforge Mountains (Levels 12-20)
│   ├── Dwarven City
│   ├── Crystal Mines (dungeon)
│   └── Dragon's Peak (boss)
│
├── Shadowmere Swamp (Levels 18-28)
│   ├── Witch's Hut
│   ├── Sunken Temple (dungeon)
│   └── Ancient Ruins
│
└── Dark Citadel (Levels 28-40, Final Area)
    ├── Outer Walls
    ├── Inner Sanctum (dungeon)
    └── Throne Room (final boss)
```

---

## 4. Technical Architecture

### 4.1 Project Structure

```
cli-rpg/
├── README.md
├── PLAN.md
├── pyproject.toml
├── src/
│   └── cli_rpg/
│       ├── __init__.py
│       ├── __main__.py              # Entry point
│       ├── app.py                   # Main Textual app
│       │
│       ├── core/                    # Core game logic
│       │   ├── __init__.py
│       │   ├── game.py              # Game state manager
│       │   ├── events.py            # Event system
│       │   └── config.py            # Configuration handling
│       │
│       ├── entities/                # Game entities
│       │   ├── __init__.py
│       │   ├── character.py         # Player character
│       │   ├── enemy.py             # Enemy classes
│       │   ├── npc.py               # NPC classes
│       │   ├── item.py              # Item classes
│       │   └── abilities.py         # Skills and abilities
│       │
│       ├── systems/                 # Game systems
│       │   ├── __init__.py
│       │   ├── combat.py            # Combat engine
│       │   ├── inventory.py         # Inventory management
│       │   ├── quest.py             # Quest system
│       │   ├── dialogue.py          # Dialogue engine
│       │   ├── world.py             # World/location management
│       │   └── economy.py           # Shop and trading
│       │
│       ├── ui/                      # Textual UI components
│       │   ├── __init__.py
│       │   ├── screens/             # Full-screen views
│       │   │   ├── __init__.py
│       │   │   ├── main_menu.py
│       │   │   ├── game_screen.py
│       │   │   ├── combat_screen.py
│       │   │   ├── inventory_screen.py
│       │   │   ├── character_screen.py
│       │   │   └── dialogue_screen.py
│       │   ├── widgets/             # Reusable widgets
│       │   │   ├── __init__.py
│       │   │   ├── health_bar.py
│       │   │   ├── stat_display.py
│       │   │   ├── menu.py
│       │   │   └── ascii_art.py
│       │   └── styles/              # CSS-like styling
│       │       ├── __init__.py
│       │       ├── theme.tcss
│       │       └── colors.py
│       │
│       ├── data/                    # Data loading
│       │   ├── __init__.py
│       │   ├── loader.py            # Data file loader
│       │   └── validators.py        # Pydantic validators
│       │
│       ├── persistence/             # Save/load system
│       │   ├── __init__.py
│       │   ├── save_manager.py
│       │   └── schemas.py           # Save file schemas
│       │
│       └── utils/                   # Utilities
│           ├── __init__.py
│           ├── dice.py              # Dice rolling
│           ├── random_names.py      # Name generation
│           └── text_utils.py        # Text formatting
│
├── data/                            # Game content (JSON)
│   ├── items/
│   │   ├── weapons.json
│   │   ├── armor.json
│   │   └── consumables.json
│   ├── enemies/
│   │   ├── common.json
│   │   └── bosses.json
│   ├── quests/
│   │   ├── main_quests.json
│   │   └── side_quests.json
│   ├── locations/
│   │   └── world.json
│   ├── dialogue/
│   │   └── npcs.json
│   └── classes/
│       └── classes.json
│
├── assets/                          # ASCII art and text assets
│   ├── title.txt
│   ├── enemies/
│   └── locations/
│
└── tests/
    ├── __init__.py
    ├── conftest.py
    ├── test_combat.py
    ├── test_inventory.py
    ├── test_quests.py
    └── test_save_load.py
```

### 4.2 State Management

**Event-Driven Architecture:**

```python
class GameEvents:
    PLAYER_LEVEL_UP = "player:level_up"
    QUEST_COMPLETED = "quest:completed"
    ITEM_ACQUIRED = "item:acquired"
    COMBAT_STARTED = "combat:started"
    COMBAT_ENDED = "combat:ended"
    LOCATION_CHANGED = "location:changed"
    NPC_DIALOGUE = "npc:dialogue"
```

### 4.3 Configuration System

```python
@dataclass
class GameConfig:
    # Display settings
    use_colors: bool = True
    color_theme: str = "default"
    show_ascii_art: bool = True

    # Gameplay settings
    difficulty: str = "normal"  # easy, normal, hard
    auto_save: bool = True
    auto_save_interval: int = 300  # seconds

    # Debug
    debug_mode: bool = False
    show_damage_numbers: bool = True
```

---

## 5. User Experience Design

### 5.1 Main Screen Layout

```
┌─────────────────────────────────────────────────────────────────┐
│  CLI-RPG: Shadows of Eldoria                    [HP: ████░░ 75%]│
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ╔═══════════════════════════════════════════════════════════╗ │
│  ║                    THORNVALE VILLAGE                       ║ │
│  ║                                                            ║ │
│  ║   A peaceful village nestled at the edge of the          ║ │
│  ║   Whispering Woods. Smoke rises from chimneys and         ║ │
│  ║   villagers go about their daily routines.                ║ │
│  ║                                                            ║ │
│  ║   You see: Blacksmith, Inn, General Store, Village Elder  ║ │
│  ╚═══════════════════════════════════════════════════════════╝ │
│                                                                 │
│  ┌─ Actions ───────────────────────────────────────────────┐   │
│  │  [1] Talk to NPC    [3] Check Inventory   [5] Save Game  │   │
│  │  [2] Explore Area   [4] View Quests       [6] Travel     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  Hero (Warrior Lv.5) | Gold: 150 | Location: Thornvale Village │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 Combat Screen Layout

```
┌─────────────────────────────────────────────────────────────────┐
│  COMBAT                                              Turn: 3    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                         /\   /\                                 │
│     GOBLIN WARRIOR     (  o.o  )           HP: ██████░░ 65%     │
│                         \  w  /                                 │
│                          ║   ║                                  │
│                                                                 │
│  ─────────────────────────────────────────────────────────────  │
│                                                                 │
│     YOU (Warrior)        O                 HP: ████████░ 85%    │
│                         /|\               MP: ██████░░░ 60%     │
│                         / \                                     │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│  ┌─ Combat Log ────────────────────────────────────────────┐   │
│  │ > Goblin attacks you for 8 damage!                       │   │
│  │ > You ready your weapon...                               │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  [1] Attack   [2] Defend   [3] Skills   [4] Items   [5] Flee   │
└─────────────────────────────────────────────────────────────────┘
```

### 5.3 Color Scheme

```python
THEME = {
    # UI Elements
    "border": "#4a4a4a",
    "header": "#87ceeb",
    "text": "#ffffff",
    "text_dim": "#888888",

    # Status
    "health": "#ff6b6b",
    "mana": "#4dabf7",
    "experience": "#51cf66",
    "gold": "#ffd43b",

    # Rarity
    "common": "#ffffff",
    "uncommon": "#69db7c",
    "rare": "#339af0",
    "epic": "#9775fa",
    "legendary": "#ffa94d",

    # Combat
    "damage": "#ff6b6b",
    "heal": "#51cf66",
    "buff": "#4dabf7",
    "debuff": "#f06595",
    "critical": "#ffd43b",
}
```

### 5.4 Accessibility Considerations

- **Colorblind modes**: Alternative color schemes
- **Screen reader hints**: Meaningful text descriptions
- **Keyboard navigation**: Full game playable without mouse
- **Adjustable text speed**: For dialogue and combat logs
- **High contrast mode**: For visibility
- **No flashing content**: Avoid seizure triggers

---

## 6. Implementation Phases

### Phase 1: Foundation (Weeks 1-2)
- [ ] Project structure and build configuration
- [ ] Textual app shell with screen navigation
- [ ] Configuration system
- [ ] Data loader for JSON files
- [ ] Basic main menu screen
- [ ] Character data models (Pydantic)

**Milestone:** Application launches, shows main menu, exits cleanly

### Phase 2: Character System (Weeks 3-4)
- [ ] Character creation screen with class selection
- [ ] Attribute point allocation
- [ ] Character display screen
- [ ] Level-up system
- [ ] Experience calculation
- [ ] Basic skill/ability framework

**Milestone:** Can create character, view stats, gain XP and level up

### Phase 3: World and Navigation (Weeks 5-6)
- [ ] Location data structure and loading
- [ ] World map screen (text-based)
- [ ] Location description display
- [ ] Travel system between locations
- [ ] Location discovery mechanics
- [ ] Random encounter triggers

**Milestone:** Can travel between locations, see descriptions

### Phase 4: Combat System (Weeks 7-9)
- [ ] Enemy data models and loading
- [ ] Combat state machine
- [ ] Turn order calculation
- [ ] Basic attack actions
- [ ] Defend action
- [ ] Flee mechanic
- [ ] Combat UI screen
- [ ] Victory/defeat handling
- [ ] Experience and loot rewards

**Milestone:** Complete combat encounter from start to victory/defeat

### Phase 5: Inventory and Items (Weeks 10-11)
- [ ] Item data models (weapons, armor, consumables)
- [ ] Inventory management system
- [ ] Equipment slots and equipping
- [ ] Item usage (consumables)
- [ ] Inventory UI screen
- [ ] Item comparison display
- [ ] Drop/discard functionality

**Milestone:** Full inventory management, equipment affects stats

### Phase 6: NPCs and Dialogue (Weeks 12-13)
- [ ] NPC data models
- [ ] Dialogue tree engine
- [ ] Dialogue UI with choices
- [ ] Shop system
- [ ] Buy/sell interface
- [ ] NPC disposition system
- [ ] Quest-giving NPCs

**Milestone:** Can talk to NPCs, navigate dialogue, buy/sell items

### Phase 7: Quest System (Weeks 14-15)
- [ ] Quest data models
- [ ] Quest log screen
- [ ] Objective tracking
- [ ] Quest state persistence
- [ ] Quest rewards distribution
- [ ] Quest prerequisite checking
- [ ] Main quest content (Act 1)

**Milestone:** Can accept, track, and complete quests

### Phase 8: Save/Load System (Week 16)
- [ ] Save file schema
- [ ] Save game functionality
- [ ] Load game functionality
- [ ] Multiple save slots
- [ ] Auto-save feature
- [ ] Save file validation
- [ ] Continue from last save

**Milestone:** Can save, quit, reload, and continue playing

### Phase 9: Skills and Abilities (Weeks 17-18)
- [ ] Ability data models
- [ ] Class-specific abilities
- [ ] Skill point allocation
- [ ] Skill tree UI
- [ ] Combat skill integration
- [ ] Resource costs (mana, rage, etc.)
- [ ] Cooldown system

**Milestone:** Characters have unique abilities, can learn new skills

### Phase 10: Content and Polish (Weeks 19-22)
- [ ] Complete item database
- [ ] All enemy types
- [ ] Main quest (Acts 2-3)
- [ ] Side quests
- [ ] All locations
- [ ] ASCII art assets
- [ ] Game balance tuning
- [ ] Bug fixes

**Milestone:** Complete, playable game

### Phase 11: Testing and Release (Weeks 23-24)
- [ ] Comprehensive test coverage
- [ ] Performance optimization
- [ ] Cross-platform testing
- [ ] Documentation
- [ ] README and installation guide
- [ ] PyPI package release

**Milestone:** v1.0.0 release

---

## 7. Testing Strategy

### 7.1 Unit Testing

**Coverage Targets:**
- Core systems (combat, inventory, quests): 90%+
- Data loading: 85%+
- UI components: 70%+
- Overall: 80%+

### 7.2 Game Balance Testing

**Spreadsheet-Based Analysis:**
- Expected damage per turn by level
- Time to kill for each enemy type
- Gold income vs item costs curve
- XP required vs XP available per area

### 7.3 Playtest Protocol

**Internal Playtesting Checklist:**
- [ ] Complete game start to finish
- [ ] All quest paths tested
- [ ] All character classes viable
- [ ] No softlocks or unwinnable states
- [ ] UI is understandable without documentation
- [ ] Pacing feels appropriate

---

## 8. Critical Files for Implementation

The 5 most critical files to implement first:

1. **`src/cli_rpg/app.py`** - Main Textual application entry point
2. **`src/cli_rpg/core/game.py`** - Central game state manager
3. **`src/cli_rpg/entities/character.py`** - Player character model
4. **`src/cli_rpg/systems/combat.py`** - Combat engine
5. **`src/cli_rpg/data/loader.py`** - JSON data loader

---

## Summary

This implementation plan provides a complete roadmap for building a feature-rich CLI RPG game using Python + Textual/Rich. The phased approach ensures steady progress with working milestones, while the modular architecture allows for extensibility and future enhancements.
