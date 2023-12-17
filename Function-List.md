## Math Functions

Interpolate

add

subtract

multiply

divide

remainder

power

min

max

log

log10

cos

sin

tan

acos

asin

atan

atan2

rand

round

truncate

trunc

ceil

floor

absolute

modc

pi

negative

successor

predecessor
## Text Functions

InstallFont

ToString

IntToString

itoa

rtoa

rtos

vtos

atoi

ator

TrimString

SplitString
## Path Functions

GetFileDirectory

GetFilePathList

GetDirectoryList

GetModuleDirectory

GetMainStgScriptPath

GetMainPackageScriptPath

GetMainStgScriptDirectory

GetCurrentScriptDirectory

GetScriptPathList
## Time Functions

GetCurrentDateTimeS

GetStageTime

GetPackageTime

GetSystemTime

GetTimeScale

SetTimeScale

GetCurrentFps

GetReplayFps
## Debug Functions

WriteLog

RaiseError

assert
## Common Data Functions

SetCommonData

GetCommonData

ClearCommonData

DeleteCommonData

SetAreaCommonData

GetAreaCommonData

ClearAreaCommonData

DeleteAreaCommonData

CreateCommonDataArea

IsCommonDataAreaExists

CopyCommonDataArea

GetCommonDataAreaKeyList

GetCommonDataValueKeyList

SaveCommonDataAreaA1

LoadCommonDataAreaA1

SaveCommonDataAreaA2

LoadCommonDataAreaA2

SaveCommonDataAreaToReplayFile

LoadCommonDataAreaFromReplayFile
## Audio Functions

LoadSoundData

ReloadSoundData

SoundData_Play

LoadSound

RemoveSound

PlayBGM

PlaySE

StopSound
## Input Functions

GetVirtualKeyState

SetVirtualKeyState

AddVirtualKey

AddReplayTargetVirtualKey

GetKeyState

GetMouseState

GetMouseX

GetMouseY

GetMouseMoveZ

SetSkipModeKey
## Render Functions

LoadSpriteData

ReloadSpriteData

RemoveSpriteData

LoadTexture

LoadTextureInLoadThread

RemoveTexture

GetTextureWidth

GetTextureHeight

SetFogEnable

SetFogParam

GetFogStart

GetFogEnd

ClearInvalidRenderPriority

SetInvalidRenderPriorityA1

GetReservedRenderTargetName

CreateRenderTarget

RenderToTextureA1

RenderToTextureB1

SaveRenderedTextureA1

SaveRenderedTextureA2

SaveSnapShotA1

SaveSnapShotA2

IsPixelShaderSupported

SetShader

SetShaderI

ResetShader

ResetShaderI
## 3D Camera Functions

SetCameraX

SetCameraY

SetCameraZ

SetCameraXYZ

SetCameraFocusX

SetCameraFocusY

SetCameraFocusZ

SetCameraFocusXYZ

SetCameraOffsetX

SetCameraOffsetY

SetCameraOffsetZ

SetCameraOffsetXYZ

SetCameraFocusOffsetX

SetCameraFocusOffsetY

SetCameraFocusOffsetZ

SetCameraFocusOffsetXYZ

SetCameraUp

SetCameraRadius

SetCameraAzimuthAngle

SetCameraElevationAngle

SetCameraYaw

SetCameraPitch

SetCameraRoll

SetCameraFOV

ChangeCameraXYZ

ChangeCameraOffsetXYZ

ChangeCameraFocusXYZ

ChangeCameraFocusOffsetXYZ

ChangeCameraFOV

StartCameraSwayA1

StartCameraSwayB1

EndCameraSway

GetCameraX

GetCameraY

GetCameraZ

GetCameraFocusX

GetCameraFocusY

GetCameraFocusZ

GetCameraRadius

GetCameraAzimuthAngle

GetCameraElevationAngle

GetCameraYaw

GetCameraPitch

GetCameraRoll

GetCameraFOV

SetCameraPerspectiveClip
## 2D Camera Functions

Set2DCameraFocusX

Set2DCameraFocusY

Set2DCameraAngleZ

Set2DCameraRatio

Set2DCameraRatioX

Set2DCameraRatioY

Reset2DCamera

Get2DCameraX

