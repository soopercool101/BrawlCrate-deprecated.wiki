Assumed difficulty is indicated on a scale of 1 `*` to 5 `*****`. Entries labelled with 6 `******` are essentially pipe dreams at this point in time.

* ARChives
  * Grey out any resources that have duplicates earlier in the ARChive and therefore will not be loaded in game `***`
  * Grey out resources that would not be loaded by the base stage `*****`
* CHR0 Animations
  * Add frame skip for previews `*****`
  * Fix issues with 0.77 animations occasionally having odd behavior in game `****`
  * Crop animations `***`
* MDL0
  * Improve Model Optimizer `******`
  * Split off and export objects as seperate mdl0 `*****`
* MiscData
  * Allow Hex Editor editing of unrecognized MiscData `***`
* Model Previewer
  * Backport improvements to when previews are updated from 0.78 `**`
* SceneData
  * Add model preview with edit functionality for SceneData `*****`
  * Add dummy character model to the model previewer to preview character lighting `****`
  * Edit which lights are active in collision editor `*****`
* Stage Effects
  * Allow movement of GFX transmitters from the model previewer `*****`
* Stage Parameters
  * Import STPM `*`
  * Preview and Edit shadow angle directly from the model previewer (Should be after dummy character model addition) `*****`
  * Add optional save option to ensure PM camera is used `***`
  * Add preview wind to model editor (Should be after dummy character model addition) `******`
  * Add camera and pause camera editor to the model previewer `***`
  * Add camera and pause camera preview to the model previewer `*****`
* SCLA
  * Import SCLA `*`
  * Edit Collision Type properties directly from the Collision Editor `*****`
* STDT
  * Create new STDT `**`
  * Add/Remove entries from STDT `***`
  * Rename to Stage Trap Data Table (to match Stage Parameter update) `*`
  * Add support for labelling of STDT entries (Possibly use an extra MSBIN to load entrylist?) `****`
* Other
  * Allow creation of internal MSBIN metadata to ensure the base stage and any relevant information regarding this are maintained in the stage `****`
  * Integrate with Stage Annotation Project and allow automatic adding of up-to-date annotations when a stage is opened `******`