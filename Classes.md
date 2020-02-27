# クラス一覧

(ver.1.6.2)

RPGツクールMVでは次のクラスが定義されています。

## rpg_core.js

|クラス名|Static|継承元|定義箇所|説明|
|-|-|-|-|-|
|[Utils](Classes-Utils)|○||155行目||
|[CacheEntry](Classes-CacheEntry)|||313行目||
|[CacheMap](Classes-CacheMap)|||394行目||
|[ImageCache](Classes-ImageCache)|||464行目||
|[RequestQueue](Classes-RequestQueue)|||569行目||
|[Point](Classes-Point)||[PIXI.Point](Classes-PIXI.Point)|612行目||
|[Rectangle](Classes-Rectangle)||[PIXI.Rectangle](Classes-PIXI.Rectangle)|646行目||
|[Bitmap](Classes-Bitmap)|||704行目||
|[Graphics](Classes-Graphics)|○||1710行目||
|[Input](Classes-Input)|○||2955行目||
|[TouchInput](Classes-TouchInput)|○||3442行目||
|[Sprite](Classes-Sprite)||[PIXI.Sprite](Classes-PIXI.Sprite)|3937行目||
|[Tilemap](Classes-Tilemap)||[PIXI.Container](Classes-PIXI.Container)|4515行目||
|[ShaderTilemap](Classes-ShaderTilemap)||[Tilemap](Classes-Tilemap)|5480行目||
|[TilingSprite](Classes-TilingSprite)||[PIXI.extras.PictureTilingSprite](Classes-PIXI.extras.PictureTilingSprite)|5898行目||
|[ScreenSprite](Classes-ScreenSprite)||[PIXI.Container](Classes-PIXI.Container)|6131行目||
|[Window](Classes-Window)||[PIXI.Container](Classes-PIXI.Container)|6251行目||
|[WindowLayer](Classes-WindowLayer)||[PIXI.Container](Classes-PIXI.Container)|6938行目||
|[Weather](Classes-Weather)||[PIXI.Container](Classes-PIXI.Container)|7235行目||
|[ToneFilter](Classes-ToneFilter)||[PIXI.filters.ColorMatrixFilter](Classes-PIXI.filters.ColorMatrixFilter)|7435行目||
|[ToneSprite](Classes-ToneSprite)||[PIXI.Container](Classes-PIXI.Container)|7496行目||
|[Stage](Classes-Stage)||[PIXI.Container](Classes-PIXI.Container)|7601行目||
|[WebAudio](Classes-WebAudio)|||7662行目||
|[Html5Audio](Classes-Html5Audio)|||8461行目||
|[JsonEx](Classes-JsonEx)|○||8907行目||
|[Decrypter](Classes-Decrypter)|○||9149行目||
|[ResourceHandler](Classes-ResourceHandler)|○||9269行目||

## rpg_managers.js

|クラス名|Static|継承元|定義箇所|説明|
|-|-|-|-|-|
|[DataManager](Classes-DataManager)|○||5行目||
|[ConfigManager](Classes-ConfigManager)|○||459行目||
|[StorageManager](Classes-StorageManager)|○||562行目||
|[ImageManager](Classes-ImageManager)|○||784行目||
|[AudioManager](Classes-AudioManager)|○||1095行目||
|[SoundManager](Classes-SoundManager)|○||1516行目||
|[TextManager](Classes-TextManager)|○||1640行目||
|[SceneManager](Classes-SceneManager)|○||1767行目||
|[BattleManager](Classes-BattleManager)|○||2130行目||
|[PluginManager](Classes-PluginManager)|○||2787行目||

## rpg_objects.js