Get2DCameraY

Get2DCameraAngleZ

Get2DCameraRatio

Get2DCameraRatioX

Get2DCameraRatioY
## Script Functions

LoadScript

LoadScriptInThread

LoadInstructionScriptInThread

StartScript

StartInstructionScript

CloseScript

IsCloseScript

SetScriptArgument

GetScriptArgument

GetScriptArgumentCount

CloseStgScene

GetOwnScriptID

GetEventType

GetEventArgument

SetScriptResult

GetScriptResult

SetAutoDeleteObject

NotifyEvent

NotifyEventAll

GetScriptInfoA1

BossScript_InitializeDialogue

BossScript_InitializeNonSpell

BossScript_InitializeSpell

BossScript_FlagSurvival
## System Functions

SetStgFrame

GetStgFrame

GetScore

AddScore

GetGraze

AddGraze

GetPoint

AddPoint

SetItemRenderPriorityI

SetShotRenderPriorityI

GetStgFrameRenderPriorityMinI

GetStgFrameRenderPriorityMaxI

GetItemRenderPriorityI

GetShotRenderPriorityI

GetPlayerRenderPriorityI

GetCameraFocusPermitPriorityI

GetStgFrameLeft

GetStgFrameTop

GetStgFrameWidth

GetStgFrameHeight

GetStgCenterX

GetStgCenterY

GetScreenWidth

GetScreenHeight

IsReplay

AddArchiveFile

SetItemCreateInstruction

SetItemAutoCollectRadiusInstruction

SetItemAutoCollectLineInstruction

SetDefaultShotToItem

System_SetDefaultShotFireSound

System_SetDefaultShotTransformSound

System_SetDefaultShotDestroySound

System_SetDefaultEnemyDestroySound

System_SetDefaultPlayerFireSound

System_SetDefaultPlayerDownSound
## Player Functions

GetPlayerObjectID

GetPlayerScriptID

SetPlayerSpeed

SetPlayerClip

SetPlayerLife

SetPlayerSpell

SetPlayerPower

SetPlayerInvincibilityFrame

SetPlayerDownStateFrame

SetPlayerRebirthFrame

SetPlayerRebirthLossFrame

SetPlayerAutoItemCollectLine

SetPlayerAutoItemCollectRadius

SetForbidPlayerShot

SetForbidPlayerSpell

SetForbidPlayerMovement

GetPlayerX

GetPlayerY

GetPlayerState

GetPlayerSpeed

GetPlayerClip

GetPlayerLife

GetPlayerSpell

GetPlayerPower

GetPlayerInvincibilityFrame

GetPlayerDownStateFrame

GetPlayerRebirthFrame

GetAngleToPlayer

IsPermitPlayerShot

IsPermitPlayerSpell

IsPlayerLastSpellWait

IsPlayerSpellActive

GetPlayerID

GetPlayerReplayName

DisableNonFocusPlayerShots

IsNonFocusPlayerShotsDisabled

DisableFocusPlayerShots

IsFocusPlayerShotsDisabled

ForceOnlyNonFocusPlayerShots

IsOnlyNonFocusPlayerShotsForced

ForceOnlyFocusPlayerShots

IsOnlyFocusPlayerShotsForced
## Enemy Functions

CreateEnemyA1

CreateEnemyA2

GetEnemyBossSceneObjectID

GetActiveEnemyBossScene

GetEnemyBossObjectID

GetAllEnemyID

GetAllRegisteredEnemyID

GetNearestEnemyID

GetIntersectionRegistedEnemyID

GetEnemyIntersectionPosition

GetAllEnemyIntersectionPosition

GetEnemyIntersectionPositionByIdA1

GetEnemyIntersectionPositionByIdA2

ResetEnemyBossScenes

LoadEnemyShotData

ReloadEnemyShotData
## Shot Functions

DeleteShotAll

DeleteShotInCircle

CreateShotA1

CreateShotA2

CreateShotOA1

CreateShotB1

CreateShotB2

CreateShotOB1

CreateLooseLaserA1

CreateStraightLaserA1

CreateCurveLaserA1

CreateStraightLaserZ1

CreateLooseLaserZ1

CreateCurveLaserZ1

SetShotIntersectionCircle

