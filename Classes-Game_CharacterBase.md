# Game_CharacterBase クラス

[[クラス一覧](Classes) / [rpg_objects.js](Classes#rpg_objectsjs)]

(ver.1.6.2)

[Game_Character](Classes-Game_Character) の親クラス。すべてのキャラクタに共通の座標と画像等の基本情報を扱う

定義場所: [rpg_objects.js](Classes#rpg_objectsjs)

**関連項目**
- [Game_Character](Classes-Game_Character)

## メソッド

|名前|説明|
|-|-|
|[initialize](#initialize)||
|[initMembers](#initMembers)||
|[pos](#pos)||
|[posNt](#posNt)||
|[moveSpeed](#moveSpeed)||
|[setMoveSpeed](#setMoveSpeed)||
|[moveFrequency](#moveFrequency)||
|[setMoveFrequency](#setMoveFrequency)||
|[opacity](#opacity)||
|[setOpacity](#setOpacity)||
|[blendMode](#blendMode)||
|[setBlendMode](#setBlendMode)||
|[isNormalPriority](#isNormalPriority)||
|[setPriorityType](#setPriorityType)||
|[isMoving](#isMoving)||
|[isJumping](#isJumping)||
|[jumpHeight](#jumpHeight)||
|[isStopping](#isStopping)||
|[checkStop](#checkStop)||
|[resetStopCount](#resetStopCount)||
|[realMoveSpeed](#realMoveSpeed)||
|[distancePerFrame](#distancePerFrame)||
|[isDashing](#isDashing)||
|[isDebugThrough](#isDebugThrough)||
|[straighten](#straighten)||
|[reverseDir](#reverseDir)||
|[canPass](#canPass)||
|[canPassDiagonally](#canPassDiagonally)||
|[isMapPassable](#isMapPassable)||
|[isCollidedWithCharacters](#isCollidedWithCharacters)||
|[isCollidedWithEvents](#isCollidedWithEvents)||
|[isCollidedWithVehicles](#isCollidedWithVehicles)||
|[setPosition](#setPosition)||
|[copyPosition](#copyPosition)||
|[locate](#locate)||
|[direction](#direction)||
|[setDirection](#setDirection)||
|[isTile](#isTile)||
|[isObjectCharacter](#isObjectCharacter)||
|[shiftY](#shiftY)||
|[scrolledX](#scrolledX)||
|[scrolledY](#scrolledY)||
|[screenX](#screenX)||
|[screenY](#screenY)||
|[screenZ](#screenZ)||
|[isNearTheScreen](#isNearTheScreen)||
|[update](#update)||
|[updateStop](#updateStop)||
|[updateJump](#updateJump)||
|[updateMove](#updateMove)||
|[updateAnimation](#updateAnimation)||
|[animationWait](#animationWait)||
|[updateAnimationCount](#updateAnimationCount)||
|[updatePattern](#updatePattern)||
|[maxPattern](#maxPattern)||
|[pattern](#pattern)||
|[setPattern](#setPattern)||
|[isOriginalPattern](#isOriginalPattern)||
|[resetPattern](#resetPattern)||
|[refreshBushDepth](#refreshBushDepth)||
|[isOnLadder](#isOnLadder)||
|[isOnBush](#isOnBush)||
|[terrainTag](#terrainTag)||
|[regionId](#regionId)||
|[increaseSteps](#increaseSteps)||
|[tileId](#tileId)||
|[characterName](#characterName)||
|[characterIndex](#characterIndex)||
|[setImage](#setImage)||
|[setTileImage](#setTileImage)||
|[checkEventTriggerTouchFront](#checkEventTriggerTouchFront)||
|[checkEventTriggerTouch](#checkEventTriggerTouch)||
|[isMovementSucceeded](#isMovementSucceeded)||
|[setMovementSuccess](#setMovementSuccess)||
|[moveStraight](#moveStraight)||
|[moveDiagonally](#moveDiagonally)||
|[jump](#jump)||
|[hasWalkAnime](#hasWalkAnime)||
|[setWalkAnime](#setWalkAnime)||
|[hasStepAnime](#hasStepAnime)||
|[setStepAnime](#setStepAnime)||
|[isDirectionFixed](#isDirectionFixed)||
|[setDirectionFix](#setDirectionFix)||
|[isThrough](#isThrough)||
|[setThrough](#setThrough)||
|[isTransparent](#isTransparent)||
|[bushDepth](#bushDepth)||
|[setTransparent](#setTransparent)||
|[requestAnimation](#requestAnimation)||
|[requestBalloon](#requestBalloon)||
|[animationId](#animationId)||
|[balloonId](#balloonId)||
|[startAnimation](#startAnimation)||
|[startBalloon](#startBalloon)||
|[isAnimationPlaying](#isAnimationPlaying)||
|[isBalloonPlaying](#isBalloonPlaying)||
|[endAnimation](#endAnimation)||
|[endBalloon](#endBalloon)||
