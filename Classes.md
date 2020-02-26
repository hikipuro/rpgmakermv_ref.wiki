# クラス一覧

(ver.1.6.2)

RPGツクールMVでは次のクラスが定義されています。

## rpg_core.js

|クラス名|Static|継承元|定義箇所|説明|
|-|-|-|-|-|
|[Utils](Classes-Utils)|○||155行目||
|CacheEntry|||313行目||
|CacheMap|||394行目||
|ImageCache|||464行目||
|RequestQueue|||569行目||
|Point||PIXI.Point|612行目||
|Rectangle||PIXI.Rectangle|646行目||
|Bitmap|||704行目||
|Graphics|○||1710行目||
|Input|○||2955行目||
|TouchInput|○||3442行目||
|Sprite||PIXI.Sprite|3937行目||
|Tilemap||PIXI.Container|4515行目||
|ShaderTilemap||Tilemap|5480行目||
|TilingSprite||PIXI.extras.PictureTilingSprite|5898行目||
|ScreenSprite||PIXI.Container|6131行目||
|Window||PIXI.Container|6251行目||
|WindowLayer||PIXI.Container|6938行目||
|Weather||PIXI.Container|7235行目||
|ToneFilter||PIXI.filters.ColorMatrixFilter|7435行目||
|ToneSprite||PIXI.Container|7496行目||
|Stage||PIXI.Container|7601行目||
|WebAudio|||7662行目||
|Html5Audio|||8461行目||
|JsonEx|○||8907行目||
|Decrypter|○||9149行目||
|ResourceHandler|○||9269行目||

## rpg_managers.js

|クラス名|Static|継承元|定義箇所|説明|
|-|-|-|-|-|
|DataManager|○||5行目||
|ConfigManager|○||459行目||
|StorageManager|○||562行目||
|ImageManager|○||784行目||
|AudioManager|○||1095行目||
|SoundManager|○||1516行目||
|TextManager|○||1640行目||
|SceneManager|○||1767行目||
|BattleManager|○||2130行目||
|PluginManager|○||2787行目||

## rpg_objects.js

|クラス名|Static|継承元|定義箇所|説明|
|-|-|-|-|-|
|Game_Temp|||5行目||
|Game_System|||63行目||
|Game_Timer|||278行目||
|Game_Message|||322行目||
|Game_Switches|||510行目||
|Game_Variables|||542行目||
|Game_SelfSwitches|||577行目||
|Game_Screen|||611行目||
|Game_SelfSwitches|||577行目||
|Game_Picture|||928行目||
|Game_Item|||1099行目||
|Game_Action|||1183行目||
|Game_ActionResult|||1980行目||
|Game_BattlerBase|||2085行目||
|Game_Battler|||2844行目||
|Game_Actor|||3387行目||
|Game_Enemy|||4281行目||
|Game_Actors|||4571行目||
|Game_Unit|||4594行目||
|Game_Party|||4741行目||
|Game_Troop|||5194行目||
|Game_Map|||5397行目||
|Game_CommonEvent|||6191行目||
|Game_CharacterBase|||6238行目||
|Game_Character||Game_CharacterBase|6829行目||
|Game_Player||Game_Character|7389行目||
|Game_Follower||Game_Character|8010行目||
|Game_Followers|||8068行目||
|Game_Vehicle||Game_Character|8189行目||
|Game_Event||Game_Character|8423行目||
|Game_Interpreter|||8762行目||

## rpg_scenes.js

|クラス名|Static|継承元|定義箇所|説明|
|-|-|-|-|-|
|Scene_Base||Stage|7行目||
|Scene_Boot||Scene_Base|331行目||
|Scene_Title||Scene_Base|419行目||
|Scene_Map||Scene_Base|532行目||
|Scene_MenuBase||Scene_Base|893行目||
|Scene_Menu||Scene_MenuBase|954行目||
|Scene_ItemBase||Scene_MenuBase|1083行目||
|Scene_Item||Scene_ItemBase|1214行目||
|Scene_Skill||Scene_ItemBase|1295行目||
|Scene_Equip||Scene_MenuBase|1400行目||
|Scene_Status||Scene_MenuBase|1531行目||
|Scene_Options||Scene_MenuBase|1572行目||
|Scene_File||Scene_MenuBase|1604行目||
|Scene_Save||Scene_File|1676行目||
|Scene_Load||Scene_File|1725行目||
|Scene_GameEnd||Scene_MenuBase|1790行目||
|Scene_Shop||Scene_MenuBase|1833行目||
|Scene_Name||Scene_MenuBase|2095行目||
|Scene_Debug||Scene_MenuBase|2144行目||
|Scene_Battle||Scene_Base|2222行目||
|Scene_Gameover||Scene_Base|2627行目||

## rpg_sprites.js

|クラス名|Static|継承元|定義箇所|説明|
|-|-|-|-|-|
|Sprite_Base||Sprite|5行目||
|Sprite_Button||Sprite|70行目||
|Sprite_Character||Sprite_Base|179行目||
|Sprite_Battler||Sprite_Base|447行目||
|Sprite_Actor||Sprite_Battler|637行目||
|Sprite_Enemy||Sprite_Battler|911行目||
|Sprite_Animation||Sprite|1169行目||
|Sprite_Damage||Sprite|1478行目||
|Sprite_StateIcon||Sprite|1598行目||
|Sprite_StateOverlay||Sprite_Base|1676行目||
|Sprite_Weapon||Sprite_Base|1746行目||
|Sprite_Balloon||Sprite_Base|1827行目||
|Sprite_Picture||Sprite|1898行目||
|Sprite_Timer||Sprite|1993行目||
|Sprite_Destination||Sprite|2054行目||
|Spriteset_Base||Sprite|2111行目||
|Spriteset_Map||Spriteset_Base|2248行目||
|Spriteset_Battle||Spriteset_Base|2419行目||

## rpg_windows.js

|クラス名|Static|継承元|定義箇所|説明|
|-|-|-|-|-|
||||行目||