SetShotIntersectionLine

GetShotIdInCircleA1

GetShotIdInCircleA2

GetShotCount

SetShotAutoDeleteClip

GetShotDataInfoA1

StartShotScript
## Shot Group Functions

CreateShotDictionary

ShotDictionary_Activate

ShotDictionary_Deactivate

ShotGroup_Initialize

ShotGroup_SetFireStyle

ShotGroup_SetFireRadius

ShotGroup_SetOriginPointOffset

ShotGroup_SetSpeed

ShotGroup_SetRandomSpeeds

ShotGroup_SetAngle

ShotGroup_SetGraphic

ShotGroup_SetDelay

ShotGroup_SetShotCount

ShotGroup_SetFireSound

ShotGroup_SetTransformSound

ShotGroup_SetDrawRotation

ShotGroup_InvertDrawRotation

ShotGroup_AutoAttach

ShotGroup_SetParent

LaserGroup_Initialize

LaserGroup_SetType

LaserGroup_SetLength

LaserGroup_SetRenderWidth

LaserGroup_SetIntersectionWidth

StraightLaserGroup_LinkAngles

AddShotPattern_Boost

SetShotPattern_Boost

AddShotPattern_Accelerate

SetShotPattern_Accelerate

AddShotPattern_AccelerateAtAngle

SetShotPattern_AccelerateAtAngle

AddShotPattern_ChangeSpeed

SetShotPattern_ChangeSpeed

AddShotPattern_ChangeSpeedAtAngle

SetShotPattern_ChangeSpeedAtAngle

AddShotPattern_AngularVelocity

SetShotPattern_AngularVelocity

AddShotPattern_InterpolateSpeed

SetShotPattern_InterpolateSpeed

AddShotPattern_InterpolateAngle

SetShotPattern_InterpolateAngle

AddShotPattern_Orbit

SetShotPattern_Orbit

AddShotPattern_ChangeMotion

SetShotPattern_ChangeMotion

AddShotPattern_MotionVector

SetShotPattern_MotionVector

AddShotPattern_ReflectAtBorder

SetShotPattern_ReflectAtBorder

AddShotPattern_FireAtBorder

SetShotPattern_FireAtBorder

AddShotPattern_FireAtFrame

SetShotPattern_FireAtFrame

AddShotPattern_DeleteAndFire

SetShotPattern_DeleteAndFire

AddShotPattern_FireAndAttach

SetShotPattern_FireAndAttach

AddShotPattern_Armor

SetShotPattern_Armor

AddShotPattern_IgnoreAutoDelete

SetShotPattern_IgnoreAutoDelete

AddShotPattern_ChangeGraphic

SetShotPattern_ChangeGraphic

AddShotPattern_ChangeBlendType

SetShotPattern_ChangeBlendType

AddShotPattern_ChangeFilterType

SetShotPattern_ChangeFilterType

AddShotPattern_Wait

SetShotPattern_Wait

AddShotPattern_Jump

SetShotPattern_Jump

AddShotPattern_PlaySE

SetShotPattern_PlaySE

AddShotPattern_Delete

SetShotPattern_Delete

AddShotPattern_DeleteToItem

SetShotPattern_DeleteToItem

ShotGroup_GetPatternSize

ShotGroup_Fire
## Item Functions

CreateItemA1

CreateItemA2

CreateItemU1

CreateItemU2

CreateItemS1

CollectAllItems

CollectItemsByType

CollectItemsInCircle

CancelCollectItems

GetItemCount

StartItemScript

SetDefaultBonusItemEnable

LoadItemData

ReloadItemData
## Other Functions

StartSlow

StopSlow

IsIntersected_Line_Circle

IsIntersected_Obj_Obj

GetObjectDistance

GetObject2dPosition

Get2dPosition

append

erase

compare

length

concatenate

slice

not

call_func
## Object Functions

Obj_Delete

Obj_IsDeleted

Obj_SetVisible

Obj_IsVisible

Obj_SetRenderPriority

Obj_SetRenderPriorityI

Obj_GetRenderPriority

Obj_GetRenderPriorityI

Obj_GetValue

Obj_GetValueD

Obj_SetValue

Obj_DeleteValue

Obj_IsValueExists

