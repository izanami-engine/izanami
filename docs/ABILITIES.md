# Abilities

The plugin `izanami.gameplay.abilities` gives an actor abilities with costs, cooldowns and charges, effects that last
for a while, attributes and gameplay tags. All of them are defined in data files. Lua, Blueprints and C++ grant,
activate and change them with the same functions.

## Trying it

`samples/AbilitiesDemo` is the arena of the first-person template with three abilities. Open it in the editor and press
Play, or start it directly:

```
out\release\izanami.exe --project samples\AbilitiesDemo\AbilitiesDemo.izanamiproject
```

Q throws a fireball, F runs faster for a moment and has two charges. The three cards behind the start raise the level of
the fireball, add the ability Burst (E) and shorten all cooldowns. The files are in `assets/gameplay/abilities`, the
scripts in `assets/scripts`: `player_abilities.lua` (keys and HUD), `ability_card.lua` (the cards) and
`training_dummy.lua` (damage).

## Using it

1. Open **Project Settings > Plugins**, choose **Add Plugin > Gameplay Abilities** and click **Apply**. The editor
   restarts and loads the plugin together with the one for gameplay tags.
2. Create the files with **New > Data Asset** in the Content Browser, for example in `assets/gameplay/abilities`. Their
   folder does not matter: every world loads all ability files of the project. A double-click opens a file in the Data
   Asset Editor, where fields that are not set show their default. A changed file is loaded again with the next Play.
3. Add an `AbilitiesComponent` to the actor and choose a grant set as its **Ability Set**. For a Blueprint class, use
   **Add Component...** in the right column of the Blueprint Editor and choose the set under **Class Defaults**. The set
   contains the abilities, attribute values, effects and tags that the actor starts with. An actor that only receives
   effects, for example an enemy, needs the component without a set.

**Capacity** limits how many abilities are active at the same time: the sum of their `capacity-cost`.

## Files

| File | Schema | Content |
|---|---|---|
| `*.gameplay-tags.json` | `izanami.gameplay.tags.dictionary` | The tags of the project |
| `*.attribute-schema.json` | `izanami.gameplay.abilities.attribute-schema` | Attributes with their range |
| `*.gameplay-effect.json` | `izanami.gameplay.abilities.effect` | An effect |
| `*.gameplay-ability.json` | `izanami.gameplay.abilities.definition` | An ability |
| `*.ability-grant-set.json` | `izanami.gameplay.abilities.grant-set` | What an actor starts with |

Every file has the same frame. The version is 2, for the tags 1:

```json
{
  "schema": "izanami.gameplay.abilities.definition",
  "version": 2,
  "values": {
    "cooldown-seconds": 2,
    "maximum-charges": 2,
    "costs": [{"attribute": "energy", "amount": 20}],
    "target-policy": "optional",
    "target-effects": ["burning"]
  }
}
```

The `id` of a definition is optional and defaults to the file name in lower case, with `-` for spaces: this one in
`Fireball.gameplay-ability.json` is `fireball`. The log names the file and the reason when a definition is invalid. It is
left out, the others still work.

**Levels.** Abilities are granted with a level. A field `…-by-level` is a list with one value per level, starting with
level 1. Higher levels use its last value. An effect gets the level of the ability that applies it.

### Attributes

Every actor with the component has all attributes of all schemas. An entry of `attributes` has an `id`, a `minimum` (0),
a `maximum` (100) and an `initial` value (0). An attribute has a base value, and a value that contains the active
effects: (base + every `add`) × every `multiply`, limited to the range. The last `override` replaces it.

### Effects

