# Default configuration

```
{
  "language": "en",
  "database": {
    "hostname": "localhost",
    "database": "minecraft",
    "port": 3306,
    "username": "minecraft",
    "password": "",
    "type": "MYSQL"
  },
  "expiration": {
    "playerToListings": 604800,
    "listingsToMails": 604800,
    "listingsToMailsNotifCommand": [
      "mail send {{playerPseudo}} your item {{quantity}}x{{itemStack}} has expired from listings and its in your mailbox."
    ],
    "mailsToDeleteNotifCommand": [
      "mail send {{playerPseudo}} your item {{quantity}}x{{itemStack}} has expired from mailbox and has been deleted."
    ]
  },
  "sellerItemNotifCommand": [
    "mail send {{playerPseudo}} your item {{quantity}}x{{itemStack}} has been sell for {{price}}."
  ],
  "maxDecimalMoney": 2,
  "maxMoneyToSellItem": 1000000000000,
  "inventoryLoreMaterial": {
    "empty": "GRAY_STAINED_GLASS_PANE",
    "filter": "COMPARATOR"
  },
  "inventoryValidItem": "GREEN_STAINED_GLASS_PANE",
  "inventoryCancelItem": "RED_STAINED_GLASS_PANE"
}
```

# Details about keys / values

<table>
<thead>
  <tr>
    <th>Keys</th>
    <th>Description</th>
    <th width=300>Variables</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>language</td>
    <td>Choose default language for translation - Available now : <b>en</b>, <b>fr</b> - This is used to find file with this format translation-language.json</td>
    <td></td>
  </tr>
  <tr>
    <td>database</td>
    <td>MySQL configuration is required here - type could be <b>MYSQL</b>, <b>MARIADB</b> or <b>SQLITE</b> (in uppercase)</td>
    <td></td>
  </tr>
  <tr>
    <td>expiration > playerToListings</td>
    <td>Expiration time in seconds when player add item in listings</td>
    <td></td>
  </tr>
  <tr>
    <td>expiration > listingsToMails</td>
    <td>Expiration time in seconds set on items for deletion when items is moved (expired) from listings to mails</td>
    <td></td>
  </tr>
  <tr>
    <td>expiration > listingsToMailsNotifCommand</td>
    <td>Commands who are executed when items is moved (expired) from listings to mails</td>
    <td>
     {{playerPseudo}} : Player pseudo
     <br/>{{playerUUID}} : Player UUID
     <br/>{{quantity}} : Item quantity
     <br/>{{itemStack}} : Item type
     <br/>{{price}} : Item unit price
    </td>
  </tr>
  <tr>
    <td>expiration > mailsToDeleteNotifCommand</td>
    <td>Commands who are executed when items is deleted when is expired from mails</td>
    <td>
     {{playerPseudo}} : Player pseudo
     <br/>{{playerUUID}} : Player UUID
     <br/>{{quantity}} : Item quantity
     <br/>{{itemStack}} : Item type
    </td>
  </tr>
  <tr>
    <td>sellerItemNotifCommand</td>
    <td>Commands who are executed when items are selled</td>
    <td>
     {{playerPseudo}} : Seller player pseudo
     <br/>{{playerUUID}} : Seller player UUID
     <br/>{{quantity}} : Item quantity
     <br/>{{itemStack}} : Item type
     <br/>{{price}} : Item price
    </td>
  </tr>
  <tr>
    <td>maxDecimalMoney</td>
    <td>Max decimal allowed in unit price of marketplace add command</td>
    <td></td>
  </tr>
  <tr>
    <td>maxMoneyToSellItem</td>
    <td>Max unit price allowed of marketplace add command</td>
    <td></td>
  </tr>
  <tr>
    <td>inventoryLoreMaterial > empty</td>
    <td>Material used on empty inventory slot - In 1.12.2, you need to use old format like MATERIAL_TYPE:DATA - Example : STAINED_GLASS_PANE:7</td>
    <td></td>
  </tr>
  <tr>
    <td>inventoryLoreMaterial > filter</td>
    <td>Material used on filter inventory slot - In 1.12.2, you need to use old format like MATERIAL_TYPE:DATA</td>
    <td></td>
  </tr>
  <tr>
    <td>inventoryValidItem</td>
    <td>Material used on confirm inventory to validate - In 1.12.2, you need to use old format like MATERIAL_TYPE:DATA</td>
    <td></td>
  </tr>
  <tr>
    <td>inventoryCancelItem</td>
    <td>Material used on confirm inventory to cancel - In 1.12.2, you need to use old format like MATERIAL_TYPE:DATA</td>
    <td></td>
  </tr>
</tbody>
</table>
