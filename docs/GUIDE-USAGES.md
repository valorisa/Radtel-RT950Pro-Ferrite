# Guide des usages principaux : RT-950 Pro sous Ferrite

Ce guide organise les usages par scénario. Chaque information porte une étiquette de fiabilité :

- **[Vidéo]** : décrit dans la vidéo source, non vérifié sur matériel.
- **[F4MAJ]** : constaté par l'auteur d'un retour d'expérience tiers (Ferrite 0.9.13, 12/12/2026).
- **[À vérifier]** : sources divergentes ou information non confirmée.

Termes techniques : voir le [glossaire](GLOSSAIRE.md). Documentation de référence : [manuel de Ferrite](https://ferritefw.dev/manual/).

## Maturité par fonction

| Fonction | Présentée dans la vidéo | Testée par F4MAJ |
|---|---|---|
| Canaux, zones, import CHIRP / RepeaterBook | oui | oui (83 mémoires en 2 zones) |
| Trois récepteurs simultanés (A, B, C) | oui | oui (relais, PMR446 et APRS ensemble) |
| GPS | oui | oui |
| APRS : balises | oui | oui (terrain, vérifié sur aprs.fi) |
| APRS : messagerie | oui | non mentionné |
| Satellites | oui | données chargées, pas de contact réel |
| Réception HF (AM, BLU, CW) | oui | non |
| ACARS, POCSAG, DTMF, SSTV | oui | non |
| Émission CB 27 MHz | oui | non |

## 1. Prérequis

- Radio RT-950 Pro (ou matériel identique), chargée à plus de 50 % [F4MAJ].
- Câble de programmation USB fourni ; bien serrer le connecteur latéral [Vidéo]. Le câble n'est nécessaire que pour le firmware [Vidéo].
- Ordinateur avec **Ferrite Console** (Windows, macOS, Linux). Sous Windows, un exécutable sans installation [F4MAJ].
- Facultatif : **CHIRP** et **RepeaterBook** pour importer des relais.
- Pour émettre sur les bandes radioamateur : une licence radioamateur.

## 2. Mise en service

### Sauvegardes (obligatoires avant tout flashage)

1. Lire la radio avec le CPS officiel Radtel et enregistrer le fichier (canaux et réglages d'origine) [F4MAJ].
2. Laisser Ferrite Console faire la sauvegarde complète de la mémoire flash (fichier `.fbin`) : elle l'impose avant d'installer [F4MAJ]. C'est ce fichier qui permet le retour au firmware d'origine.
3. Conserver les deux sauvegardes en double.

### Installation

| Étape | Action |
|---|---|
| 1 | Lancer Ferrite Console, brancher le câble, allumer la radio, choisir « Cable » et le port COM. |
| 2 | Firmware, onglet Install, « Start install ». |
| 3 | Radio éteinte, maintenir les deux touches latérales du bas et rallumer (mode bootloader ; l'écran affiche « update » [Vidéo]). |
| 4 | Enregistrer le fichier de sauvegarde proposé. |
| 5 | Vérifier le résumé (version, somme de contrôle et signature), puis « Install Ferrite » (environ une minute) [F4MAJ]. |
| 6 | Suivre l'assistant de premier démarrage sur la radio. |

Ne pas émettre ni débrancher pendant ces étapes. Selon F4MAJ, la calibration d'usine et le bootloader ne sont jamais réécrits par l'installation.

### Premier démarrage

L'assistant demande, une question par page : indicatif, région (Europe), fuseau horaire (repris du GPS), écran d'accueil et couleurs, économie de batterie. Chaque page a une valeur par défaut. Il peut être relancé depuis les menus de la radio [F4MAJ].

### Live View

Ferrite Console affiche l'écran de la radio en direct sur l'ordinateur, avec un clavier cliquable. Utile pour les captures d'écran et pour documenter un réglage [F4MAJ].

## 3. Programmer des mémoires (canaux et zones)

### Avec Ferrite Console

Menu Channels & Zones : créer des zones (radioamateur, PMR, aviation, marine…), renuméroter, déplacer, filtrer. « Write to radio » affiche le nombre de changements, montre ce qui sera écrit et garde une sauvegarde pour annuler [F4MAJ].

### Importer des relais (CHIRP + RepeaterBook)

1. Dans CHIRP : Radio, interroger une source, RepeaterBook, choisir le pays ; la liste des relais arrive.
2. Enregistrer au format CSV de CHIRP.
3. Dans Ferrite Console : Channels & Zones, File, Import CHIRP / RepeaterBook.
4. Choisir : nouvelle zone, fusion par numéro, ou remplacement total.
5. Lire les avertissements (noms raccourcis à 16 caractères, accents remplacés).
6. Trier, supprimer les relais inutiles, puis « Write to radio ».

Vérifier les relais importés : RepeaterBook dépend de mises à jour bénévoles et un relais peut avoir changé de tonalité ou être arrêté [F4MAJ]. Garder le CSV pour une autre radio ou un autre firmware.

### Bibliothèque PMR446

Console propose une bibliothèque de canaux PMR446. Un portatif radioamateur ne doit pas y émettre : écoute seulement [F4MAJ].

## 4. Communication VHF/UHF

- **Navigation** : haut/bas ou molette pour les canaux, gauche/droite pour les zones [Vidéo].
- **Zone « Local »** : si des répéteurs sont enregistrés avec leurs coordonnées GPS, les plus proches apparaissent selon la position actuelle [Vidéo].
- **Surveillance simultanée** : trois récepteurs A, B, C actifs en même temps [F4MAJ].
- **Stations FM** : programmables comme des canaux, avec priorité en cas d'activité sur les autres [Vidéo].
- **Puissance** : jusqu'à 10 W, trois niveaux [F4MAJ, fiche Radtel].
- **Bandes d'émission radioamateur** (France) : 144-146 MHz et 430-440 MHz pour ce portatif [F4MAJ]. Le reste est de l'écoute.

### Outils (menu Outils)

| Outil | Usage |
|---|---|
| Analyseur de spectre | Visualiser l'activité sur une plage de fréquences |
| Fréquencemètre | Retrouver la fréquence d'une radio active à proximité |
| Recherche de tonalités | Identifier la tonalité d'accès d'un relais |
| Relais cross-band | Réception sur une bande, réémission sur l'autre |

[Vidéo] pour l'ensemble. Le cross-band met en jeu une émission : vérifier ce qui est autorisé avant usage.

## 5. APRS

### Principe

Réseau radioamateur de balises de position et de messages courts. Sur 144,800 MHz en Europe, selon l'exemple de F4MAJ [F4MAJ].

### Réglages (exemple F4MAJ, à adapter)

Console, menu APRS, onglet Settings (chaque réglage indique le numéro de menu de la radio) :

| Réglage | Exemple |
|---|---|
| Fréquence | 144,800 MHz |
| Indicatif et SSID | indicatif personnel, SSID 7 (portatif) |
| Symbole | piéton |
| Chemin | WIDE1-1,WIDE2-1 |
| Balise intelligente | profil « marche » |
| Digipeater | désactivé |

Les valeurs ci-dessus sont celles d'un utilisateur, pas des recommandations. Ne pas activer le digipeater sans comprendre l'impact sur le réseau local.

### Utilisation à la radio (APRS sur l'emplacement C) [Vidéo]

| Action | Effet |
|---|---|
| Écran principal | Derniers paquets reçus, relais par digipeater, messages reçus |
| Bouton menu | Liste des balises entendues, détail, distance |
| Appui long ABC | Réglages rapides |
| Appui long VM | Émission d'une balise |
| Appui bref PTT | Messagerie |

### Messagerie [Vidéo]

La liste contient les indicatifs écrits et entendus récemment. En bas : services par défaut (e-mail, SMS, tableau de messages en ligne). La saisie se fait en multitap sur le clavier numérique.

### Vérification et bonnes pratiques

- Régler le GPS sur « On » plutôt que « Auto » pour une meilleure acquisition [F4MAJ].
- Contrôler sa balise sur <https://aprs.fi/> ou sur une station fixe [F4MAJ].
- Une balise par minute sert aux essais. Ensuite, repasser en balise intelligente pour ne pas encombrer la fréquence [F4MAJ].
- Ferrite propose aussi digipeater et KISS [F4MAJ, non testés par l'auteur].
- L'APRS et le décodage ACARS ne fonctionnent pas simultanément [F4MAJ].

## 6. Satellites

### Préparation (Ferrite Console, menu Satellites)

Une liste à jour propose les satellites que l'on peut travailler avec un portatif FM (21 le jour de l'essai de F4MAJ). Après sélection, Console écrit les données orbitales dans la radio, règle l'horloge et affiche les prochains passages au-dessus de chez soi. À actualiser régulièrement [F4MAJ].

### À la radio [Vidéo]

- Liste des prochains passages d'après le GPS.
- Choix d'un satellite : trajectoire dans le ciel, fréquence réglée, correction Doppler.
- Satellite avec répéteur radioamateur (ISS par exemple) : écoute de la sortie pendant l'émission grâce au full-duplex. **Casque obligatoire** pour éviter le larsen.
- Alarme réglable avant un passage choisi.

Statut : F4MAJ a chargé 12 satellites mais n'a pas encore réalisé de contact réel. Fonction à considérer comme non éprouvée.

## 7. Ondes courtes (HF)

- Récepteur SI4732, activé par le mode HF du menu Outils [Vidéo].
- Plages annoncées : 2,3-30 MHz, ondes moyennes et grandes ondes ; modes AM, USB, LSB, CW [F4MAJ, fiche Radtel]. La vidéo indique un début à 150 kHz, cohérent avec les grandes ondes.
- L'accord est plus agréable : la coupure audio à chaque pas de 1 kHz a disparu ou devient rare [Vidéo].
- Selon F4MAJ, Console détecte à l'installation le correctif BLU d'origine présent sur la radio, ce qui conditionne USB, LSB et CW.
- Cibles d'écoute citées : radiodiffusion, radioamateurs, aviation, marine, militaire, stations de nombres [Vidéo].
- Limites : sensibilité et filtrage modestes ; les modèles précédents étaient très mauvais en ondes courtes [Vidéo]. Une antenne filaire n'est pas mentionnée dans les sources : [À vérifier].

## 8. Décodeurs et images

| Fonction | Description | Notes |
|---|---|---|
| ACARS | Messages informatiques des avions de ligne | Incompatible avec APRS en même temps [F4MAJ] |
| POCSAG | Messages de radiomessagerie (pagers) | [Vidéo] |
| DTMF | Décodage de tonalités | Cité par F4MAJ |
| SSTV | Réception et envoi d'images ; images diffusées par moments depuis l'ISS | [Vidéo] |

Aucune de ces fonctions n'a été testée par F4MAJ. Vérifier la législation locale sur l'écoute et le décodage de ces transmissions : [À vérifier]. La console affiche aussi les messages POCSAG/ACARS et les images SSTV décodés [Vidéo].

## 9. Écoute aviation

Réception 108-136 MHz en AM [F4MAJ, fiche Radtel]. La vidéo juge la réception aviation très bonne. L'émission sur ces fréquences n'est pas concernée par une licence radioamateur : écoute uniquement.

## 10. Bande CB 27 MHz

- Réception et émission sur 27 MHz en FM annoncées par Radtel [F4MAJ, fiche Radtel]. Pas de BLU en émission : [À vérifier].
- Avec Ferrite, les canaux CB se programment comme des canaux normaux, sans mode test [Vidéo].
- **Avant d'émettre** : remplacer l'antenne VHF/UHF par une antenne 27 MHz adaptée, sinon la radio peut être gravement endommagée [Vidéo].
- Sélectionner un canal CB bascule un relais matériel. Les autres canaux surveillés sont indisponibles jusqu'au retour en VHF/UHF [Vidéo].
- Réglementation : vérifier l'homologation du matériel, la puissance et les canaux autorisés avant toute émission : [À vérifier].
- Cette fonction n'a pas été testée par F4MAJ, et d'autres sources divergent sur les capacités d'émission : traiter comme non confirmée.

## 11. Bluetooth et application

Le Bluetooth sert à la configuration sans fil depuis l'ordinateur ou l'application smartphone [Vidéo]. Il ne sert pas pour un casque audio [Vidéo].

## 12. Limites et dépannage

- Sensibilité et filtrage modestes, comme sur les radios d'entrée de gamme [Vidéo].
- Appareil volumineux [Vidéo].
- Batteries signalées défaillantes après un certain temps par certains utilisateurs [Vidéo].
- Radtel déconseille les casques d'une autre marque (risque pour le circuit audio) [Vidéo].
- Câble de programmation jugé fragile par certains [Vidéo].
- Pas de décodage des signaux à haut débit (AIS notamment) [Vidéo].
- Si l'installation est coupée en plein milieu, la radio peut rester sans firmware : charge suffisante et câble stable avant de commencer [F4MAJ].

## 13. Revenir au firmware d'origine

Selon F4MAJ : menu Firmware de Ferrite Console, « Back to stock », à partir du fichier `.fbin` sauvegardé avant l'installation. La vidéo affirme aussi que le retour est simple. Garder aussi le firmware Radtel d'origine téléchargé sur le site du fabricant. Procédure à confirmer dans le [manuel](https://ferritefw.dev/manual/).

## 14. Checklist avant la première émission

- [ ] Sauvegardes CPS et `.fbin` faites et conservées en double.
- [ ] Indicatif, région et fuseau horaire renseignés à l'assistant.
- [ ] Canaux importés et relais vérifiés.
- [ ] Émission limitée aux bandes couvertes par la licence.
- [ ] PMR446 programmée en écoute seulement.
- [ ] Antenne adaptée à la bande (27 MHz : antenne dédiée).
- [ ] GPS sur « On » avant d'utiliser l'APRS.
- [ ] Casque branché avant tout essai en full-duplex satellite.