|クラス名|Static|継承元|定義箇所|説明|
|-|-|-|-|-|
|[Game_Temp](Classes-Game_Temp)|||5行目||
|[Game_System](Classes-Game_System)|||63行目||
|[Game_Timer](Classes-Game_Timer)|||278行目||
|[Game_Message](Classes-Game_Message)|||322行目||
|[Game_Switches](Classes-Game_Switches)|||510行目||
|[Game_Variables](Classes-Game_Variables)|||542行目||
|[Game_SelfSwitches](Classes-Game_SelfSwitches)|||577行目||
|[Game_Screen](Classes-Game_Screen)|||611行目||
|[Game_Picture](Classes-Game_Picture)|||928行目||
|[Game_Item](Classes-Game_Item)|||1099行目||
|[Game_Action](Classes-Game_Action)|||1183行目||
|[Game_ActionResult](Classes-Game_ActionResult)|||1980行目||
|[Game_BattlerBase](Classes-Game_BattlerBase)|||2085行目||
|[Game_Battler](Classes-Game_Battler)||[Game_BattlerBase](Classes-Game_BattlerBase)|2844行目||
|[Game_Actor](Classes-Game_Actor)||[Game_Battler](Classes-Game_Battler)|3387行目||
|[Game_Enemy](Classes-Game_Enemy)||[Game_Battler](Classes-Game_Battler)|4281行目||
|[Game_Actors](Classes-Game_Actors)|||4571行目||
|[Game_Unit](Classes-Game_Unit)|||4594行目||
|[Game_Party](Classes-Game_Party)||[Game_Unit](Classes-Game_Unit)|4741行目||
|[Game_Troop](Classes-Game_Troop)||[Game_Unit](Classes-Game_Unit)|5194行目||
|[Game_Map](Classes-Game_Map)|||5397行目||
|[Game_CommonEvent](Classes-Game_CommonEvent)|||6191行目||
|[Game_CharacterBase](Classes-Game_CharacterBase)|||6238行目||
|[Game_Character](Classes-Game_Character)||[Game_CharacterBase](Classes-Game_CharacterBase)|6829行目||
|[Game_Player](Classes-Game_Player)||[Game_Character](Classes-Game_Character)|7389行目||
|[Game_Follower](Classes-Game_Follower)||[Game_Character](Classes-Game_Character)|8010行目||
|[Game_Followers](Classes-Game_Followers)|||8068行目||
|[Game_Vehicle](Classes-Game_Vehicle)||[Game_Character](Classes-Game_Character)|8189行目||
|[Game_Event](Classes-Game_Event)||[Game_Character](Classes-Game_Character)|8423行目||
|[Game_Interpreter](Classes-Game_Interpreter)|||8762行目||

## rpg_scenes.js

|クラス名|Static|継承元|定義箇所|説明|
|-|-|-|-|-|
|[Scene_Base](Classes-Scene_Base)||[Stage](Classes-Stage)|7行目||
|[Scene_Boot](Classes-Scene_Boot)||[Scene_Base](Classes-Scene_Base)|331行目||
|[Scene_Title](Classes-Scene_Title)||[Scene_Base](Classes-Scene_Base)|419行目||
|[Scene_Map](Classes-Scene_Map)||[Scene_Base](Classes-Scene_Base)|532行目||
|[Scene_MenuBase](Classes-Scene_MenuBase)||[Scene_Base](Classes-Scene_Base)|893行目||
|[Scene_Menu](Classes-Scene_Menu)||[Scene_MenuBase](Classes-Scene_MenuBase)|954行目||
|[Scene_ItemBase](Classes-Scene_ItemBase)||[Scene_MenuBase](Classes-Scene_MenuBase)|1083行目||
|[Scene_Item](Classes-Scene_Item)||[Scene_ItemBase](Classes-Scene_ItemBase)|1214行目||
|[Scene_Skill](Classes-Scene_Skill)||[Scene_ItemBase](Classes-Scene_ItemBase)|1295行目||
|[Scene_Equip](Classes-Scene_Equip)||[Scene_MenuBase](Classes-Scene_MenuBase)|1400行目||
|[Scene_Status](Classes-Scene_Status)||[Scene_MenuBase](Classes-Scene_MenuBase)|1531行目||
|[Scene_Options](Classes-Scene_Options)||[Scene_MenuBase](Classes-Scene_MenuBase)|1572行目||
|[Scene_File](Classes-Scene_File)||[Scene_MenuBase](Classes-Scene_MenuBase)|1604行目||
|[Scene_Save](Classes-Scene_Save)||[Scene_File](Classes-Scene_File)|1676行目||
|[Scene_Load](Classes-Scene_Load)||[Scene_File](Classes-Scene_File)|1725行目||
|[Scene_GameEnd](Classes-Scene_GameEnd)||[Scene_MenuBase](Classes-Scene_MenuBase)|1790行目||
|[Scene_Shop](Classes-Scene_Shop)||[Scene_MenuBase](Classes-Scene_MenuBase)|1833行目||
|[Scene_Name](Classes-Scene_Name)||[Scene_MenuBase](Classes-Scene_MenuBase)|2095行目||
|[Scene_Debug](Classes-Scene_Debug)||[Scene_MenuBase](Classes-Scene_MenuBase)|2144行目||
|[Scene_Battle](Classes-Scene_Battle)||[Scene_Base](Classes-Scene_Base)|2222行目||
|[Scene_Gameover](Classes-Scene_Gameover)||[Scene_Base](Classes-Scene_Base)|2627行目||

