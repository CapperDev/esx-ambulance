# esx-ambulance
Fix black screen after revive/bleedout

Eliminated duplicate DoScreenFadeIn calls that caused the screen to reset to black. Moved player cleanup (isDead, EndDeathCam) directly into RespawnPed and removed the recursive revive event trigger from within RespawnPed. Fixed RemoveItemsAfterRPDeath to wait for fade-out before respawning.
