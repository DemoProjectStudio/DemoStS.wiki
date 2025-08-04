# Lang

```
Do not edit anything that contains a marker such as %s, %d, %s
```
```
/config/DemoStS/Lang/language.yml
```
```1.16.5```

```yaml
menu-title: DEMO-STS
menumain: DEMO-STS
sell-pokemon-button: Sell Pokémon
buy-pokemon-button: Buy Pokémon
purchase-menu-title: Buy Pokémon - Page %d/%d
purchase-lore-value: '§7Value: §e$'
purchase-lore-click-to-buy: §7Click to buy this Pokémon
nav-previous-page: §aPrevious Page
nav-next-page: §aNext Page
nav-no-previous-page: §cNo Previous Page
nav-no-next-page: §cNo Next Page
confirm-title: §6Confirm Purchase
confirm-button-title: §aConfirm Purchase
confirm-button-lore: '§7Price: §e$%s'
cancel-button-title: §cCancel
cancel-button-lore: §7Go back to the previous menu
purchase-success-message: §aYou bought a %s!
insufficient-funds-message: §cYou dont have enough money!
value-sign-title: 'Value: --'
sell-button-title: §aSell Pokémon
sell-button-lore-line1: §7Click to sell the selected
sell-button-lore-line2: §7pokemon and receive its value.
no-pokemon-selected-message: §cNo Pokémon selected!
invalid-pokemon-data-message: §cInvalid Pokémon data.
not-valid-pokemon-message: §cThis is not a valid Pokémon.
transaction-canceled-message: §cTransaction was canceled.
sell-success-message: §eYou received §6$%s §efor selling your Pokémon!
type: '§fType: §7'
lore-form: '§fForm: §7%s'
unknown-form: §cUnknown form
-happiness: '§fFriendship: §7'
ability: '§fAbility: §7'
level: '§fLevel: §7'
growth: '§fGrowth: §7'
pokeball: '§fPokeball: §7'
hidden-power: '§fHiddenpower: §7'
nature: §fNature §7
evs: '§3EVs: §7'
ivs: '§3IVs: §7'
base-stats: '§3Basestats: §a'
-moves: '§fMoves: §7'
no-moves: §cNo moves
empty-slot: §cEmpty Slot
unknown: §cUnknown
lore-original-trainer: '§fO. Trainer: §7%s'
lore-unknown-trainer: §cUnknown

```
```1.21.1```

```yaml
menu-title: DEMO-STS
menumain: DEMO-STS
sell-pokemon-button: Sell Pokémon
buy-pokemon-button: Buy Pokémon
purchase-menu-title: Buy Pokémon - Page
purchase-lore-value: '§7Value: §e$'
purchase-lore-click-to-buy: §7Click to buy this Pokémon
pokemon-give-error: '§cError giving Pokémon: %s'
pokemon-give-success: §aYou received a %s!
party-load-error: §cParty could not be loaded.
bank-not-found: §cBank account not found.
nav-previous-page: §aPrevious Page
nav-next-page: §aNext Page
nav-no-previous-page: §cNo Previous Page
nav-no-next-page: §cNo Next Page
confirm-title: §6Confirm Purchase
confirm-button-title: §aConfirm Purchase
confirm-button-lore: '§7Price: §e$%s'
cancel-button-title: §cCancel
cancel-button-lore: §7Go back to the previous menu
purchase-success-message: §aYou bought a %s!
insufficient-funds-message: §cYou dont have enough money!
value-sign-title: 'Value: --'
sell-button-title: §aSell Pokémon
sell-button-lore-line1: §7Click to sell the selected
sell-button-lore-line2: §7pokemon and receive its value.
no-pokemon-selected-message: §cNo Pokémon selected!
invalid-pokemon-data-message: §cInvalid Pokémon data.
not-valid-pokemon-message: §cThis is not a valid Pokémon.
transaction-canceled-message: §cTransaction was canceled.
sell-success-message: §eYou received §6$%s §efor selling your Pokémon!
type: '§fType: §7'
lore-form: '§fForm: §7%s'
-clones: '§cClones: §e'
-r-clones: '§cRemaining clones: §e'
-happiness: '§fFriendship: §7'
ability: '§fAbility: §7'
level: '§fLevel: §7'
growth: '§fGrowth: §7'
pokeball: '§fPokeball: §7'
hidden-power: '§fHiddenpower: §7'
nature: §fNature §7
evs: '§3EVs: §7'
ivs: '§3IVs: §7'
base-stats: '§3Basestats: §a'
-moves: '§fMoves: §7'
no-moves: §cNo moves
empty-slot: §cEmpty Slot
unknown: §cUnknown
lore-original-trainer: '§fO. Trainer: §7%s'
lore-unknown-trainer: §cUnknown

```

```
If the community wants to help translate into different languages ​​
I would appreciate it.
```

# Config

Config are automatically generated in /config/DemoStS/config.json

Adjust the price of Pokémon based on their rarity and any additional value.

```1.16.5```

```yaml
base-values:
    -normal: 1
    -ultra: 2
    -mythical: 3
    -legendary: 4
additional-values:
    -shiny: 1
    -i-vs: 1
    -hidden-ability: 2
    -special-form: 2
    -level-multiplier: 1
    -e-v-multiplier: 1

```

```1.21.1```

```yaml
base-values:
    -normal: 1
    -ultra: 2
    -mythical: 3
    -legendary: 4
additional-values:
    -shiny: 1
    -i-vs: 1
    -hidden-ability: 2
    -special-form: 2
    -level-multiplier: 1
    -e-v-multiplier: 1
```

# Purchase

Config are automatically generated in /config/DemoStS/Purchase/Purchase.json

Here we can add the pokemons that we want to sell

```1.16.5```

```yaml
pokemon-list:
    Pikachu: 500
    Pikachu{form:Belle}: 700
    Pichu: 300
```

```1.21.1```

```yaml
pokemon-list:
    Pikachu: 500
    Pikachu{form:Belle}: 700
    Pichu: 300
```