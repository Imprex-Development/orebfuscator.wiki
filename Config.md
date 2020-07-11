The config is divided in multiple sections. We will explain each of them in detail in the following. The current version of the config is 1 and should not be editing unless you have good reason to do so.

## general

| name | description | default value |
|--|--|--|
| updateOnBlockDamage | Whether block damage (when a player is in the process digging/breaking a block) should count as block update. | `true` |
| bypassNotification | Notify a player that he is bypassing obfuscation. | `true` |
| initialRadius | Depth of opaque blocks needed for obfuscation. For a value of `1` only surface blocks won't get obfuscated. If the value is `0` all blocks including surface blocks get obfuscated. | `1` |
| updateRadius | Radius of neighboring blocks to deobfuscate once a block gets updated (break/explode/etc). | `2` |
| proximityHiderRunnerSize | How many threads the proximity hider should use. | `4` |


## cache

The cache is used to cache already obfuscated chunks and has two layers. Layer one is a memory cache which has a max size and expire time. Layer two is a disk cache which stores flushed chunks. Chunks get flushed when they exide the expiration time or the cache reached its max size and the chunk is the oldest in terms of last access. When a chunk is request layer one gets checked first then layer two and if both don't contain the chunk it gets obfuscated and put in the first layer.

| name | description | default value |
|--|--|--|
| enabled | Whether the cache should be used or not. | `true` |
| baseDirectory | Directory which the cache should be saved to once flushed from memory. This path is relative starting in the same directory as your worlds. | `'orebfuscator_cache/'` |
| maximumOpenRegionFiles | Maximum number of concurrently open region files (file descriptors). | `256` |
| deleteRegionFilesAfterAccess | Minimum amount of time between the last access of region file and its deletion. | `172800000‬` *(2d in ms)* |
| maximumSize | Maximum amount of chunks in memory cache. | `4096` |
| expireAfterAccess | Time for a chunk in memory to expire. | `30000` *(30s in ms)* |

