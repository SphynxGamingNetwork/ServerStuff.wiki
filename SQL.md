##SQL Useful Queries:

Play sound on quest accept

    SET @Sound :=1234;  -- Replace with desired sound ID you wish you play.
    SET @Start :=5555; -- Replace with Unique ID for end Script, set this to whatever you want.
    SET @Quest :=25; -- Replace with Quest ID wished to link sound to.
    INSERT INTO `quest_start_scripts` VALUES (@Start, 1, 16, @Sound, 1, 0, 0, 0, 0, 0);
    UPDATE `quest_template` SET startscript=@Start WHERE id=@Quest;    

Remove the "Level 80" Mail

    DELETE FROM `achievement_reward` WHERE `entry` = "13";

Remove all spellcosts in trainers and remove all itemcosts in vendors.

    UPDATE `npc_trainer` SET `spellcost` = 0
    UPDATE `item_template` SET `buycost` = 0

Disable a spell in a certain zone

    SET @entry :=1234;  -- Replace with the Spell ID.
    SET @params_1 :=5555; -- Replace with the Zone ID.
    SET @comment :=Spell Disable; -- Replace with any comment.
    INSERT INTO `disables` VALUES (3, @entry, 49, 0, @params_1, @comment);

Set starting zone for all races/classes

    SET @map :=1234;  -- Replace with the Map ID.
    SET @zone :=1234; -- Replace with the Zone ID.
    SET @position_x :=1234; -- Replace with Position_x.
    SET @position_y :=1234;  -- Replace with the Position_y.
    SET @position_z :=1234; -- Replace with the Position_z.
    SET @orientation :=1234; -- Replace with Orientation.
    UPDATE `playercreateinfo` SET map=@map AND zone=@zone AND position_x=@position_x AND position_y=@position_y AND     position_z=@position_z AND orientation=@orientation WHERE race>=1 AND race<=11;

Set the required level on an item

    UPDATE `Item_template` SET requiredLevel = required level WHERE `Name` LIKE '%Name on item here%';

Set minimal and maximal damage on an item

    UPDATE `Item_template` SET dmg_min1 = Min DMG WHERE `Name` LIKE '%Name on item here%';
    UPDATE `Item_template` SET dmg_max1 = Max DMG WHERE `Name` LIKE '%Name on item here%';

Set Allowable Class to an item

    UPDATE `Item_template` SET AllowableClass = Class id here WHERE `entry` LIKE '%Entry id on item  here%';

Change a certain part of an name of an item

CONCAT merges strings together
SUBSTRING gets a part of a string, in this case the name of the item (example: the Claymore part)
LENGTH calculates the length of the string. I used it there so you can change the string to take away from the beginning of the name.
So, "Relentless " is erased and "Starter " is placed in it's place for all items with name like "Relentless Gladiator's "..

    UPDATE item_template SET name = CONCAT("Starter ", SUBSTRING(name, LENGTH("Relentless ")+1)) WHERE name like "Relentless Gladiator's %";

This sql will update your item sets stats by specific set name.
So if you want all wrathful items updated 15% stats more this is how, but if you want some other Set just replace wrathful.
and if u want more % just change number 1.15 if 25% = 1.25 etc

    UPDATE `Item_template` SET stat_value1 = (stat_value1 * 1.15) WHERE `Name` LIKE '%Wrathful%';
    UPDATE `Item_template` SET stat_value2 = (stat_value2 * 1.15) WHERE `Name` LIKE '%Wrathful%';
    UPDATE `Item_template` SET stat_value3 = (stat_value3 * 1.15) WHERE `Name` LIKE '%Wrathful%';
    UPDATE `Item_template` SET stat_value4 = (stat_value4 * 1.15) WHERE `Name` LIKE '%Wrathful%';
    UPDATE `Item_template` SET stat_value5 = (stat_value5 * 1.15) WHERE `Name` LIKE '%Wrathful%';
    UPDATE `Item_template` SET stat_value6 = (stat_value6 * 1.15) WHERE `Name` LIKE '%Wrathful%';
    UPDATE `Item_template` SET stat_value7 = (stat_value7 * 1.15) WHERE `Name` LIKE '%Wrathful%';
    UPDATE `Item_template` SET stat_value8 = (stat_value8 * 1.15) WHERE `Name` LIKE '%Wrathful%';
    UPDATE `Item_template` SET stat_value9 = (stat_value9 * 1.15) WHERE `Name` LIKE '%Wrathful%';
    UPDATE `Item_template` SET stat_value10 = (stat_value10 * 1.15) WHERE `Name` LIKE '%Wrathful%';

This sql will update your item sets stats by specific ID.
So if you want all items of Id (ID) updated 15% stats more this is how, but if you want some other Set just replace wrathful.
and if u want more % just change number 1.15 if 25% = 1.25 etc

    UPDATE `Item_template` SET stat_value1 = (stat_value1 * 1.15) WHERE entry LIKE 'ID';
    UPDATE `Item_template` SET stat_value2 = (stat_value2 * 1.15) WHERE entry LIKE 'ID';
    UPDATE `Item_template` SET stat_value3 = (stat_value3 * 1.15) WHERE entry LIKE 'ID';
    UPDATE `Item_template` SET stat_value4 = (stat_value4 * 1.15) WHERE entry LIKE 'ID';
    UPDATE `Item_template` SET stat_value5 = (stat_value5 * 1.15) WHERE entry LIKE 'ID';
    UPDATE `Item_template` SET stat_value6 = (stat_value6 * 1.15) WHERE entry LIKE 'ID';
    UPDATE `Item_template` SET stat_value7 = (stat_value7 * 1.15) WHERE entry LIKE 'ID';
    UPDATE `Item_template` SET stat_value8 = (stat_value8 * 1.15) WHERE entry LIKE 'ID';
    UPDATE `Item_template` SET stat_value9 = (stat_value9 * 1.15) WHERE entry LIKE 'ID';
    UPDATE `Item_template` SET stat_value10 = (stat_value10 * 1.15) WHERE entry LIKE 'ID';

