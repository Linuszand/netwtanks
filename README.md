# Network Tank Arena
## Summary
### Interpolation
I've improved upon the tank's jittering by implementing interpolation, which smooths out the tank's movement by interpolating both position & rotation between two snapshot points, but which, regrettably introduces delay.
## How to Run
### Via Github
1. Clone from github using whatever method you want.
2. Start the project using Unreal/Epic Games Launcher or start via IDE.
### Via the project I sent from Omniway
1. Start the project using Unreal/Epic Games Launcher or start via IDE.

## How to Test
1. Click on the three vertical dots next to the STOP button.
2. Under multiplayer options, change the netmode to listen server.
3. Also, just above netmode, change to amount of players to 2 instead of one.
4. Under modes, click on New Editor Window (PIE).
5. Click on either of the windows to control the tank you want to control and test if the interpolation is working.
6. If you want to test impaired network conditions, go to Editor Preferences.
7. Click on Play under the LEVEL EDITOR text.
8. Scroll down to Enable Network Emulation and then play around with the settings. Try both normal conditions and worse network conditions.
9. Done.

## What I Changed/Improved/Implemented
- Added `FTankSnapshot` which is a struct that contains, position, rotation, timestamp & turret rotation (`TankSnapShot.h`).
- Added `OnRep_ServerSnapshot()` (`TankPawn.h/cpp`).
- Added snapshot buffering in `ATankPawn::OnRep_ServerSnapshot` using `GetWorld()->GetTimeSeconds()` for `Timestamp`, including a `WakeUpSnapshot` when the gap behind the last buffered snapshot exceeds 0.2 seconds.
- In the Tick method inside TankPawn.cpp, I added `ROLE_SimulatedProxy`. It does five things:
  1. Sets a `RenderTime` which is just the current time in seconds (`GetWorld()->GetTimeSeconds()`) minus an `InterpDelay`.
  2. Declares two variables `TargetLoc` and `TargetRot` to be used for Location and Rotation.
  3. It calls the `TryCalculateSnapshotInterpolation(SnapshotBuffer, RenderTime, TargetLoc, TargetRot)`, and if it succeeds, we set the actors location and rotation using `SetActorLocationAndRotation(TargetLoc, TargetRot);`.
  4. Removes old & already used snapshots, so that the array `SnapshotBuffer` does not grow indefinitely/infinitely in memory with `SnapshotBuffer.RemoveAt(0);`.
  5. If `TryCalculateSnapshotInterpolation` fails, then we have a fallback, first checking if we have any snapshots in the buffer, and then checking if `RenderTime > SnapshotBuffer.Last().Timestamp`. If RenderTime has gone past the Timestamp, then we `SetActorLocationAndRotation` again, but with `SmoothLoc` and `SmoothRot`. They are just two variables with values calculated from `VInterpTo` & `Slerp`. 
- Implemented `TryCalculateSnapshotInterpolation`:
  1. Return `false` early if `Buffer.Num() < 2`, making sure there are always at least two snapshots in `TArray<FTankSnapshot>` buffer.
  2. Get `IndexAfter` when `Buffer[i].Timestamp > RenderTime`
  3. Verify `IndexAfter > 0`, so that `SnapshotBefore` & `SnapshotAfter` are always valid indices. 
  4. Calculate `TimeDifference = SnapshotAfter.Timestamp - SnapshotBefore.Timestamp` to get the elapsed time between those snapshots. 
  5. Guard against zero division errors, and also setting the values of OutLocation and OutRotation if the `TimeDifference` is very close to zero and returning true early.
  6. Calculate `Alpha = (RenderTime - SnapshotBefore.Timestamp) / TimeDifference` to get a nice 0.0 to 1.0 ratio for usage in interpolation functions.
  7. Interpolate location with `FMath::Lerp` and rotation with `FQuat::Slerp` between before and after, using the alpha value.

## Important client/server, authority and replication decisions
1. The `FTankSnapshot` struct was a great decision, because it's reusable and can be used for both the server-side tank state & client-side.
2. Adding `TryCalculateSnapshotInterpolation` to the already existing `TankGameplayMath` file as a function to not clutter the `TankPawn.cpp` unnecessarily.
3. Server state replicates via ServerSnapshot, while the local/client-side is in `Tick` using `ROLE_SimulatedProxy`.
4. Guard statements for edge cases, such as `if (Buffer.Num() < 2) { return false; }` or `if (TimeDifference <= UE_KINDA_SMALL_NUMBER)`.

## The network conditions used for testing
I also have videos for these.
1. Baseline 
2. Bad Network Condition (Pre-existing network condition in unreal settings)

## At least one networking/synchronization problem you encountered and how you diagnosed it
1. I believe I noticed the tank moving slightly on the client-side after I moved it on the server-side when I added a lot of `InterpDelay`, and then proceeded to move as expected after that slight 'movement'. I tried experimenting by removing `SetReplicateMovement(false);`, but I don't think that fixed it. I'm actually not 100% sure what caused it. This is a bit nitpicky, though.
2. The main networking problem I got hung up on before my improvement was the fact that the client-side tank was jittering a lot. I diagnosed it by observing the client-side tank, and decided to implement interpolation to smooth the movement out.
3. The delay, but this feels like it's inevitable because interpolation is meant to cause a delay to smooth out the movement.

## The networking improvement or optimization you made, including why you chose it
I implemented interpolation, and I chose to do it because I thought it was interesting, but also because the client-side tank jittering so much was unacceptable. I needed it to be smooth.

## Known limitations, trade-offs or remaining problems.
1. The client-side tank slightly moving instantly when the server-side tank moves and then moving correctly afterwards.
2. I didn't add interpolation to the tank's bullets, but that's fine.
3. The delay that the client-side tank has, since I did not implement client-side prediction.