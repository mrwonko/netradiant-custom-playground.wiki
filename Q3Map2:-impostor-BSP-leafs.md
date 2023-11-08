A new way to control what surfaces are visible from where.

This came up on [Discord](https://discord.com/channels/200934142278369281/1103343199113711766/1171851782796881940), this is the result.

Proposal: a new entity, codename `_impostor`, generates a leaf not reachable through the BSP (by re-using a bisect plane we can guarantee unreachability). The mapper has control over where this leaf is visible from, i.e. which other leafs include id in their PVS.