##SQL Item Queries


###Remove item cost from all items

    UPDATE `item_template` SET `buycost` = 0;

###Remove item cost from an item with specific ID

    UPDATE `item_template` SET `buycost` = 0 WHERE `entry` = ID;

###Remove table_Row between 2 IDS

    UPDATE `item_template` SET `Table_Row` WHERE `entry` BETWEEN Entry_Here AND Entry_Here

###Set the required level on an item

    UPDATE `Item_template` SET requiredLevel = required level WHERE `Name` LIKE '%Name on item here%';

###Set minimal and maximal damage on an item

    UPDATE `Item_template` SET dmg_min1 = Min DMG WHERE `Name` LIKE '%Name on item here%';
    UPDATE `Item_template` SET dmg_max1 = Max DMG WHERE `Name` LIKE '%Name on item here%';

###Set Allowable Class to an item

    UPDATE `Item_template` SET AllowableClass = Class id here WHERE `entry` LIKE '%Entry id on item  here%';

###Change a certain part of an name of an item

CONCAT merges strings together
SUBSTRING gets a part of a string, in this case the name of the item (example: the Claymore part)
LENGTH calculates the length of the string. I used it there so you can change the string to take away from the beginning of the name.
So, "Relentless " is erased and "Starter " is placed in it's place for all items with name like "Relentless Gladiator's "..

    UPDATE item_template SET name = CONCAT("Starter ", SUBSTRING(name, LENGTH("Relentless ")+1)) WHERE name like "Relentless Gladiator's %";

###This sql will update your item sets stats by specific set name.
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

###This sql will update your item stats by specific ID.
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

###Change all itemLevel with Name Or ID

    UPDATE `Item_template` SET itemLevel = ItemLevelHere WHERE name LIKE '%%';
    UPDATE `Item_template` SET itemLevel = ItemLevelHere WHERE entry LIKE 'ID';

###Delete Itemset from Name or ID

    UPDATE `Item_template` SET itemSet = 0 WHERE name LIKE '%%';
    UPDATE `Item_template` SET itemSet = 0 WHERE entry LIKE 'ID';

###Copy an existing DisplayID

    SET @myItem = '96000'; /* entry of your item */
    SET @copyItem = 'Hearthstone'; /* name of item to copy */

    SET @myValue = (SELECT displayid FROM item_template WHERE NAME LIKE @copyItem);
    UPDATE item_template
    SET displayid=@myValue
    WHERE entry=@myItem;


###Remove table_Row where the ID is higher than specific ID

    UPDATE `item_template` SET `Table_Row` WHERE `entry` > Entry_Here