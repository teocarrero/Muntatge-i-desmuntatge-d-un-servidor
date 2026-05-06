#  Desmuntatge, Muntatge i BIOS d'un Servidor

##  Descripció del projecte

En aquest projecte conjuntament amb 4 comapnys ensenyem el procés complet de desmuntatge i muntatge d'un servidor rack . L'objectiu és aprendre a identificar, manipular i reassemblar els components interns d'un servidor, així com explorar la configuració de la BIOS.

El projecte inclou:
- Identificació de tots els components del servidor
- Procés pas a pas de desmuntatge
- Remuntatge complet amb substitució de pasta tèrmica
- Inspecció i anàlisi dels apartats de la BIOS

## Autors

- Marc Rodriguez  
- Pau Nart  
- Pau Rojo  
- Teo Carrero  

##  Context

Pràctica realitzada en el aula de ASIX. El servidor utilitzat és un HP, utilitzat en centres de dades i entorns empresarials. Hem enfocat la pràctica en el entendre de la maquinari del servidor.


## Components identificats


- Fonts d'alimentació
- Ventiladors
- Mòduls RAM 
- Targeta WiFi 
- Discos durs 
- Dissipadors de calor 
- CPUs 
- Lector CD/DVD 
- Placa base 


## Tecnologies i eines utilitzades

- Servidor HP 
- BIOS HP 
- Tornavisos
- Pasta tèrmica


##  Captures del procés

### Desmuntatge
Procés:
1. Retirada del xassís i protectors dels components
2. Desconnexió de tots els connectors
3. Extracció dels discos durs i lector CD
4. Retirada dels 9 ventiladors i les 2 fonts d'alimentació
5. Extracció de la placa base (amb RAM i CPUs)

### Muntatge
Muntatge:
1. Col·locació de les 4 memòries RAM a les ranures
2. Introducció de la placa base amb dissipadors sobre les CPUs
3. Inserció del lector DVD al lateral
4. Col·locació dels discos d'emmagatzematge i fonts d'alimentació
5. Instal·lació dels 9 ventiladors i cablejat de la placa base
6. Substitució de la pasta tèrmica de les dues CPUs
7. Tancament del xassís


##  BIOS 

Un cop muntat, el servidor vam engegar correctament mostrant la pantalla d'inici HP ProLiant, i accedim a la BIOS per verificar el funcionament de tots els components.

### Seccions de la BIOS explorades

- System Options: Activació/desactivació de virtualització per maquinari, modes d'estalvi d'energia i suport ACPI |
- PCI Devices:  Gestió i habilitació de targetes PCI instal·lades al servidor
- Standard Boot Order:  Configuració de l'ordre d'arrencada: CD/DVD, USB, RAID, xarxa
- Date and Time:  Configuració de data i hora del sistema
- Server Availability: Configuració de reinici




##  Com fer la pràctica


1. Assegura't de desconnectar el servidor de la xarxa elèctrica abans de manipular-lo
2. Utilitza polsera anti-estàtica per evitar danys als components
4. Documenta fotogràficament cada pas del desmuntatge per facilitar el remuntatge
5. Aplica la pasta tèrmica en capa fina i uniforme sobre cada CPU
6. Accedeix a la BIOS prement `F9` durant l'arrencada per verificar els components


## Conclusions

La pràctica ens va permetre conèixer de primera mà l'arquitectura interna d'un servidor professional, comprenent les diferències respecte a un ordinador de sobretaula.
