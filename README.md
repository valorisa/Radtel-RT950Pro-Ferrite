# Radtel RT-950 Pro + firmware Ferrite

Synthèse en français d'une présentation vidéo du portatif **Radtel RT-950 Pro** équipé du firmware communautaire **Ferrite** (code source public, licence non commerciale, voir [Licence, code source et IA](#licence-code-source-et-ia)).

> **Statut du document** : synthèse non officielle, issue d'une transcription automatique (Perplexity) puis corrigée. Elle ne remplace ni la documentation de Radtel, ni celle de Ferrite. Voir la section [Points à vérifier](#points-à-vérifier).

## Sommaire

- [Présentation](#présentation)
- [Liens officiels](#liens-officiels)
- [Le matériel](#le-matériel)
- [Limites du firmware d'origine](#limites-du-firmware-dorigine)
- [Ce que change Ferrite](#ce-que-change-ferrite)
- [Satellites](#satellites)
- [APRS](#aprs)
- [Bande CB 27 MHz : précautions](#bande-cb-27-mhz--précautions)
- [Installation](#installation)
- [Limites du matériel](#limites-du-matériel)
- [Licence, code source et IA](#licence-code-source-et-ia)
- [Points à vérifier](#points-à-vérifier)
- [Documentation complémentaire](#documentation-complémentaire)

## Présentation

Le RT-950 Pro est un portatif d'environ 80 dollars. Avec Ferrite, il ajoute notamment : suivi de satellites avec correction Doppler, messagerie APRS, décodage ACARS et POCSAG, émission/réception SSTV, réception ondes courtes et accès à la bande CB 27 MHz sans mode spécial.

## Liens officiels

- Site de Ferrite : <https://ferritefw.dev/>
- Manuel : <https://ferritefw.dev/manual/>
- Firmware (GitHub) : <https://github.com/FerriteFW/ferrite>
- Ferrite Console (Windows, macOS, Linux) : <https://github.com/FerriteFW/console/releases/latest>
- Firmware et logiciels d'origine Radtel : <https://www.radtels.com/pages/software-download>

## Le matériel

| Élément | Détail (selon la vidéo) |
|---|---|
| Bandes principales | VHF/UHF : 2 m et 70 cm, jusqu'à 10 W |
| Autres services | GMRS, FRS, PMR, marine, météo NOAA |
| Navigation | GPS intégré |
| Outils intégrés | Analyseur de spectre, relais cross-band |
| Écran | Grand écran, surveillance de trois fréquences |
| Recharge | USB-C directe |
| Ondes courtes | Récepteur SI4732, à partir de 150 kHz, avec BLU (SSB) |
| CB | Réception et émission sur 27 MHz |
| Bandes radioamateur supplémentaires | Émission en 6 m et 1,25 m, à puissance plus faible |
| Bluetooth | Télécommande uniquement (pas de casque audio) |

Le récepteur ondes courtes permet d'écouter radiodiffusion, radioamateurs, aviation, marine, militaire et « stations de nombres ».

## Limites du firmware d'origine

- Interface lourde et peu pratique.
- APRS limité à l'envoi de balises de position, sans messages.
- Accès au 27 MHz uniquement via un mode test « toutes bandes » (volume bas maintenu à l'allumage), avec les fréquences CB placées sur l'emplacement le plus bas.

## Ce que change Ferrite

**Menu Outils** : analyseur de spectre, relais cross-band, recherche de tonalités, fréquencemètre (utile pour retrouver la fréquence de radios proches), mode HF pour le SI4732.

Dans le mode HF, la coupure audio gênante à chaque pas de 1 kHz est supprimée ou devenue rare, ce qui facilite l'accord.

**Nouveaux décodeurs et fonctions** :

- **ACARS** : messages informatiques des avions de ligne.
- **SSTV** : réception et envoi d'images, y compris celles diffusées par moments depuis l'ISS.
- **POCSAG** : décodage de messages de radiomessagerie (pagers).

**Interface et canaux** :

- Haut/bas ou molette : parcourir les canaux ; gauche/droite : changer de zone.
- Zones personnalisables (radioamateur, PMR, aviation, marine…).
- Canaux CB 27 MHz programmables comme des canaux normaux.
- Stations de radio FM programmables comme canaux, avec priorité en cas d'activité.
- Répéteurs enregistrés avec coordonnées GPS : les plus proches apparaissent dans la zone « Local ».

## Satellites

- Liste des prochains passages calculée d'après la position GPS.
- Trajectoire dans le ciel affichée, fréquence réglée automatiquement, correction Doppler.
- Pour un satellite doté d'un répéteur radioamateur (comme l'ISS) : écoute de la sortie pendant l'émission grâce au full-duplex. **Un casque est nécessaire** pour éviter le larsen.
- Alarme réglable avant un passage choisi.

## APRS

Avec l'APRS configuré sur l'emplacement C, la radio décode en arrière-plan et affiche :

- les derniers paquets reçus d'autres stations ;
- si votre propre signal a été relayé par un digipeater, et lequel ;
- les messages reçus.

| Action (en mode APRS) | Effet |
|---|---|
| Bouton menu | Liste des balises entendues (détails, distance) |
| Appui long sur ABC | Réglages rapides |
| Appui long sur VM | Émission d'une balise |
| Appui bref sur PTT | Messagerie |

La messagerie liste les indicatifs contactés et entendus récemment. Des services par défaut permettent d'envoyer un e-mail, un SMS ou de publier sur un tableau de messages en ligne. La saisie se fait au clavier numérique, façon multitap.

## Bande CB 27 MHz : précautions

- **Antenne** : remplacer l'antenne VHF/UHF fournie par une antenne adaptée au 27 MHz avant toute émission, sous peine d'endommager gravement la radio.
- **Mode matériel** : sélectionner un canal CB fait basculer un relais matériel ; les autres canaux surveillés sont indisponibles tant qu'on n'est pas revenu sur une fréquence VHF/UHF.
- **Réglementation** : la vidéo recommande de vérifier la législation locale avant d'émettre. Un retour d'expérience français rappelle qu'un radioamateur n'émet que dans les bandes de sa licence (144-146 MHz et 430-440 MHz pour ce portatif) et que la PMR446 est réservée à des appareils homologués : le reste est de l'écoute.

## Installation

> [!WARNING]
> Flasher un firmware tiers n'est pas anodin. Avant de commencer :
>
> - charger la radio à plus de 50 % ;
> - sauvegarder la radio d'origine avec le CPS officiel de Radtel (fichier de canaux et réglages) ;
> - laisser Ferrite Console faire sa sauvegarde complète de la mémoire flash (fichier `.fbin`), qui est le chemin de retour vers le firmware d'origine ;
> - conserver les deux sauvegardes en double (PC et stockage externe) ;
> - ne pas émettre ni débrancher le câble pendant la sauvegarde et l'installation.
>
> Ferrite est en version 0.9.x : les notes de version annoncent des « rough edges » et recommandent de garder sa sauvegarde.

1. Installer la **Ferrite Console** (Windows, macOS, Linux).
2. Brancher la radio avec le câble de programmation fourni (bien serrer le connecteur latéral).
3. Éteindre la radio, maintenir enfoncés les **deux boutons latéraux inférieurs** et l'allumer : l'écran affiche « update ».
4. Flasher le firmware Ferrite depuis la console.

La console permet ensuite de configurer canaux, zones et réglages, d'écrire et envoyer des messages APRS, d'afficher les stations sur une carte, de consulter les messages POCSAG/ACARS et les images SSTV, et de définir des satellites personnalisés. Avec le Bluetooth activé, tout peut se faire sans fil depuis un ordinateur ou l'application smartphone. Le câble ne sert qu'aux mises à jour du firmware.

Selon la vidéo, le retour au firmware d'origine est possible. Un retour d'expérience tiers (F4MAJ) le décrit comme documenté (menu Firmware, puis « Back to stock », à partir du fichier de sauvegarde). À confirmer dans le [manuel](https://ferritefw.dev/manual/).

## Limites du matériel

- Sensibilité de réception et filtrage modestes, comme sur les radios d'entrée de gamme.
- Réception ondes courtes très mauvaise sur les modèles précédents.
- Batteries signalées défaillantes par certains utilisateurs après un certain temps.
- Radtel déconseille les casques d'une autre marque (défaut de conception pouvant endommager le circuit audio).
- Bluetooth inutilisable pour un casque audio.
- Câble de programmation jugé fragile par certains.
- Pas de décodage des signaux à haut débit : l'AIS, par exemple, n'est pas bien décodé.
- Appareil volumineux.

## Licence, code source et IA

La vidéo qualifie Ferrite d'« open source ». D'après des sources secondaires, son code est public mais distribué sous licence **PolyForm Noncommercial 1.0.0** (usage personnel et non commercial). Cette licence est dite « source-available » : elle n'est pas une licence open source au sens de l'OSI. Licence à confirmer sur le [dépôt officiel](https://github.com/FerriteFW/ferrite).

Selon la vidéo, des outils d'IA ont servi à son développement, avec un auteur principal très orienté tests (stabilité, sauvegarde de la calibration d'usine) et une communauté Discord qui remonte bugs et demandes de fonctions. D'autres logiciels existent pour cette radio, mais certains ne sont pas open source ou se limitent à une seule fonction. Le développement est rapide : les fonctions décrites ici peuvent avoir évolué.

## Points à vérifier

Cette synthèse ne reprend que ce que dit la vidéo. Avant de flasher ou d'émettre, vérifier auprès des sources officielles :

- la version courante de Ferrite et de la Console, et la licence exacte, sur le [dépôt officiel](https://github.com/FerriteFW/ferrite) ;
- la compatibilité exacte avec votre variante de RT-950 Pro ;
- les écarts entre sources sur les bandes d'émission (vidéo : 6 m et 1,25 m ; fiche relayée par F4MAJ : 49-53 MHz) et sur l'émission CB : se référer à la fiche Radtel et au manuel de Ferrite ;
- la procédure « Back to stock » et la sauvegarde complète avant flashage, décrites dans le [manuel](https://ferritefw.dev/manual/) ;
- la réglementation applicable à l'émission sur 27 MHz et sur 6 m / 1,25 m dans votre pays (homologation du matériel, puissance, canaux autorisés) ;
- l'examen radioamateur et les conditions d'usage des bandes concernées.

Le flashage d'un firmware tiers reste à vos risques.

## Documentation complémentaire

- [Guide des usages](docs/GUIDE-USAGES.md)
- [Glossaire](docs/GLOSSAIRE.md)
- [Sources et méthode](docs/SOURCES.md)
