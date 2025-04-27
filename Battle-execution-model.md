[link-action]: ./Battle%20concepts.md#Action
[link-battle-controller]: https://github.com/pret/pokeemerald/wiki/Battle-Controllers
[link-end-of-battle-scripts]: ./Battle%20concepts.md#End-of-battle%20script
[link-selection-scripts]: ./Battle%20concepts.md#Selection%20script

One way to think of battles is as a series of communications between the core battle engine, and the battle controllers that direct each battler, with "commands" exchanged between them. (These are more properly understood as "messages," since they're sent in both directions but the engine is always in charge, but PRET already uses "battle messages" to refer to predefined UI strings.) Controllers become active whenever a command has been sent to them; controllers may optionally reply with at most one command; and controllers will deactivate themselves when they're finished dealing with the command they've received, at which point their response (if they sent one) will be read by the engine.

`BattleMainCB1` is responsible for coordinating these processes. Every frame, it runs a latent process within the core engine (that being whatever function was written to `gBattleMainFunc`), and then runs the latent processes for any controllers that are currently active.

Battle scripts execute on behalf of the battle engine, suspending whatever latent process invoked them. That is: invoking a battle script *typically* involves calling some function which, under the hood, sets the script instruction pointer (`gBattlescriptCurrInstr`) to the address of the script, and then sets `gBattleMainFunc` to one of the internal functions that actually handles executing the script. This means that script execution will begin on the next frame, and the battle engine won't be doing anything else until the script finishes. The exception to this is "selection scripts," covered in more detail below.

We can think of the battle engine and the battle controllers, then, as side-by-side processes. The former is responsible for activation of the latter, and will occasionally wait until the latter becomes idle before proceeding.

## Communication over a multiplayer link

The following data is synchronized over a multiplayer link:

* Engine-to-controller messages
* Controller-to-engine messages
* `gActiveBattler`
* `gBattlerAttacker`
* `gBattlerTarget`
* `gAbsentBattlerFlags`
* `gEffectBattler`

Data is sent when...

* A message is dispatched between the engine and a battle controller
* A battle controller becomes idle (i.e. it finishes handling a message)

...And that's it. The vast majority of data sync is done via battle controllers; for example, `BattleIntroGetMonsData` fetches Pokemon data by just dispatching to the battle controllers and asking them to send the Pokemon data back.

## Communication between the engine and the controllers

As mentioned, battles are generally a series of communications between the core battle engine and the battle controller. The general procedure is that the battle engine sends a message to a controller and then sets flags to mark the controller as "active;" the controller then receives these messages, reacts to them (potentially including sending a message back to the engine), and then clears its flag to signal when it's done reacting. In general, only one message can be passed at a time (i.e. the engine waits for the controller to become idle, and then checks for a reply if one would be relevant).

During offline play, controller exec flags are modified directly to activate or idle a controller, and messages are written directly into `gBattleBufferA[battlerId]` (engine-to-controller) or `gBattleBufferB[battlerId]` (controller-to-engine). During multiplayer links, an additional layer of indirection is added to some of these steps: controllers are never activated directly, but rather, the engine sets a flag indicating that the controller is pending synchronization and activation amongst all players; and battle communications are written into intermediary buffers, to be sent and received over the link. Once the engine-to-controller message is synchronized amongst all players, the "pending synchronization" exec flag is cleared and the "active" exec flag is set. The procedure for a controller becoming idle is similar, except that the "pending synchronization" flags are not involved; the appropriate exec flag is cleared, but this is done via link communications rather than being done directly.

If Pokemon worked like some other games with networked play, then the "link master" might run battle controllers locally at the same time that it sends the controller messages over the wire... but that's not how it's done. [The way GBA link communications work](https://problemkaputt.de/gbatek.htm#siomultiplayermode) makes it so that it's "natural" to treat the sender and the recipients uniformly -- to handle the sender as one of four recipients of its own outbound data. Pokemon does that: the sender sets the "pending synchronization" flag, and then waits to receive data from itself; on both the sender and the recipients, the battle controller activates upon receipt of the data and reacts to that received data. Ditto for clearing the controller's exec flag when it finishes executing: it's done when the sender receives the "controller becoming idle" notification from itself.

## Script execution

As mentioned, battle scripts execute on behalf of the battle engine, suspending whatever latent process invoked them; execution of a script is a potential `gBattleMainFunc`, and so if the battle engine is executing a script on a given frame, it's generally not going to do anything else on that frame. Queueing script execution is almost always done by calling helper functions like `BattleScriptExecute`, such that script execution will begin on the next frame.

The sole exception I'm aware of offhand is "selection scripts." The `HandleTurnActionSelectionState` function is responsible for prompting battle controllers to select an action for the current turn, and handling their selection. Some actions may directly trigger a script to run (e.g. trying to run from a trainer battle will trigger a script for the "There's no running from a trainer battle!" message). These "selection scripts" are executed by `HandleTurnActionSelectionState` directly, i.e. `HandleTurnActionSelectionState` marks a given script as the "selection script" and afterward, it manages the script instruction pointer and actually executes the current script opcode, until such time as the script completes.

### Managing script execution

The battle script engine uses two stacks: one for script instruction pointers, and one for `gBattleMainFunc` pointers. These are managed using the following functions:

| Start execution | Exit script command | Suspends engine | Suspends script | Description |
| :- | :- | :-: | :-: | :- |
| `BattleScriptExecute(pScript)` | `end`/`end2`/`finishaction`/`finishturn` | Yes | No | Suspend the current latent process, and go to a top-level script. Unsuitable for use by any code that might run on behalf of an already-running script. |
| `BattleScriptPushCursorAndCallback(pScript)` | `end3` | Yes | Yes | Suspend the current latent process and script, and call a nested script. Use to call scripts from within a native-code latent process that may be running on behalf of a script. For example, `AbilityBattleEffects` can be called by the battle engine or by battle script commands, so it uses this method to invoke scripts. |
| `BattleScriptPushCursor(); gBattlescriptCurrInstr = pScript;` | `return` | No | Yes | Suspend the current script, and call a nested script. Use to call scripts from within a script command. |
| script: `call pScript` | `return` | No | Yes | Suspend the current script, and call a nested script. Use to call scripts from within a script. |
| [Selection scripts][link-selection-scripts] | `endselectionscript` | Sorta | No | `HandleTurnActionSelectionState` may react to a [battle controller][link-battle-controller]'s [action][link-action] choice by forcing the controller to run a script. In these scenarios, `HandleTurnActionSelectionState` executes the script opcodes directly. Notably, it allows script opcodes to execute when battle controllers other than the target are active. |
| [End-of-battle scripts][link-end-of-battle-scripts] | `end`/`end2`/`finishaction`/`finishturn` | Sorta | No | If `gBattleOutcome` is non-zero at the end of a turn, then an end-turn handler other than `HandleEndTurn_Continue` will run. All of these handlers set `gBattlescriptCurrInstr` and then fall into `HandleEndTurn_FinishBattle`, which executes the script until `gCurrentActionFuncId` becomes either `B_ACTION_TRY_FINISH` or `B_ACTION_FINISHED`. |

Those functions, in specific, are:

| Function | Description |
| :- | :- |
| `BattleScriptExecute` | <p>**Suspend the current latent process, and go to a top-level script.** Suitable for use by the battle engine during a turn action. Not suitable for use by anything that may be run from within a script, as this clobbers `gBattlescriptCurrInstr` rather than pushing the prior value onto the script stack.</p><p>Pushes the current latent process (`gBattleMainFunc`) onto the script stack, sets `gCurrentActionFuncId` to 0, sets `gBattlescriptCurrInstr` to the to-be-invoked script, and sets `gBattleMainFunc` to a function dedicated to script execution. Script execution will thus begin on the next frame, and once the invoked script exits, we'll return to the previous latent process.</p><p>If `gCurrentActionFuncId` is set to `B_ACTION_TRY_FINISH` or `B_ACTION_FINISHED` while executing the top-level script (i.e. while not executing a nested script call), then script execution will halt immediately, and we'll pop the callback stack to return to the latent process we interrupted. Otherwise, we will execute one battle script command per frame, but only on frames where [battle controllers][link-battle-controller] are neither executing nor pending synchronization.</p> |
| `BattleScriptPushCursorAndCallback` | <p>**Call a script from a latent engine process.** Suitable for use by the battle engine during code that may be called by an already-running script.</p><p>Pushes the current script instruction pointer, and the current latent process (`gBattleMainFunc`), onto the script stack; sets `gCurrentActionFuncId` to 0; sets `gBattlescriptCurrInstr` to the to-be-invoked script; and sets `gBattleMainFunc` to a function dedicated to script execution. Script execution will thus begin on the next frame, and once the invoked script exits, we'll return to the previous script (if there was one) and latent process.</p><p>We will execute one battle script command per frame, but only on frames where [battle controllers][link-battle-controller] are neither executing nor pending synchronization.</p> |
| `BattleScriptPushCursor` | **Call a script by hand. (You need to update the instruction pointer yourself.)** Typically used within battle script commands, to call a script. They'll call this function and then overwrite `gBattlescriptCurrInstr` with the to-be-invoked script. This usage has essentially the same behavior as `BattleScriptPushCursorAndCallback`, except that we don't push or pop `gBattleMainFunc`, since there's no need to do so. |
| `BattleScriptPop` | **Return from a called script.** Pops `gBattlescriptCurrInstr` from the script instruction pointer stack. |

The script commands are:

| Command | Semantics |Description |
| :- | :-: | :- |
| `return` | | Calls `BattleScriptPop()`. |
| `call <pointer>` | | Calls `BattleScriptPushCursor()`, and then sets `gBattlescriptCurrInstr` to the pointer operand. |
| `end` | a move has been used | Updates Battle Arena skill points for the active battler. Clears move results, and sets `gCurrentActionFuncId` to `B_ACTION_TRY_FINISH`. |
| `end2` | | Sets `gCurrentActionFuncId` to `B_ACTION_TRY_FINISH`. |
| `end3` | | Calls `BattleScriptPop()`, and then manually executes the code that `BattleScriptExecute` would execute were `gCurrentActionFuncId` set to the "try finish" or "finished" values. Functionally, then, this is a "return and exit" command. |
| `finishaction` | | Sets `gCurrentActionFuncId` to `B_ACTION_FINISHED`. Used by `BattleScript_ShakeBallThrow` and `BattleScript_SuccessForceOut`, each being queued to execute by different script commands. |
| `finishturn` | | Sets `gCurrentActionFuncId` to `B_ACTION_FINISHED`, and then forcibly ends the current turn, skipping any remaining actions. Used by `BattleScript_SuccessBallThrow`, `BattleScript_WallyBallThrow`, and `BattleScript_RunByUsingItem`. |
| `endselectionscript` | selection scripts only | Sets `gBattleStruct->selectionScriptFinished[gBattlerAttacker]` to `TRUE`. |