Obj_GetIValue

Obj_GetIValueD

Obj_SetIValue

Obj_DeleteIValue

Obj_IsIValueExists

Obj_GetType

Obj_GetTimeScale

Obj_SetTimeScale
## Render Object Functions

ObjRender_SetX

ObjRender_SetY

ObjRender_SetZ

ObjRender_SetPosition

ObjRender_SetPosition2D

ObjRender_SetAngleX

ObjRender_SetAngleY

ObjRender_SetAngleZ

ObjRender_SetAngleXYZ

ObjRender_SetRotationX

ObjRender_SetRotationY

ObjRender_SetRotationZ

ObjRender_SetRotationXYZ

ObjRender_SetScaleX

ObjRender_SetScaleY

ObjRender_SetScaleZ

ObjRender_SetScaleXYZ

ObjRender_SetColor

ObjRender_SetColorHSV

ObjRender_SetAlpha

ObjRender_SetBlendType

ObjRender_SetFilterType

ObjRender_Attach

ObjRender_ChangePositionBezier

ObjRender_GetX

ObjRender_GetY

ObjRender_GetZ

ObjRender_GetAngleX

ObjRender_GetAngleY

ObjRender_GetAngleZ

ObjRender_GetScaleX

ObjRender_GetScaleY

ObjRender_GetScaleZ

ObjRender_GetBlendType

ObjRender_SetZWrite

ObjRender_SetZTest

ObjRender_SetFogEnable

ObjRender_SetPermitCamera

ObjRender_SetCullingMode
## Primitive Object Funtions

ObjPrim_Create

ObjPrim_SetPrimitiveType

ObjPrim_SetVertexCount

ObjPrim_GetVertexCount

ObjPrim_SetTexture

ObjPrim_SetTextureFromSpriteData

ObjPrim_GetTextureWidth

ObjPrim_GetTextureHeight

ObjPrim_SetVertexPosition

ObjPrim_GetVertexPosition

ObjPrim_SetVertexUV

ObjPrim_SetVertexUVT

ObjPrim_SetVertexColor

ObjPrim_SetVertexAlpha

ObjPrim_SetSpriteDataInstruction
## 2D Sprite Object Functions

CreateSpriteA1

CreateSpriteA2

ObjSprite2D_SetSourceRect

ObjSprite2D_SetDestRect

ObjSprite2D_SetDestCenter

ObjSprite2D_SetSpriteData

ObjSprite2D_SetSpriteDataB
## 2D Sprite List Object Functions

ObjSpriteList2D_SetSourceRect

ObjSpriteList2D_SetDestRect

ObjSpriteList2D_SetDestCenter

ObjSpriteList2D_SetRectsFromSpriteData

ObjSpriteList2D_AddVertex

ObjSpriteList2D_CloseVertex

ObjSpriteList2D_ClearVertexCount
## 3D Sprite Object Functions

CreateSprite3DA1

ObjSprite3D_SetSourceRect

ObjSprite3D_SetDestRect

ObjSprite3D_SetSourceDestRect

ObjSprite3D_SetBillboard

ObjSprite3D_SetSpriteData
## Mesh Object Functions

ObjMesh_Create

ObjMesh_Load

ObjMesh_SetColor

ObjMesh_SetAlpha

ObjMesh_SetAnimation

ObjMesh_SetCoordinate2D

ObjMesh_GetPath
## Text Object Functions

ObjText_Create

ObjText_SetText

ObjText_SetFontType

ObjText_SetFontSize

ObjText_SetFontBold

ObjText_SetFontAntiAliasing

ObjText_SetFontColorTop

ObjText_SetFontColorBottom

ObjText_SetFontBorderWidth

ObjText_SetFontBorderType

ObjText_SetFontBorderColor

ObjText_SetMaxWidth

ObjText_SetMaxHeight

ObjText_SetLinePitch

ObjText_SetSidePitch

ObjText_SetTransCenter

ObjText_SetAutoTransCenter

ObjText_SetHorizontalAlignment

ObjText_SetSyntacticAnalysis

ObjText_GetTextLength

ObjText_GetTextLengthCU

ObjText_GetTextLengthCUL

ObjText_GetTotalWidth

ObjText_GetTotalHeight
## Shader Object Functions

