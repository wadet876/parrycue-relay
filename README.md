# ParryCue relay

A one-page relay for the ParryCue Deadlock accessibility mod (a visual parry prompt for players who can't rely on the audio cue).

Deadlock's in-game browser panel only opens https pages, so the ParryCue UI mod loads this page. The page connects to the ParryCue listener running on the same PC (`http://127.0.0.1:39017`) and passes cues to the mod by changing its title. It sends nothing anywhere else, and it does nothing on a PC that isn't running ParryCue.
