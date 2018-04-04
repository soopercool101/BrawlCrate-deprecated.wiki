### StageBox v0.1 Beta
* Archives
  * Resources originally saved with LZ77 will be saved as ExtendedLZ77 when the stage is saved
* Collision Editor
  * Fixed collision node not saving when deleting collision objects or linking/unlinking bones
  * Added Perspective and Orthographic camera buttons to the collision editor
  * "Crash1" collision type renamed to "SpikesTargetTestOnly"
* File Manager
  * Uses extensions when importing and exporting Stage Parameters (.stpm), SCLA files (.scla), and STDT files (.stdt)
  * Only will open files used for Brawl Stages by default
* SCLA
  * Updated with known values
    * Unknown1 -> Traction
    * Unknown2 -> HitDataSet
* Stage Parameters
  * Updated with known values
    *  CameraAngle -> CameraFOV
    *  Value15 -> HorizontalRotationFactor
    *  Value16 -> VerticalRotationFactor
    *  Value17 -> CharacterBubbleBufferMultiplier
    *  Value19 -> CameraSpeed
* STDT
  * Can now import STDT files into an ARC