ObjShader_Create

ObjShader_SetShaderF

ObjShader_SetShaderO

ObjShader_ResetShader

ObjShader_SetTechnique

ObjShader_SetVector

ObjShader_SetFloat

ObjShader_SetFloatArray

ObjShader_SetTexture

ObjShader_SetTextureRT
## Sound Object Functions

ObjSound_Create

ObjSound_Load

ObjSound_LoadStream

ObjSound_Play

ObjSound_Stop

ObjSound_SetVolumeRate

ObjSound_SetPanRate

ObjSound_SetFade

ObjSound_SetLoopEnable

ObjSound_SetLoopTime

ObjSound_SetLoopSampleCount

ObjSound_SetRestartEnable

ObjSound_SetSoundDivision

ObjSound_IsPlaying

ObjSound_GetVolumeRate
## File Object Functions

ObjFile_Create

ObjFile_Open

ObjFile_OpenNW

ObjFile_Store

ObjFile_GetSize
## Text File Object Functions

ObjFileT_GetLineCount

ObjFileT_GetLineText

ObjFileT_SplitLineText

ObjFileT_AddLine

ObjFileT_ClearLine
## Binary File Object Functions

ObjFileB_SetByteOrder

ObjFileB_SetCharacterCode

ObjFileB_GetPointer

ObjFileB_Seek

ObjFileB_ReadBoolean

ObjFileB_ReadByte

ObjFileB_ReadShort

ObjFileB_ReadInteger

ObjFileB_ReadLong

ObjFileB_ReadFloat

ObjFileB_ReadDouble

ObjFileB_ReadString
## Move Object Functions

ObjMove_SetX

ObjMove_SetY

ObjMove_SetPosition

ObjMove_SetSpeed

ObjMove_SetAngle

ObjMove_SetAcceleration

ObjMove_SetMaxSpeed

ObjMove_SetAngularVelocity

ObjMove_SetVelocityX

ObjMove_SetVelocityY

ObjMove_SetVelocityXY

ObjMove_SetAccelerationX

ObjMove_SetAccelerationY

ObjMove_SetAccelerationXY

ObjMove_SetMoveFieldA

ObjMove_SetMoveFieldB

ObjMove_SetMirrorMode

ObjMove_SetSpeedAtAngle

ObjMove_SetAccelerationAtAngle

ObjMove_InterpolatePosition

ObjMove_ChangeSpeed

ObjMove_ChangeAngle

ObjMove_ChangeSpeedAtAngle

ObjMove_SetRandomDestAtSpeed

ObjMove_SetRandomDestAtDistance

ObjMove_SetDestAtSpeed

ObjMove_SetDestAtFrame

ObjMove_SetDestAtWeight

ObjMove_AddPatternA1

ObjMove_AddPatternA2

ObjMove_AddPatternA3

ObjMove_AddPatternA4

ObjMove_AddPatternB1

ObjMove_AddPatternB2

ObjMove_AddPatternB3

ObjMove_GetX

ObjMove_GetY

ObjMove_GetSpeed

ObjMove_GetAngle
## Enemy Object Functions

ObjEnemy_Create

ObjEnemy_Regist

ObjEnemy_GetInfo

ObjEnemy_SetLife

ObjEnemy_AddLife

ObjEnemy_SetDamageRate

ObjEnemy_SetInvincibilityTime

ObjEnemy_SetIntersectionCircleToShot

ObjEnemy_SetIntersectionCircleToPlayer

ObjEnemy_SetPersistentIntersections

ObjEnemy_SetDestroyEffect

ObjEnemy_AddItemDropsA1

ObjEnemy_AddItemDropsA2

ObjEnemy_AddItemDropsU1

ObjEnemy_AddItemDropsU2
## Boss Scene Object Functions

ObjEnemyBossScene_Create

ObjEnemyBossScene_Regist

ObjEnemyBossScene_Add

ObjEnemyBossScene_LoadInThread

ObjEnemyBossScene_Initialize

ObjEnemyBossScene_GetInfo

ObjEnemyBossScene_SetBossType

ObjEnemyBossScene_SetSpellTimer

ObjEnemyBossScene_StartSpell

ObjEnemyBossScene_StartNextPhase

