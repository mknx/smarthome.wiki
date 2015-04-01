### Ziel ###
Nachdimmen von Lampen auf einen bestimmten Wert um das Licht nachts gedimmt einzuschalten.

### Logik ###

#### /usr/local/smarthome/logics/nachdimmen.py ####
```
#!/usr/bin/env python

logger.info("Nachdimmen Logik gestartet")

itemname = trigger['source']
item = sh.return_item(itemname)

if trigger['value'] == True:

    active = False
    has_local = False

    search_id = item.id()+".nachdimmen"
    for child in item.return_children():
         if child.id() == search_id:
                has_local = True

    if has_local:
        if item.nachdimmen:
           logger.info("lokal active")
           active = True
    else:
        if sh.zentral.nachdimmen:
             logger.info("zentral active")
             active = True

    if active:
        item.helligkeit(item.conf['nachdimm_wert'])
    else:
        logger.info("Nachdimmen Logik: nachdimmen weder beim Objekt noch zentral aktiviert")

else:
    logger.info("Nachdimmen Logik: Licht wird ausgeschaltet")
```

Die Logik aktiviert man unter etc/logic.conf mit dem Eintrag von:

#### /usr/local/smarthome/etc/logic.conf ####
```
[nachdimmen]
    filename = nachdimmen.py
    watch_item = *:nachdimm_wert
```

### Items ###