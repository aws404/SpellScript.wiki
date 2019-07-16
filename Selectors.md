There are currently three selectors:
## spell (eg: 'spell.wait(1000);')
* The 'spell' selector is used when adjusting certain elements of the spell itself.

## caster (eg: 'caster.teleportRelative(1, 1, 1);')
* The 'caster' selector is used to target the person who initiated the spell.
* It shares all the same functions as the 'target' selector, and in some cases, they may target the same entity.

## target (eg: 'target.adjustHealth(-20);')
* The 'target' selector is used to target the person who the spell is aimed at.
* If a spell is cast by an Entity on itself, that entity will be both the 'caster' and the 'target'.
* It shares all the same functions as the 'caster' selector.