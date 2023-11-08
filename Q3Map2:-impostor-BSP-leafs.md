A new way to control what surfaces are visible from where.

This came up on [Discord](https://discord.com/channels/200934142278369281/1103343199113711766/1171851782796881940), this is the result.

Proposal: a new entity, codename `_impostor`, generates a leaf not reachable through the BSP (by re-using a bisect plane we can guarantee unreachability (does the renderer allow that?)). The mapper has control over where this leaf is visible from, i.e. which other leafs include id in their PVS.

Use cases:

1. A building has an intricate interior. From the outside, a low poly/detail version is displayed instead when looking through windows. From inside, through the window you see a low poly version of the outside.
2. Distance-based LOD switching
3. Screwing with players by showing different geometry based on where you look at it from

All of that can be achieved by modifying the PVS of BSP leafs.

This would be implemented using a new kind of portal. If this portal is visible, the impostor is, too. It's probably usually a good idea to also make it an antiportal, so 

Do artists need per-impostor lighting options? We only have one shared lightgrid, but as far as lightmaps go, we can go wild. Which could e.g. simulate HDR by showing a darker version of the room from outside and a brighter version of the outside from inside.

In any case the light stage needs to be adjusted, because we don't want impostors to cast shadows on geometry they replace.

Which raises the question of how to determine what geometry is being replaced. Is it enough to be able to add new surfaces to a PVS, or do we want to simultaneously remove existing ones, if present? Probably the latter. So there should be a new shader for a brush hull that envelops the area to be replaced, which may or may not create additional portals for clean cuts.

To support custom _cs and _rs settings within an impostor, we need to be able to split an impostor into two entities that get merged. Maybe using the `team` property?

For LODs, a hierarchy of impostors needs to be defined. Maybe they could be targeted to one another in a chain, to signal "if A is visible, remove B from the PVS".

In addition to portals through which the impostor is visible, would it be beneficial to also be able to define volumes from inside which it is visible? If we want to draw impostors while you are inside of them, this might be necessary?

Limitation: impostors can presumably contain/display no entities, at least none that are PVS-culled.

What does it look like when you watch another player enter an impostor?