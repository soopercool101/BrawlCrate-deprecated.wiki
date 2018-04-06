### StageBox v0.1 Beta
* Archives
  * Resources originally saved with LZ77 will be saved as ExtendedLZ77 when the stage is saved
  * Uses spaces instead of CamelCase for data
* Collision Editor
  * Collision Files are now displayed in-editor as "Collision Data [X]", where "X" is the FileIndex
  * Fixed collision node not saving when deleting collision objects or linking/unlinking bones
  * Added Perspective and Orthographic camera buttons to the collision editor
  * Renamed collision materials to better describe what they do
  * Add support for collision types 0x1E and 0x1F, which were not recognized by BrawlBox
* File Manager
  * Uses extensions when importing and exporting Stage Parameters (.stpm), SCLA files (.scla), and STDT files (.stdt)
  * Only will open files used for Brawl Stages by default
* SCLA
  * Updated with known values
    * Unknown1 -> Traction
    * Unknown2 -> HitDataSet
  * Entries renamed to match collision materials
  * SCLA now is recognized as a readable filetype with its own icon
  * Can now import SCLA files into an ARC
  * SCLA name is now displayed in-editor as "Stage Collision Attributes [X]", where "X" is the FileIndex 
* Stage Parameters
  * Updated with known values
    *  CameraAngle -> CameraFOV
    *  Value15 -> HorizontalRotationFactor
    *  Value16 -> VerticalRotationFactor
    *  Value17 -> CharacterBubbleBufferMultiplier
    *  Value19 -> CameraSpeed
  * Can now import STPM files into an ARC
  * Stage Parameter name is now displayed in-editor as "Stage Parameters [X]", where "X" is the FileIndex
* STDT
  * Can now import STDT files into an ARC
  * STDT name is now displayed in-editor as "Stage Trap Data Table [X]", where "X" is the FileIndex