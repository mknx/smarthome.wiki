### Ziel ###
Warmwasserbereitung bei Ab-/Anwesenheit auf Aus/Automatik stellen.

### Logik ###
`
#/logics/heizung_abwesend.py
#!/usr/bin/env python
ww_auto_val = 3 #Dieser Wert entspricht dem WW-Betrieb Automatik
ww_off_val = 2  #Dieser Wert entspricht dem WW-Betrieb Aus

# WENN "abwesend" UND WW-Betrieb ist auf "Automatik" DANN setze WW-Betrieb auf "Aus"
if sh.ow.praesenz() == False and sh.ebus.status_ww() == ww_auto_val:
    sh.ebus.status_ww(ww_off_val)

# WENN "anwesend" UND WW-Betrieb ist auf "Aus" DANN setze WW-Betrieb auf "Automatik"    
if sh.ow.praesenz() == True and sh.ebus.status_ww() == ww_off_val:
    sh.ebus.status_ww(ww_auto_val)
`