| Field | Meaning |
|---|---|
| `duration` | `instant` changes the base values once. `duration` is active for `duration-seconds`. `infinite` is active until it is removed or the ability that applied it ends. |
| `duration-seconds`, `duration-seconds-by-level` | The length with the duration `duration`. |
| `modifiers` | A list of `attribute`, `operation` (`add`, `multiply`, `override`) and `magnitude` or `magnitude-by-level`. |
| `period-seconds` | A modifier with `"periodic": true` changes the base value at the end of every period, for example damage over time: 3 seconds with a period of 0.5 apply it 6 times. The others modify the value while the effect is active. |
| `stacking` | What a second application does while the effect is active: `independent`, `refresh-duration`, `stack-by-source`, `stack-by-target` or `replace`. Refreshing and stacking restart the duration, not the period. |
| `maximum-stacks` | The limit for the two stacking modes. Every stack applies the modifiers again. |
| `granted-tags` | The actor has these tags while the effect is active. |
| `target-tags` | The tags an actor needs for this effect, see [Tags](#tags). |
| `effect-tags`, `immunity-queries` | While an effect with `immunity-queries` is active, effects whose `effect-tags` match one of its queries are rejected. |

### Abilities

| Field | Meaning |
|---|---|
| `activation-policy` | `manual` and `on-input` are started by the game. `while-input-active` stays active until it is released. `passive` is active while it is granted. |
| `target-policy` | Whether an activation names another actor: `none`, `optional` or `required`. |
| `maximum-level` | The highest level, 0 for no limit. |
| `cooldown-seconds`, `-by-level` | The time to restore one charge. |
| `maximum-charges`, `-by-level` | The activations that can be stored. Charges are restored one after the other. |
| `cooldown-scale-attribute` | An attribute that scales a cooldown when it starts: 0.7 makes it 30 % shorter. |
| `duration-seconds`, `-by-level` | How long the ability stays active, 0 to end at once. |
| `costs` | A list of `attribute` and `amount` or `amount-by-level`. |
| `self-effects`, `target-effects` | The effects applied to the actor and to the target. |
| `owned-tags` | The actor has these tags while the ability is active. |
| `owner-tags`, `target-tags` | The tags the actor and the target need, see [Tags](#tags). |
| `tasks` | Named phases of an active ability with an `id` and `duration-seconds`. The ability ends after its last task. With `"blocks-ability-end": false` a task does not extend it. |
| `capacity-cost` | The share of the component's capacity while the ability is active. |
| `feedback-asset` | A feedback cue (sound, effect, camera shake) that is played on activation. |

An ability can be active more than once. To prevent that, let it exclude itself:

```json
"owned-tags": ["state.dashing"],
"owner-tags": {"none": ["state.dashing"]}
```

### Grant sets

`grants` is a list of `ability` and `level`, `attributes` a list of `attribute` and `value` for base values that differ
from the schema. `effects` and `tags` are lists of ids. A script can grant further sets. A set is not granted at all when
the actor already has one of its abilities.

### Tags

Tags are declared in a `.gameplay-tags.json`: `"values": {"tags": ["state.burning"], "redirects": {}}`. They are
hierarchical: `state` matches `state.burning`. The tag conditions of effects and abilities have the fields `all`, `any`
and `none`, each with a list of tags.

## From Lua

The functions are methods of the actor. A method that changes something returns `true`, or `false` and the reason.

```lua
function Tick(self, dt)
    if Input.action_pressed("Fireball") then
        local activated, result = self:activate_ability("fireball", self.target)
        if result == "cooling-down" then
            local remaining, length = self:ability_cooldown("fireball")
        end
    end
end
```

| Method | |
|---|---|
| `grant_ability(ability, level?)`, `revoke_ability(ability)` | |
| `grant_ability_set(set)` | The id or the file of a grant set. |
| `has_ability(ability)` | |
| `activate_ability(ability, target?)` | `false`, the result and a message if it was not activated. |
| `release_ability(ability)` | Ends an ability with the policy `while-input-active`. |
| `cancel_ability(ability)`, `ability_active(ability)` | |
| `ability_level(ability)`, `set_ability_level(ability, level)` | The level is 0 without the ability. |
| `ability_cooldown(ability)` | The seconds until the next charge and the length of this cooldown. |
| `ability_charges(ability)` | The charges that are ready and the highest number. |
| `reduce_cooldown(seconds, ability?)`, `reset_cooldown(ability?)` | One ability, or all without its name. |
| `apply_effect(effect, level?, source?)`, `remove_effect(effect)` | |
| `effect_stacks(effect)`, `effect_remaining(effect)` | |
| `attribute(attribute)` | The value and the base value. |
| `attribute_range(attribute)` | The minimum and the maximum. |
| `set_attribute(attribute, value)`, `add_attribute(attribute, amount)` | Change the base value. |
| `has_gameplay_tag(tag)`, `add_gameplay_tag(tag)`, `remove_gameplay_tag(tag)` | |

The results of an activation are `activated`, `not-granted`, `cooling-down`, `insufficient-cost`, `owner-tags-rejected`,
`target-rejected`, `immune`, `capacity-exceeded`, `policy-rejected`, `unknown-ability`, `invalid-request`,
`no-authority`, `dependency-unprepared`, `commit-failed` and `cancelled`.

A card of a roguelike is one of these calls: `set_ability_level` for a higher level, `grant_ability` for a new ability,
`apply_effect` with an infinite effect for everything that changes an attribute.

## From Blueprints

The nodes are in the category Abilities. Nodes with an execution pin return `success` and `reason`.

- `AbilitySystem.GrantAbility`, `RevokeAbility`, `GrantAbilitySet`, `SetAbilityLevel`
- `AbilitySystem.ActivateAbility` (its `reason` is the result), `ReleaseAbility`, `CancelAbility`
- `AbilitySystem.ReduceCooldown`, `ResetCooldown`: an empty `ability` means all of them
- `AbilitySystem.ApplyEffect`, `RemoveEffect`, `SetAttribute`, `AddAttribute`, `AddTag`, `RemoveTag`
- `AbilitySystem.GetAbility`: `granted`, `active`, `level`, `charges`, `maximumCharges`, `cooldown`, `cooldownLength`
- `AbilitySystem.GetAttribute`: `value`, `base`, `minimum`, `maximum`
- `AbilitySystem.GetEffect`: `active`, `stacks`, `remaining` (-1 without an end)
- `AbilitySystem.HasTag`: `result`

## Events

The actor receives these AI events with the id of the ability or effect as payload: `OnAIEvent` in Lua and C++,
`Event.AIEvent` in Blueprints.

| Event | |
|---|---|
| `Ability.Activated`, `Ability.Ended` | |
| `Ability.Ready` | A charge is restored. |
| `Effect.Applied`, `Effect.Removed` | Effects with the duration `instant` only send the first. |

## Damage

Weapons and hazards deal damage with `World::ApplyDamage`, which a `HealthComponent` receives. For abilities to do the
same, let their effects add to an attribute such as `damage-taken`, and pass it on in a script of the target:

```lua
function FixedTick(self, dt)
    local damage = self:attribute("damage-taken")
    if damage > 0 then
        self:set_attribute("damage-taken", 0)
        self:damage(damage)
    end
end
```

The health then has one owner, and hits, kills and armor work for abilities as for shots. An ability with an area or a
projectile has no target when it is activated: activate it without one and call `apply_effect` on every actor it hits.

## From C++

`AbilitiesComponent` has `Activate`, `GrantAbilitySet`, `ApplyEffect` and `SetAttribute`. `System()` returns the
`AbilitySystemComponent` with all functions. It is null on a network client and in a level that is open for editing.
`BeginPlay` of a C++ class also runs in these two cases. Play in the editor does not run it again for placed actors, so
grant their abilities in `SetSystemSetup` or through the ability set.

A magnitude that depends on more than the level is computed in C++. Register the function in `SetSystemSetup`, and name
it in the field `calculation` of a modifier or `executions` of an effect:

```cpp
abilities->SetSystemSetup([](gameplay::AbilitySystemComponent& system) {
    system.RegisterCalculation("missing-health",
        [](const gameplay::GameplayCalculationContext& context, double& magnitude, std::string*) {
            magnitude = 100.0 - context.target->AttributeValue("health");
            return true;
        });
});
```

## Saved games

A saved world contains the granted abilities with their levels, running cooldowns, active effects and attributes. A file
that has changed since then is applied to the loaded state. A passive ability with other `self-effects` starts again.
Definitions that no longer exist are dropped.

## Limits

- Not replicated. In a multiplayer game the abilities exist on the server; clients need their own messages for the HUD.
- `minimum` and `maximum` of an attribute are constant. They cannot depend on another attribute.
- The feedback cue plays on the machine that runs the ability.
