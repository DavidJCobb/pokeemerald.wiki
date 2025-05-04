[link-action]: #Action
[link-battle-controller]: https://github.com/pret/pokeemerald/wiki/Battle-Controllers
[link-battler]: #Battler
[link-latent]: https://github.com/pret/pokeemerald/wiki/Latent-Functions
[link-position]: #Position
[link-script]: #Battle%20script
[link-turn]: #Turn

# Glossary

## Action
A decision to be made by a [battler][link-battler], such as "use a move" or "run." [Battle controllers][link-battle-controller] submit actions (and, when necessary, the details of those actions) to the battle engine, and the battle engine then executes those actions as appropriate. Each battler can take one action per [turn][link-turn].

Some actions require parameters; for example, the action to use an item requires an item type to use. Within `HandleTurnActionSelectionState`, the function which manages the execution flow for performing actions, refers to these as "action cases:" using an item is an action, and Full Heal is an action case; using a move is an action, and using Hyper Beam is an action case.

## Attack canceller
Broadly, a group of situations that can cancel an attack, override its effect, or display supplemental messages prior to the effect of a move. Cancellers are defined and processed in `AtkCanceller_UnableToUseMove`, which is called by the `attackcanceler` [script command][link-script]. (This command is invoked at the start of basically every move script.) Each canceller is latent code and may run for an arbitrary number of frames (i.e. to display messages to the player).

| Name | Description |
| :- | :- |
| `CANCELLER_ASLEEP` | Checks if the user is asleep, and whether they should spontaneously wake up. If they should wake up, then the canceller queues a script to wake them up, and then waits to re-run; otherwise, the canceller cancels the user's action. |
| `CANCELLER_FROZEN` | Checks if the user is frozen. |
| `CANCELLER_TRUANT` | Checks if the user is blocked by Truant. |
| `CANCELLER_RECHARGE` | Checks if the user needs to recharge (`STATUS2_RECHARGE`) after using moves like Hyper Beam. |
| `CANCELLER_FLINCH` | Checks if the user is flinching (`STATUS2_FLINCHED`). |
| `CANCELLER_DISABLED` | Checks if the user's chosen move is blocked by Disable. This case would arise if the Pokemon is hit with Disable *after* it chose the disabled move. |
| `CANCELLER_TAUNTED` | Checks if the user is affected by Taunt. |
| `CANCELLER_IMPRISONED` | Checks if the user is affected by Imprison. |
| `CANCELLER_CONFUSED` | Handles confusion, either snapping the user out of confusion, or cancelling their action by having them injure themselves. |
| `CANCELLER_PARALYSED` | Checks if the user is unable to move due to paralysis. |
| `CANCELLER_IN_LOVE` | Checks if the user is immobilized by love (i.e. Attract). |
| `CANCELLER_BIDE` | If the user has used Bide and is still storing energy, then their attack is cancelled. If the user has used Bide and is now due to attack, then their chosen action is overridden with the Bide attack (or with a failure message, if they never took any damage while storing energy). |
| `CANCELLER_THAW` | Handles the user being thawed out, if they're frozen and use a move that thaws. |

## Battle message
A predefined UI string intended for use within the battle engine. These use special placeholder codes that are only meaningful within battles. Each such string has a unique ID, which can be referenced within [battle scripts][link-script] and sent to [battle controllers][link-battle-controller].

## Battle script
Scripts, which run during battle. These use a completely separate bytecode from the "event scripts" used on the overworld, and have different functionality.

Generally, the battle engine can execute one script at a time, and script execution will pause all other tasks that the battle engine might perform internally. The engine will run at most one script command per frame, though on frames in which any [battle controllers][link-battle-controller] are active or pending synchronization, no script commands will run.

### End-of-battle script
At the end of a [turn][link-turn], the battle engine will check if the battle's [outcome](#Outcome) has been set. If no outcome is set, then the engine will run `HandleEndTurn_ContinueBattle`; but if an outcome has been set, then the engine will pick one of the other functions in `sEndTurnFuncsTable`, and run one of those.

