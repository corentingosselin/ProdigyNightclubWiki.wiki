This section is dedicated for users. 

# Purchase your first ticket

![](https://i.imgur.com/wzVeeJk.png)

`/ticket purchase`

> This command opens a menu to allow user to purchase tickets.  
  This menu show a list of available events.  
  The selected event open another with official tickets or/and unofficial tickets.

# Want to sell a ticket ?

`/ticket sell <eventName> <price> <duration of sale on minute>`. 

> Sell 1 or all your tickets (if multiple purchase allowed `/pnc ticket multiplepurchase <eventName> <allow>`). 
  This command works only if you enable the dealing mode with `/pnc ticket dealing <eventName> <allow>`. 

# Want to buy a ticket from dealer ?  

`/ticket purchase`

`/ticket buy <eventName> <offline/online player>`

# Want to see your tickets ?

![](https://i.imgur.com/LGTKrPF.png)

`/ticket view` 

> This opens a menu with all of your tickets

# Permissions:

```
pnc.ticket.buy
pnc.ticket.sell
pnc.ticket.purchase
pnc.ticket.view
```


# Need to change the ticket command ?

Check `config.yml` and section `ticket_command` 