ObjEnemyBossScene_IsRegistered
## Shot Object Functions

ObjShot_Create

ObjShot_Regist

ObjShot_SetAutoDelete

ObjShot_FadeDelete

ObjShot_SetDeleteFrame

ObjShot_SetAutoDeleteDelay

ObjShot_SetSpellResistDelay

ObjShot_SetDamage

ObjShot_SetDelay

ObjShot_SetSpellResist

ObjShot_SetGraphic

ObjShot_SetSourceBlendType

ObjShot_SetPenetration

ObjShot_SetEraseShot

ObjShot_SetSpellFactor

ObjShot_ToItem

ObjShot_AddShotA1

ObjShot_AddShotA2

ObjShot_SetIntersectionEnable

ObjShot_SetIntersectionCircleA1

ObjShot_SetIntersectionCircleA2

ObjShot_SetIntersectionLine

ObjShot_SetItemChange

ObjShot_GetInitialX

ObjShot_GetInitialY

ObjShot_GetInitialSpeed

ObjShot_GetInitialAngle

ObjShot_GetInitialDelay

ObjShot_GetDamage

ObjShot_GetPenetration

ObjShot_GetDelay

ObjShot_IsSpellResist

ObjShot_GetImageID

ObjLaser_SetLength

ObjLaser_SetRenderWidth

ObjLaser_SetIntersectionWidth

ObjLaser_SetGrazeInvalidFrame

ObjLaser_SetInvalidLength

ObjLaser_SetItemDistance

ObjLaser_GetLength

ObjLaser_SetSource

ObjStLaser_SetAngle

ObjStLaser_GetAngle

ObjStLaser_SetSource

ObjStLaser_LinkAngles

ObjStLaser_SetGrowSpeed

ObjStLaser_GrowToFullLength

ObjCrLaser_SetTipDecrement
## Item Object Functions

ObjItem_SetItemID

ObjItem_SetRenderScoreEnable

ObjItem_SetAutoCollectEnable

ObjItem_SetDefinedMovePatternA1

ObjItem_GetInfo
## Player Object Functions

ObjPlayer_AddIntersectionCircleA1

ObjPlayer_AddIntersectionCircleA2

ObjPlayer_ClearIntersection
## Collision Object Functions

ObjCol_IsIntersected

ObjCol_GetListOfIntersectedEnemyID

ObjCol_GetIntersectedCount
# Player Script Functions
## Main Functions

CreatePlayerShotA1

CallSpell

LoadPlayerShotData

ReloadPlayerShotData

GetSpellManageObject
## Spell Object Functions

ObjSpell_Create

ObjSpell_Regist

ObjSpell_SetDamage

ObjSpell_SetEraseShot

ObjSpell_SetIntersectionCircle

ObjSpell_SetIntersectionLine
# Private Script Functions
## Private Script Functions

SetPauseScriptPath

SetEndSceneScriptPath

SetReplaySaveSceneScriptPath

GetTransitionRenderTargetName
## Custom Script Functions

SetShotDeleteEventEnable
## Package Functions

ClosePackage

InitializeStageScene

FinalizeStageScene

StartStageScene

SetStageIndex

SetStageMainScript

SetStagePlayerScript

SetStageReplayFile

GetStageSceneState

GetStageSceneResult

PauseStageScene

TerminateStageScene

GetLoadFreePlayerScriptList

GetFreePlayerScriptCount

GetFreePlayerScriptInfo

LoadReplayList

GetValidReplayIndices

IsValidReplayIndex

GetReplayInfo

SetReplayInfo

SaveReplay
# TODO

CalcBezierQuadPoint

SCREEN_WIDTH

SCREEN_HEIGHT

ObjTrajectory3D_SetComplementCount

ObjTrajectory3D_SetAlphaVariation

ObjTrajectory3D_SetInitialPoint

SetStageTimer

IncrementStageTimer

DecrementStageTimer

GetStageTimer

SetDifficulty

GetDifficulty

SetStage

GetStage

SetRank

GetRank

GetSpellEndState

GetSpellScore

SetSpellScore

SetDebugMode

IsDebugModeEnabled

RNG_SetSeed

RNG_GetSeed

RF

RF2

RDEG

RRAD

RNUM