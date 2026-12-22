# Mission Creator admin guide

**FreeStateRP · Qbox · sin-missioncreator v0.2.0-beta**

Use `/heistcreator` to build a heist with objectives and a shared crew payout. Use `/missioncreator` for vehicle recovery. Selecting **New heist** opens the objective editor. Giving a recovery job the *Heist* category still leaves it as a vehicle recovery mission.

## Build your first heist

1. Open `/heistcreator` and select **New heist**. Give it a name players will recognize, such as **Dockside Collection**.
2. Enter the **total crew payout**. A $4,000 reward split between two eligible players pays $2,000 each. Set the minimum and maximum crew. Leave **Eligible gang** blank for an open contract, or enter the internal Qbox gang name.
3. Under **Meet dispatcher**, click **Place**. Stand where the contact should appear, face the intended direction, and press **E**. **Backspace** cancels placement. Players will visit this contact to accept the published job.
4. Edit the objective cards. Give each a player-facing instruction, set an interaction time of 1–120 seconds, then click **Place point** and press **E** at the location. **Move point** lets you reposition it. Choose **Marker only** or a cosmetic world prop.
5. Set the **Unlock after** checkboxes using the example below. Click **Save draft** before closing the editor or switching contracts. You can save a heist draft while you still have points to place.

| Objective | Example instruction | Unlock after |
| --- | --- | --- |
| Preparation | Collect the crew kit | Leave unchecked |
| Preparation | Pick up the manifest | Leave unchecked |
| Access challenge | Activate the terminal | Check both preparations |
| Collect loot | Collect the marked case | Check the access challenge |
| Escape | Regroup at the exit | Automatically requires every preceding objective |

Click **+ Preparation** to add the second preparation in this example. The crew can split up for the two pickups. The access challenge adds an ox_lib skill check that players can retry. Preparation and loot count as shared progress. The access challenge unlocks the next objective in the plan. Map doors, physical inventory rewards and police dispatch require separate integration.

A heist accepts 2–24 objectives. Include at least one loot objective and finish with one escape. Each prerequisite must refer to an earlier objective.

## Test, publish and take offline

1. Click **Test draft** after placing the dispatcher and every objective. This starts a private solo run from your current position. Tests bypass the crew minimum, pay nothing and leave the public cooldown untouched.
2. Follow the markers and press **E** at each point. In the example, open `/heistplan` after the first pickup. The terminal should still be locked. Finish the second pickup and verify the terminal becomes ready. Complete the access challenge, loot the case and reach the escape. Use `/missionleave` to end a test early.
3. Reopen the editor, select the tested heist and click **Publish**. On a regular eligible character, open `/missionboard`, choose **View plan**, then select the contract to mark the dispatcher on GPS. Press **E** at the dispatcher to accept.
4. To revise a live heist, edit it and choose **Save draft**. Players continue seeing the published version until you publish again. **Take offline** stops new starts. Active crews can finish their run.

## Run a crew check

Have the leader start at the dispatcher and type `/missioninvite 27`, replacing `27` with the teammate’s server ID. The teammate must stand at the original dispatcher and type `/missionjoin` within 45 seconds. Invite the full crew before completing the first objective.

Use `/heistplan` during the run to check the roster and see which objectives are ready, locked, in progress or complete. The leader may start alone, but live interactions require the configured minimum crew. Regroup before pressing **E** at the escape. Only crew members within 35 metres in the mission instance share the bank payout. If the leader leaves, the run closes for everyone.

## Create a vehicle recovery job

Open `/missioncreator` and select **New recovery**. Set the title, category, vehicle and total payout. Place the dispatcher, pickup and delivery. Give the vehicle room to spawn and place delivery at least 30 metres from pickup. Choose whether destruction ends the run or allows one replacement vehicle. Test, then publish. During play, a crew member must drive the assigned vehicle and stop within seven metres of delivery.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Editor says staff permission is required | Ask the server owner to confirm your ACE group has `sin.missions.edit`. |
| Draft saves but testing or publishing fails | Place the dispatcher and every objective. Check crew limits, a loot step and the final escape. |
| Published heist is missing | Check the heist category switch and the character’s Qbox gang. Use `/missionboard` for this release. Laptop apps need integration. |
| An objective won’t start | Check prerequisites and minimum crew in `/heistplan`. Stand at the marker and check whether a teammate is already using it. |
| A second editor saved changes | Reopen the editor, review the latest draft, then reapply your changes. |
| A player reports missing money | Confirm it was a live run, the total payout was above zero, and the player was at the escape. Check bank records and server payout logs before adjusting a balance. |

## Server owner setup

Enable OneSync. Start `ox_lib` and `qbx_core` first, plus `qbx_vehiclekeys` if used. Grant the editor permission to your staff group and start the resource in `server.cfg`:

```cfg
add_ace group.admin sin.missions.edit allow
ensure sin-missioncreator
```

Defaults in `config.lua` are four crew members, a $20,000 payout cap, a 20-minute run limit and a 15-minute completion cooldown. `Config.Categories.heist` and `Config.Categories.illegal` independently control public availability. Restart the resource after changing configuration, once active crews have finished. Keep the resource folder name and its FiveM KVP data when updating so saved missions remain available.