Most of these functions set `gBattlescriptCurrInstr` to a battle script, and then fall through to `HandleEndTurn_FinishBattle`, which will manually execute the current script (whatever that may be) until `gCurrentActionFuncId` is set to either `B_ACTION_TRY_FINISH` or `B_ACTION_FINISHED`. (That will happen when the script runs the `end`, `end2`, or `finishaction` commands.) Scripts executed through these means, then, are <dfn>end-of-battle scripts</dfn>.

Several battle outcomes, however, list `HandleEndTurn_FinishBattle` as their handlers: `B_OUTCOME_PLAYER_TELEPORTED`, `B_OUTCOME_CAUGHT`, `B_OUTCOME_NO_SAFARI_BALLS`, `B_OUTCOME_FORFEITED`, and `B_OUTCOME_MON_TELEPORTED`. How do these outcomes set up the script to run? Well, they *don't*. Rather, it's assumed that a battle script *will have run* at some point, and that that script will have concluded with `end`, `end2`, `finishaction`, or `finishturn`, any of which would set `gCurrentActionFuncId` to a value that will end script execution. (Indeed, these battle outcomes can only be set by a script in the first place.) Therefore, the script instruction pointer will still be at that command, and so when `HandleEndTurn_FinishBattle` goes to execute a script, that last command is what it'll execute.

### Selection script

Typically, the battle engine will ask a [battler][link-battler]'s [controller][link-battle-controller] what [action][link-action] the battler should perform. The engine will gather this information from all controllers, and then carry out these actions as part of the current [turn][link-turn]. Some action selections, however, will instead lead to the battle engine executing a script for the given battler. These special scripts are called <dfn>selection scripts</dfn>.

Selection scripts and their opcodes are executed directly by `HandleTurnActionSelectionState`, the function that coordinates gathering all controllers' action choices. These scripts are an exception to some of the usual rules for battle script execution:

* If multiple battlers are running a selection script, their scripts will run side-by-side, still one opcode per frame.
* A battler's current selection script can run opcodes even if other battlers' controllers are currently active, though still not if any controllers are pending synchronization. This means that within a selection script, any given battle script command is only safe to run if it *does not* modify `gActiveBattler` *and* if it meets any of the following criteria:
  * The command never emits messages to battle controllers.
  * The command only emits messages to `gActiveBattler` or `gBattlerAttacker`, which, during a selection script, will be the same battler.
  * The command emits messages to the controller of a battler you specify, and you only specify `BS_ATTACKER`.
  * The command waits for all controllers to become idle before it actually does anything. (Many, but not all, commands that emit messages do this.)
* The `call` script command, and any script commands that implicitly `call` scripts, is unsafe to use. The script engine maintains only one call stack, so if multiple selection scripts end up executing concurrently, any which `call` or `return` will mangle that global call stack.

### Battle script commands

Each battle script is a sequence of battle script commands, which, generally, are run one after another. Battle script commands will read arguments (if they accept any) from just ahead of the script instruction pointer, and then advance the instruction pointer when they're done.

Some battle script commands are [latent][link-latent]: they may need to run over the course of multiple frames, so they'll only advance the instruction pointer when they're done. Since latent functions have to store their state elsewhere, these script commands will generally store their state in places like `gBattleStruct` and `gBattleScripting`.

Some battle script commands send messages to a [battle controller][link-battle-controllers].

## Battle TV
Some in-game TV programs will go on the air depending on the player's actions during a match. These programs all rely on three hooks:

* `BattleTv_SetDataBasedOnString(u16 stringId)` is called whenever a battle message is displayed. It's called by the battle controllers when they respond to the `CONTROLLER_PRINTSTRING` message.
* `BattleTv_SetDataBasedOnMove(u16 move, u16 weatherFlags, struct DisableStruct*)` is called when any move animation plays. It's called by the battle controllers when they respond to the `CONTROLLER_MOVEANIMATION` message.
* `BattleTv_SetDataBasedOnAnimation(u8 animationId)` is called when any battle animation plays. It's called by the battle controllers when they respond to the `CONTROLLER_BATTLEANIMATION` message.

These hooks do not, on their own, provide all of the information that the Battle TV needs. For example, the Battle Seminar show may go on the air if the player uses a not-very-effective move; this relies on the `CONTROLLER_PRINTSTRING` hook, but has no clean way to know what move the player used. To that end, it relies on global state: `gBattleMons[gBattlerAttacker].moves[gMoveSelectionCursor[gBattlerAttacker]]`.

