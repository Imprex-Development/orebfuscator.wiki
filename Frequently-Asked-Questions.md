## Why use Orebfuscator over Paper's built-in anti-xray?
* Orebfuscator offers a two level cache for already obfuscated chunks to safe on computing power
* Orebfuscator provides more advanced configuration to tune every little detail to your liking
* Orebfuscator adds the proximity hider which is able to hide surface blocks and reveal them should a player be close enough to them
* Orebfuscator is designed to run in the main game thread as little as possible (which should lessen its impact on the TPS)

## What is the proximity hider?
The proximity hider obfuscates surface-level blocks and reveals them to nearby players. This can be helpful since an anit-xray only obfuscates below surface-level blocks to create the illusion for non-xray players that their is no anti-xray. 
