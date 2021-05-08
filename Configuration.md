# Default configuration

```
{
  "language": "en",
  "database": {
    "hostname": "localhost",
    "database": "minecraft",
    "port": 3306,
    "username": "minecraft",
    "password": ""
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
    <th width=400>Description</th>
    <th>Variables</th>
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
    <td>MySQL is required here</td>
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
     <br/>{{quantity}} : Item quantity who expired
     <br/>{{itemStack}} : Item type who expired
    </td>
  </tr>
</tbody>
</table>
