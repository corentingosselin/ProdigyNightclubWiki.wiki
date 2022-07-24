Thanks to event feature, you can schedule your own events inside a nightclub !

![](https://i.imgur.com/WKnxysF.png)

# Let's create your first event

`/pnc event create <nightclub> <eventName> <displayNameEvent> <startDate:dd/MM/yyyy> <startTime:HH:mm:ss> <endDate:dd/MM/yyyy> <endTime:HH:mm:ss> <ticketPrice> <ticketAmount; -1 = unlimited>` 

example if you are outside the nightclub:  
`pnc event create mynightclub test &6Test 05/05/2021 20:00:00 05/05/2021 21:00:00 1000 100`

example if you are inside the nightclub:   
`pnc event create test &6Test 05/05/2021 20:00:00 05/05/2021 21:00:00 1000 100`.  


If you no longer like your event you can use: `/pnc event cancel <eventName>`.  

Want to change the event displayname ?   
`/pnc event setdisplayname <event> <newName>`. 

# Now let's manage our ticket office

You can view all player tickets inside a menu with: `/pnc tickets <event>`

You can update the ticket price with: `/pnc ticket setprice <event> <price>`

You can update the amount of ticket with `/pnc ticket setamount <event> <amount>`

You can close the ticket office, so player can't buy ticket: `/pnc ticket close <event>`

Same for opening, with notify param: `/pnc ticket close <event> <notify(true/false)>`
You can just use: `/pnc ticket close <event>`
Notify is set to false by default, it broadcast a message to notify players. 

You can enable multiple purchase with: `/pnc ticket multiplepurchase <event> <allowed>`
This way, player can buy multiple tickets, this command also enable the dealing mode. 

You can enable dealing mode with: `/pnc ticket dealing <event>`
This way, player can sell their own tickets, only 1 ticket if multi purchase is disabled. 


# Other useful commands

Remove 1 ticket to player: `/pnc ticket remove <event> <offline/online playerName>`

Remove all tickets to player: `/pnc ticket clear <event> <offline/online playerName>`

Give 1 ticket to player: `/pnc ticket give <event> <offline/online playerName>`

Display ticket amount of player: `/pnc ticket info <event> <offline/online playerName>`

Display owned tickets inside a menu of player: `/pnc tickets player <offline/online playerName>`

# Configuration

All events create can be found inside `events.yml`

```
myevent:
  nightclub: pnc
  displayName: §6MyEvent
  startDate: 2021-05-05T20:00
  endDate: 2021-05-05T21:00
  ticketOffice:
    opened: true
    multiplePurchaseAllowed: false
    dealingAllowed: false
    ticketPrice: 1000
    ticketAmount: 100
    ticketSold:
    - 8b38bba6-0f1e-4e2b-ab0e-15911c851261
```
