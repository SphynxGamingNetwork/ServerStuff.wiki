##SQL Item Queries


###Remove item cost from all items

    UPDATE `item_template` SET `buycost` = 0;

###Remove item cost from an item with specific ID

    UPDATE `item_template` SET `buycost` = 0 WHERE `entry` = ID;

###Remove table_Row between 2 IDS

    UPDATE `item_template` SET `Table_Row` WHERE `entry` BETWEEN Entry_Here AND Entry_Here

###Remove table_Row where the ID is higher than specific ID

    UPDATE `item_template` SET `Table_Row` WHERE `entry` > Entry_Here