## Battler

A participant in the battle; a Pokemon currently on the battlefield. There are up to four battlers.

Battlers have a large amount of state, scattered across several globals. The more notable pieces of state include:

| Global | Purpose |
| :- | :- |
| `gBattleMons[n]` | The battler's stats and most of their status conditions. |
| `gStatuses3[n]` | The status-3 flags and state for this battler. Status-1 and status-2 are stored in `gBattleMons`. |
| `gBattlerPartyIndexes[n]` | Tracks the battler's index within its containing party. |
| `gBattlerPositions[n]` | Tracks the battler's [position][link-battle-position] on the battlefield. During singleplayer battles, the position will always be the same value as the battler's index number, but during multiplayer battles, the two will differ, since battlefield sides are defined relative to the local player. |
| `gDisableStructs[n]` | States per battler, scoped to the battler's presence on the field. (Its contents are similar to those of `gWishFutureKnock`, but `gWishFutureKnock` is used for state that persists even if the battler faints or switches out.) |
| `gProtectStructs[n]` | States per battler, scoped to a single [turn][link-turn]. |
| `gSpecialStatuses[n]` | States per battler, scoped to a single [action][link-action]. See [here](#scoped%20to%20a%20single%20action) for details. |

## Move effect
"Move effects" are non-damaging effects that a move can have on the user or the target, such as altering stats, inflicting a status condition, curing a status condition, stealing an item, or more. They're defined in the `MOVE_EFFECT_...` macros, and are functionally an enum with the high bits acting as flags.

The typical flow for move effects is as follows: the move's battle script sets `gBattleCommunication[MOVE_EFFECT_BYTE]` to the desired effect (using the convenience `setmoveeffect` macro). Then, the battle scripts apply the effect via the (misleadingly named) `seteffectprimary` command, which applies and resets the current move effect. Some abilities (e.g. Effect Spore) work by setting the desired effect in native code and then invoking a script that runs `seteffectsecondary`, which applies (not sets) the current effect. Both "primary" and "secondary" effects are applied via an (also misleadingly named) internal helper function named `SetMoveEffect`.

The sole difference between "primary" and "secondary" effects is that if a primary effect is blocked, a battle script is executed to display an appropriate message, whereas "secondary" effects are blocked silently.

<details>
<summary><b>Primary/secondary difference example</b></summary>

Here's part of the implementation for move effects that apply the Poison status to their target:

```c
            // The "Immunity" ability was checked just before this excerpt.
            
            if ((IS_BATTLER_OF_TYPE(gEffectBattler, TYPE_POISON) || IS_BATTLER_OF_TYPE(gEffectBattler, TYPE_STEEL))
                && (gHitMarker & HITMARKER_STATUS_ABILITY_EFFECT)
                && (primary == TRUE || certain == MOVE_EFFECT_CERTAIN))
            {
                BattleScriptPush(gBattlescriptCurrInstr + 1);
                gBattlescriptCurrInstr = BattleScript_PSNPrevention;

                gBattleCommunication[MULTISTRING_CHOOSER] = B_MSG_STATUS_HAD_NO_EFFECT;
                RESET_RETURN
            }
            if (IS_BATTLER_OF_TYPE(gEffectBattler, TYPE_POISON))
                break;
            if (IS_BATTLER_OF_TYPE(gEffectBattler, TYPE_STEEL))
                break;
            if (gBattleMons[gEffectBattler].status1)
                break;
            if (gBattleMons[gEffectBattler].ability == ABILITY_IMMUNITY)
                break;

            statusChanged = TRUE;
            break;
```

Poison- and Steel-type Pokemon can't be poisoned. If a Poison- or Steel-type Pokemon avoids being poisoned by a Pokemon's ability, and the poisoning is a primary effect, then we want to display a message. Otherwise, we just want the poisoning to be blocked silently. Abilities like Poison Point act as secondary effects, so they wouldn't show a message; but abilities like Synchronize may potentially try to poison as a primary effect, so they might show a message. We only display a message for abilities because in the vanilla game, all moves that apply poisoning as a primary effect are Poison-type, so "It doesn't affect STEELIX" would already display for that reason.

You can see that some of the checks are duplicated in the code above. We can refactor the code to avoid duplicated checks:

```c
            if ((IS_BATTLER_OF_TYPE(gEffectBattler, TYPE_POISON) || IS_BATTLER_OF_TYPE(gEffectBattler, TYPE_STEEL))
            {
                // Subject is immune to poisoning. Should we bother to show a message?
                if (primary != TRUE && certain != MOVE_EFFECT_CERTAIN)
                    break;

                // In vanilla, moves that inflict poisoning as a primary effect are Poison-type, so type effectiveness 
                // messages are sufficient; we don't need an additional message.
                if (!(gHitMarker & HITMARKER_STATUS_ABILITY_EFFECT))
                    break;
                
                BattleScriptPush(gBattlescriptCurrInstr + 1);
                gBattlescriptCurrInstr = BattleScript_PSNPrevention;
                gBattleCommunication[MULTISTRING_CHOOSER] = B_MSG_STATUS_HAD_NO_EFFECT;
                RESET_RETURN
            }

            // Do nothing if the subject already has a status condition.
            if (gBattleMons[gEffectBattler].status1)
                break;

            // Imagine we refactored "Immunity" the same way, so we don't check that down here for the "no message" 
            // case anymore.

            statusChanged = TRUE;
            break;
```

</details>

## Outcome
The result of a battle. This is stored in `gBattleOutcome`, and its value is one of the `B_OUTCOME_...` constants. The outcome can be queried by code that runs after a battle, and is also checked by the battle cleanup code. For example, the player's Pokemon can only evolve from level-ups if the outcome is `B_OUTCOME_WON`.

## Position
<a name="side"></a><as name="flank"></a>

A position on the battlefield, described as the combination of a side and a flank. This is a two-bit value, where the least-significant bit (1) is the side and the most-significant bit (2) is the flank.

* **Side:** Player/Opponent
  
  Battlefield sides are relative to the local player, so in multiplayer, players will regard the same battler as being on different sides. `B_POSITION_PLAYER_LEFT` is always the position of the local player's left-flank Pokemon, no matter what ID that battler would have.
  
  Battlefield sides can have "side statuses," tracked in `gSideStatuses`. This tracks things like Mist, Reflect, and Spikes.

* **Flank:** Left/Right
  
  Flanks are relative to each side. The local player's left-flank Pokemon is displayed on the left half of the screen. The opponent's left-flank Pokemon will be displayed on the *right* half of that player's screen, because the player is viewing them from the front; were they viewing that opponent from behind, it'd be on the left half of the screen. (This, of course, makes flanks absolute for each linked GBA: each regards the same Pokemon as being on the left flank versus the right flank.)

## Turn

The period of time in which all battlers perform their actions.


# Details

## multi-target moves
During Double Battles, some moves can hit multiple targets. For example, Surf hits the user's ally and both foes, and Growl hits both foes. How does this work?

If you pay close attention, you can see that the game seems to treat these moves as if they're being used by the battler against each individual target &mdash; as if a Zigzagoon who uses Growl is using it twice during a single turn, each use on a different target. Well, that's pretty much exactly what happens! The `moveend` script command can process one, several, or all move-end effects. The last of these is `MOVEEND_NEXT_TARGET`, which handles multi-target moves. If the current battle is a Double Battle, and the move targets both enemies, then `moveend` will clean up state for the current move (e.g. queued move effects), queue the move's battle script to run a second time, and set `HITMARKER_NO_ATTACKSTRING` so that "Zigzagoon used Growl!" doesn't display a second time.

This implementation seems hacky, and it makes some battle enhancements impossible. For example, because Growl is, in essence, being used separately on each target, it's not possible to combine the stat loss animations and messages for both targets and play them at the same time. You can't display, "Poochyena and Aron's Attack fell;" each target is handled separately, so Double Battles feel slow by the standards of modern gaming. However, running the move script twice, with different tragets, is the safest way to guarantee that multi-target moves will affect each target uniformly, while allowing variations as appropriate within the implementations for each individual battle script command. (For example, `attackanimation` counts the number of times it's run and how many targets were hit, and it only plays the move animation for the first target that the move hits. If the move hits both targets, you see one animation. If the move misses the first target and hits the second, you see the move animation after being told about the miss.) It also means that Double Battles can be bolted onto the engine, and moves can quickly be changed to single-target or multi-target, without needing to rewrite the entire move script. Theoretically, you could add Triple Battles to the engine without needing to change very many move scripts. It just works.

## scoped to a single action
Some state is only tracked for the duration of a single action.

Here's an example of how this may be useful. Some move effects, like Memento, are capable of lowering multiple stats. However, if a battle script command attempts to lower both Attack and Special Attack, there are five possible outcomes:

* Both stats are successfully lowered
* Attack is already at its lowest, so only Special Attack is lowered
* Special Attack is already at its lowest, so only Attack is lowered
* Both stats are already at their lowest, so neither is lowered
* The target is protected from stat-lowering effects by Mist or by their ability

If we look at the [battle script][link-script] for Memento, we first see this:

```asm
	setbyte sSTAT_ANIM_PLAYED, FALSE
	playstatchangeanimation BS_TARGET, BIT_ATK | BIT_SPATK, STAT_CHANGE_NEGATIVE | STAT_CHANGE_BY_TWO | STAT_CHANGE_MULTIPLE_STATS
	playstatchangeanimation BS_TARGET, BIT_ATK, STAT_CHANGE_NEGATIVE | STAT_CHANGE_BY_TWO
	setstatchanger STAT_ATK, 2, TRUE
	statbuffchange STAT_CHANGE_ALLOW_PTR, BattleScript_EffectMementoTrySpAtk
@ Greater than B_MSG_DEFENDER_STAT_FELL is checking if the stat cannot decrease
	jumpifbyte CMP_GREATER_THAN, cMULTISTRING_CHOOSER, B_MSG_DEFENDER_STAT_FELL, BattleScript_EffectMementoTrySpAtk
	printfromtable gStatDownStringIds
	waitmessage B_WAIT_TIME_LONG
BattleScript_EffectMementoTrySpAtk:
	playstatchangeanimation BS_TARGET, BIT_SPATK, STAT_CHANGE_NEGATIVE | STAT_CHANGE_BY_TWO
	setstatchanger STAT_SPATK, 2, TRUE
	statbuffchange STAT_CHANGE_ALLOW_PTR, BattleScript_EffectMementoTryFaint
@ Greater than B_MSG_DEFENDER_STAT_FELL is checking if the stat cannot decrease
	jumpifbyte CMP_GREATER_THAN, cMULTISTRING_CHOOSER, B_MSG_DEFENDER_STAT_FELL, BattleScript_EffectMementoTryFaint
	printfromtable gStatDownStringIds
	waitmessage B_WAIT_TIME_LONG
```

The `sSTAT_ANIM_PLAYED` value is a run-once flag for the `playstatchangeanimation` command. We first try playing an animation for lowering both stats; if this animation succeeds, then that run-once flag will be set, and the next `playstatchangeanimation` command won't do anything. However, if we can't play an animation for both stats, then we try playing an animation for Attack only. Next, we queue (`setstatchanger`) and apply (`statbuffchange`) a stat change for Attack only. If the change fails, we jump ahead to code that tries to lower Special Attack, whereas if it succeeds, we display a message and then fall through to the code that lowers Special Attack.

This code structure handles our first four cases: lowering both stats, lowering only one stat, or failing to lower either stat because both are at their lowest. But how do we handle the case of the target being protected from stat-lowering effects?

If we look at the source code for the `statbuffchange` command, we'll see that it relies on a helper function: `ChangeStatBuffs`. That function uses `gSpecialStatuses[gActiveBattler].statLowered` as a run-once flag, to call the appropriate battle script that displays a message saying that the target's stats are protected. The run-once flag here ensures that if this battle script runs `statbuffchange` twice (because both of the target's stats *can* be lowered), we don't display "GASTLY is protected by MIST!" twice. This flag will be cleared at the end of the current action, i.e. when Memento has fully run its course. If, hypothetically, *both* sides of the battlefield are protected by Mist, and *both* combatants use stat-lowering effects, then each will see exactly one error message. If this is a Double Battle, and all four battlers use stat-lowering effects, then each battler will see exactly one error message.