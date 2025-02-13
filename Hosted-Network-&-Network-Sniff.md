# Wireshark paruošimas
1. Sudiegiam **WinPcap** (WinPcap_4_1_3.exe, su Npcap nepavyksta)
2. Sudiegiam **Wireshark** (Wireshark-win64-3.2.3.exe, diegiant nuimam varnelę ar sudiegti Npcap)

# Hosted Network įjungimas/išjungimas
1. CMD paleidžiam administratoriaus teisėmis

2. Patikrinam ar tinklo adapteris palaiko **Hosted Network** funkcionalumą:
```
> netsh wlan show drivers
```
Jei matosi "**Hosted network supported: Yes**" tai reiškia, kad palaiko:  
![](https://raw.githubusercontent.com/blahlt/notes/master/hostednetwork/img/support-yes.png)  
Jei matosi "**Hosted network supported: No**" tai reiškia, kad nepalaiko:  
![](https://raw.githubusercontent.com/blahlt/notes/master/hostednetwork/img/support-no.png)  

3. Sukonfigūruojam:
```
> netsh wlan set hostednetwork mode=allow ssid=JUSU_SSID key=JUSU_SLAPTAZODIS
```
![](https://raw.githubusercontent.com/blahlt/notes/master/hostednetwork/img/set.png)

4. Startuojam:
```
> netsh wlan start hostednetwork
```
![](https://raw.githubusercontent.com/blahlt/notes/master/hostednetwork/img/start.png)

5. Ant adapterio, kuris turi internetą **Sharing** tab'e uždedam varnele ant "**Allow other network users to connect through this computer's Internet connection**", o **Home networking connection:** pasirenkamas tas kuris yra **Microsoft Virtual WiFi Miniport Adapter**

6. Jungiamės prie naujo SSID

7. Sustabdom ir išjungiam:
```
> netsh wlan stop hostednetwork
> netsh wlan set hostednetwork mode=disallow
```

-------------
Galima keisti parametrus:
```
> netsh wlan set hostednetwork ssid=Your_New_SSID
> netsh wlan set hostednetwork key=Your_New_Passphrase
> netsh wlan set hostednetwork mode=disallow
> netsh wlan set hostednetwork mode=allow
```
Parodo statusą:
```
> netsh wlan show hostednetwork
```
Parodo konfigūraciją:
```
> netsh wlan show hostednetwork setting=security
```

# Nuorodos
* https://www.windowscentral.com/how-turn-your-windows-10-pc-wireless-hotspot