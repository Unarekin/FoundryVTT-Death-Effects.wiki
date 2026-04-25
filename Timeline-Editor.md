The timeline editor is a powerful tool to help visualize and edit the individual effects for a given configuration.

<img width="747" height="494" alt="image" src="https://github.com/user-attachments/assets/09d3bd58-338c-4294-b776-a23dd7edc1d1" />

## The Effects List

This section should be largely self-explanatory.  Here, each effect in the sequence is listed alongside a button to edit or delete the effect.

## The Timeline View

The timeline view is a horizontal representation of where each effect falls relative to the others in the sequence.  Here you can quickly see when an effect will trigger and how long it will last.

Along the top of the timeline view is a running track of time, given in milliseconds.  Each tick on this track is 50 milliseconds in length.

Each effect has one or more **keyframes** in the timeline.  Keyframes mark the beginning and end of the effect, and are denoted as golden diamonds.  Keyframes can be dragged back and forth on the timeline view to change the start time and/or duration of a given effect.

The blue bars in the timeline represent the duration of a given effect, and will have a keyframe on either end.  The entire effect can be dragged via the bar to change its start time without changing the duration.

## Editing an Effect

<img width="535" align="right" alt="image" src="https://github.com/user-attachments/assets/62ea3097-79e8-43ab-a910-838a160005e3" />

Effects can be edited by clicking their name or the gear icon in their row in the effects list.  This will open a dialog window to allow for changing each of the properties of that effect.

All effects have several properties in common:
- **Label**: This is text that is displayed on the effects list in the timeline editor, if provided
- **Start**: The amount of time, in milliseconds, from the beginning of the sequence to trigger this particular effect.
- **Duration**: Most, but not all, effects have a duration field.  This is the length of the effect, given in milliseconds.
- **Easing:** Several of the effects have an easing property.  See the [Easing](https://github.com/Unarekin/FoundryVTT-Death-Effects/wiki/Easing) page in the wiki for more information on this property.