## rpg_sprites.js

|クラス名|Static|継承元|定義箇所|説明|
|-|-|-|-|-|
|[Sprite_Base](Classes-Sprite_Base)||[Sprite](Classes-Sprite)|5行目||
|[Sprite_Button](Classes-Sprite_Button)||[Sprite](Classes-Sprite)|70行目||
|[Sprite_Character](Classes-Sprite_Character)||[Sprite_Base](Classes-Sprite_Base)|179行目||
|[Sprite_Battler](Classes-Sprite_Battler)||[Sprite_Base](Classes-Sprite_Base)|447行目||
|[Sprite_Actor](Classes-Sprite_Actor)||[Sprite_Battler](Classes-Sprite_Battler)|637行目||
|[Sprite_Enemy](Classes-Sprite_Enemy)||[Sprite_Battler](Classes-Sprite_Battler)|911行目||
|[Sprite_Animation](Classes-Sprite_Animation)||[Sprite](Classes-Sprite)|1169行目||
|[Sprite_Damage](Classes-Sprite_Damage)||[Sprite](Classes-Sprite)|1478行目||
|[Sprite_StateIcon](Classes-Sprite_StateIcon)||[Sprite](Classes-Sprite)|1598行目||
|[Sprite_StateOverlay](Classes-Sprite_StateOverlay)||[Sprite_Base](Classes-Sprite_Base)|1676行目||
|[Sprite_Weapon](Classes-Sprite_Weapon)||[Sprite_Base](Classes-Sprite_Base)|1746行目||
|[Sprite_Balloon](Classes-Sprite_Balloon)||[Sprite_Base](Classes-Sprite_Base)|1827行目||
|[Sprite_Picture](Classes-Sprite_Picture)||[Sprite](Classes-Sprite)|1898行目||
|[Sprite_Timer](Classes-Sprite_Timer)||[Sprite](Classes-Sprite)|1993行目||
|[Sprite_Destination](Classes-Sprite_Destination)||[Sprite](Classes-Sprite)|2054行目||
|[Spriteset_Base](Classes-Spriteset_Base)||[Sprite](Classes-Sprite)|2111行目||
|[Spriteset_Map](Classes-Spriteset_Map)||[Spriteset_Base](Classes-Spriteset_Base)|2248行目||
|[Spriteset_Battle](Classes-Spriteset_Battle)||[Spriteset_Base](Classes-Spriteset_Base)|2419行目||

## rpg_windows.js

