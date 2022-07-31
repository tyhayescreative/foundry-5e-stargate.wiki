MATT PREFABS
============

Use tagger-wildcard feature - add a `{#}` into the tagger tag, and that will create a wildcard that is replaced with an index when the prefab is instantiated.

If we need to edit the prefab - go to "Configure controls" > "Tagger" > And check the "Don't apply tag rules on drop modifier.

Effects on Weapons
==================

* Effects to be applied to the target on a hit are done by DAE.
* Effects to be applied to the wielder are done in the base item dialog "effects" pane.
* for custom animations see https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/MidiQOL-&-JB2A-Fire-Bolt

Contextural Features
====================

Features that give bonuses/advantage on skill/ability checks/saves in certain circumstances (e.g. against poison)
* make the feature a self-targeting utility feature
* give it a DAE bonus as appropriate, with an special expiration after the check
* see Features > Aturen Features > Naturalist for an example


Traps & Grenades
================
Need to update to use automated evocations
* not sure I can scale the tiles attached to the actors, so may need to use the token/actor to store a flag that has the DC using automated animations
* Grenades also need on create macros to add them to the initiative tracker, if AE doesn't do that. And maybe an on start of turn macro (could do with a tile keyed to its own actor?)  to explode it (trigger the control tile).