|クラス名|Static|継承元|定義箇所|説明|
|-|-|-|-|-|
|[Window_Base](Classes-Window_Base)||[Window](Classes-Window)|5行目||
|[Window_Selectable](Classes-Window_Selectable)||[Window_Base](Classes-Window_Base)|711行目||
|[Window_Command](Classes-Window_Command)||[Window_Selectable](Classes-Window_Selectable)|1287行目||
|[Window_HorzCommand](Classes-Window_HorzCommand)||[Window_Command](Classes-Window_Command)|1441行目||
|[Window_Help](Classes-Window_Help)||[Window_Base](Classes-Window_Base)|1469行目||
|[Window_Gold](Classes-Window_Gold)||[Window_Base](Classes-Window_Base)|1508行目||
|[Window_MenuCommand](Classes-Window_MenuCommand)||[Window_Command](Classes-Window_Command)|1555行目||
|[Window_MenuStatus](Classes-Window_MenuStatus)||[Window_Selectable](Classes-Window_Selectable)|1690行目||
|[Window_MenuActor](Classes-Window_MenuActor)||[Window_MenuStatus](Classes-Window_MenuStatus)|1808行目||
|[Window_ItemCategory](Classes-Window_ItemCategory)||[Window_HorzCommand](Classes-Window_HorzCommand)|1857行目||
|[Window_ItemList](Classes-Window_ItemList)||[Window_Selectable](Classes-Window_Selectable)|1899行目||
|[Window_SkillType](Classes-Window_SkillType)||[Window_Command](Classes-Window_Command)|2017行目||
|[Window_SkillStatus](Classes-Window_SkillStatus)||[Window_Base](Classes-Window_Base)|2083行目||
|[Window_SkillList](Classes-Window_SkillList)||[Window_Selectable](Classes-Window_Selectable)|2119行目||
|[Window_EquipStatus](Classes-Window_EquipStatus)||[Window_Base](Classes-Window_Base)|2240行目||
|[Window_EquipCommand](Classes-Window_EquipCommand)||[Window_HorzCommand](Classes-Window_HorzCommand)|2330行目||
|[Window_EquipSlot](Classes-Window_EquipSlot)||[Window_Selectable](Classes-Window_Selectable)|2361行目||
|[Window_EquipItem](Classes-Window_EquipItem)||[Window_ItemList](Classes-Window_ItemList)|2442行目||
|[Window_Status](Classes-Window_Status)||[Window_Selectable](Classes-Window_Selectable)|2510行目||
|[Window_Options](Classes-Window_Options)||[Window_Command](Classes-Window_Command)|2638行目||
|[Window_SavefileList](Classes-Window_SavefileList)||[Window_Selectable](Classes-Window_Selectable)|2784行目||
|[Window_ShopCommand](Classes-Window_ShopCommand)||[Window_HorzCommand](Classes-Window_HorzCommand)|2879行目||
|[Window_ShopBuy](Classes-Window_ShopBuy)||[Window_Selectable](Classes-Window_Selectable)|2911行目||
|[Window_ShopSell](Classes-Window_ShopSell)||[Window_ItemList](Classes-Window_ItemList)|3015行目||
|[Window_ShopNumber](Classes-Window_ShopNumber)||[Window_Selectable](Classes-Window_Selectable)|3035行目||
|[Window_ShopStatus](Classes-Window_ShopStatus)||[Window_Base](Classes-Window_Base)|3260行目||
|[Window_NameEdit](Classes-Window_NameEdit)||[Window_Base](Classes-Window_Base)|3413行目||
|[Window_NameInput](Classes-Window_NameInput)||[Window_Selectable](Classes-Window_Selectable)|3546行目||
|[Window_ChoiceList](Classes-Window_ChoiceList)||[Window_Command](Classes-Window_Command)|3813行目||
|[Window_NumberInput](Classes-Window_NumberInput)||[Window_Selectable](Classes-Window_Selectable)|3947行目||
|[Window_EventItem](Classes-Window_EventItem)||[Window_ItemList](Classes-Window_ItemList)|4163行目||
|[Window_Message](Classes-Window_Message)||[Window_Base](Classes-Window_Base)|4233行目||
|[Window_ScrollText](Classes-Window_ScrollText)||[Window_Base](Classes-Window_Base)|4563行目||
|[Window_MapName](Classes-Window_MapName)||[Window_Base](Classes-Window_Base)|4652行目||
|[Window_BattleLog](Classes-Window_BattleLog)||[Window_Selectable](Classes-Window_Selectable)|4725行目||
|[Window_PartyCommand](Classes-Window_PartyCommand)||[Window_Command](Classes-Window_Command)|5314行目||
|[Window_ActorCommand](Classes-Window_ActorCommand)||[Window_Command](Classes-Window_Command)|5355行目||
|[Window_BattleStatus](Classes-Window_BattleStatus)||[Window_Selectable](Classes-Window_Selectable)|5450行目||
|[Window_BattleActor](Classes-Window_BattleActor)||[Window_BattleStatus](Classes-Window_BattleStatus)|5540行目||
|[Window_BattleEnemy](Classes-Window_BattleEnemy)||[Window_Selectable](Classes-Window_Selectable)|5579行目||
|[Window_BattleSkill](Classes-Window_BattleSkill)||[Window_SkillList](Classes-Window_SkillList)|5657行目||
|[Window_BattleItem](Classes-Window_BattleItem)||[Window_ItemList](Classes-Window_ItemList)|5685行目||
|[Window_TitleCommand](Classes-Window_TitleCommand)||[Window_Command](Classes-Window_Command)|5717行目||
|[Window_GameEnd](Classes-Window_GameEnd)||[Window_Command](Classes-Window_Command)|5774行目||
|[Window_DebugRange](Classes-Window_DebugRange)||[Window_Selectable](Classes-Window_Selectable)|5807行目||
|[Window_DebugEdit](Classes-Window_DebugEdit)||[Window_Selectable](Classes-Window_Selectable)|5903行目||
