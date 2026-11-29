<div align="center">
<a href="https://github.com/sebhoudelet-afk/NOVA-CONNECTOR-releases/releases/latest"><img src="captures/banniere-0.2.15.png" alt="Nova Connector 0.2.15 : nouvelle version" width="100%"></a>

# Nova Connector

**Le compagnon de bord d'Elite Dangerous** : ton journal de jeu en direct, tes données partagées avec la communauté,
et des outils pour l'exploration, l'ingénierie, le minage, le commerce, la colonisation et ton porte-vaisseau.

[![Dernière version](https://img.shields.io/github/v/release/sebhoudelet-afk/NOVA-CONNECTOR-releases?label=version&color=ff7a00&style=flat-square)](https://github.com/sebhoudelet-afk/NOVA-CONNECTOR-releases/releases/latest) ![Windows 10 et 11](https://img.shields.io/badge/Windows-10%20%7C%2011-1a1b1e?style=flat-square) ![Français et anglais](https://img.shields.io/badge/langues-FR%20%7C%20EN-1a1b1e?style=flat-square)

### [⬇ Télécharger Nova Connector](https://github.com/sebhoudelet-afk/NOVA-CONNECTOR-releases/releases/latest)

<img src="captures/0.2.0/colonisation.png" alt="Nova Connector : chantiers de colonisation" width="100%">

</div>

## Installation

1. Ouvre la [dernière version](https://github.com/sebhoudelet-afk/NOVA-CONNECTOR-releases/releases/latest) et télécharge **`Nova.Connector_x.y.z_x64-setup.exe`**.
2. Lance l'installateur. Il n'est pas encore signé : Windows SmartScreen affiche un avertissement, clique sur **Informations complémentaires** puis **Exécuter quand même**.
3. Lance Nova Connector : un assistant t'aide à le régler en quelques écrans, puis il lit le journal du jeu tout seul, en direct et depuis ton historique.
4. Facultatif, pour le marché, le chantier naval, le stock de ton porte-vaisseau et les infos de ton escadron : page **Station → Se connecter avec Frontier**, une seule fois, avec ton compte Frontier, Steam ou Epic. Rien d'autre à configurer. Si Frontier met fin à la connexion, l'appli te prévient.

Ensuite, les nouvelles versions s'installent d'elles-mêmes : l'appli vérifie les mises à jour au démarrage. Les données de référence (exobiologie, points chauds, ingénierie…) se mettent aussi à jour sans nouvelle version.

## Correctif de la 0.2.15 : plus de fausse alerte « hors de portée » pendant les sauts

Depuis la 0.2.14, une alerte « hors de portée du FSD » s'affichait pendant chaque saut, puis disparaissait à l'arrivée. En plein saut, le jeu annonce déjà le système d'après, et Nova Connector mesurait sa distance depuis le système de départ, soit deux sauts d'un coup. Maintenant, le système vers lequel tu sautes reste le **prochain saut** jusqu'à l'arrivée : la distance, le bilan carburant et le nombre de sauts restants restent justes en plein vol (*Exploration → Itinéraire* et surimpression).

## Correctif de la 0.2.14 : l'itinéraire suit le jeu, même par les étoiles à neutrons

Quand le jeu recalcule ta route en passant par des étoiles à neutrons, il ne réécrit pas le fichier de route. Nova Connector restait alors bloqué sur l'ancienne route, avec une fausse alerte « hors de portée du FSD ». Maintenant, l'itinéraire (*Exploration → Itinéraire* et surimpression) suit ce que le jeu annonce à chaque saut : le **prochain saut**, la **destination** et le **nombre de sauts restants**, comme sur ta carte de la galaxie. Les systèmes intermédiaires ne sont pas connus dans ce cas, et un encadré le signale.

## Correctif de la 0.2.13 : la connexion Frontier ne se perd plus en silence

Le tableau de bord affichait l'API Frontier « Désactivé » alors qu'elle était activée, mais sans compte connecté. Il dit maintenant **« Non connecté »**, avec l'endroit où se connecter. Et quand Frontier met fin à la connexion de Nova Connector (ça arrive de temps en temps), l'appli le signale **en orange** sur le tableau de bord et par une **notification Windows**, au lieu de l'effacer sans rien dire. Dans les deux cas : *Station → Se connecter avec Frontier*.

## Nouveautés de la 0.2.12 : ton statut Discord

<table>
  <tr>
    <td width="55%" valign="top"><img src="captures/0.2.12/statut-discord.png" alt="Réglages du statut Discord"></td>
    <td width="45%" valign="top">Pendant que tu joues, ton profil Discord affiche <b>« Joue à Elite Dangerous »</b>, avec le logo de Nova Connector et deux lignes qui suivent ta partie :<br><br>• ce que tu fais : amarré à une station, en supercroisière, posé sur une planète, à pied, en SRV… ;<br>• le système et ton vaisseau, avec son nom ;<br>• depuis quand tu joues.<br><br>À activer dans <i>Paramètres → Discord</i> : c'est désactivé par défaut. Le lieu et le vaisseau peuvent être masqués. L'appli Discord doit être ouverte sur le PC.</td>
  </tr>
</table>

## Nouveautés de la 0.2.11 : le BGS et Discord

### L'activité BGS de ton escadron

<img src="captures/0.2.11/activite-bgs.png" alt="Activité BGS par système et par faction" width="100%">

Le nouvel onglet *Escadron → Activité BGS* reprend les fonctions de [BGS-Tally](https://github.com/aussig/BGS-Tally). Nova Connector relit tes journaux et compte ce que tu fais pour chaque faction, système par système, d'un tick à l'autre : l'influence des missions et les missions échouées, les primes, les obligations de combat, les données d'exploration et d'exobiologie vendues, le bénéfice du commerce (minerais compris), les achats, le marché noir et les meurtres. Rien n'est compté sur un porte-vaisseau.

Chaque système montre l'influence de ses factions, celle qui le contrôle, leurs états (Essor, Élection, Guerre…) et les conflits en cours avec les jours gagnés. Mets une étoile sur les factions que ton escadron soutient, puis **copie le rapport** ou **envoie-le sur Discord**. Ton activité passée est déjà là : elle est relue dans tes journaux.

### Tes annonces sur Discord

<table>
  <tr>
    <td width="55%" valign="top"><img src="captures/0.2.11/discord.png" alt="Réglages Discord"></td>
    <td width="45%" valign="top">Dans <i>Paramètres → Discord</i>, colle l'adresse d'un webhook de ton salon et clique sur <b>Tester</b>. Tant que Nova Connector tourne, il y publie :<br><br>• le <b>saut programmé de ton porte-vaisseau</b>, avec la destination et l'heure de départ à l'heure de chaque lecteur, puis son annulation ou son arrivée ;<br>• les <b>chantiers de colonisation terminés</b> ;<br>• le <b>rapport BGS</b>, quand tu l'envoies.<br><br>Chaque message ne part qu'une fois, même après un redémarrage.</td>
  </tr>
</table>

## Nouveautés de la 0.2.10 : un nouveau logo

Nova Connector a maintenant sa propre icône : un hexagone qui relie trois nœuds autour d'une nova, sur une tuile graphite aux coins coupés, comme les panneaux de l'appli. Elle remplace l'icône par défaut dans la barre des tâches, la zone de notification, le menu Démarrer et l'installateur. Dans le menu de l'appli, le logo prend la couleur du HUD.

<img src="captures/0.2.10/nouveau-logo.png" alt="Le nouveau logo de Nova Connector" width="100%">

## Nouveautés de la 0.2.9 : la page Voyage

La nouvelle page *Voyage* reprend les fonctions de Wayfarer, de CMDR Shadowflame#012, réécrites pour Nova Connector.

### Ta route, saut après saut

<img src="captures/0.2.9/trajet.png" alt="Avancement sur la route vers Colonia et usure du réacteur FSD" width="100%">

L'onglet **Trajet** suit la route Spansh, ou à défaut l'itinéraire tracé dans le jeu : sauts et distance restants, **prochaine étoile écopable**, étoiles à neutrons et pleins prévus. Un système hors de la route est signalé jusqu'à ton retour dessus.

À côté, l'**usure du réacteur FSD** : le jeu ne donne son intégrité qu'au chargement du vaisseau et après une réparation. Entre les deux, Nova Connector la fait baisser à chaque boost de neutron, de ce qu'un boost coûte à ton réacteur, mesuré sur tes journaux. Sous 65 %, il conseille une réparation à l'AFMU.

### Un assistant vocal

<img src="captures/0.2.9/assistant-vocal.png" alt="Réglages de l'assistant vocal et ses phrases" width="100%">

Avec les voix de Windows, un court point à chaque arrivée plutôt qu'une pile d'alertes : système atteint, système suivant, étoile à neutrons, longue section sans carburant. Il signale aussi le carburant bas puis critique, le réservoir plein et le réacteur usé. **Chaque phrase peut être réécrite ou coupée** : les mots entre accolades prennent les valeurs du jeu.

### La couleur de ton HUD

<img src="captures/0.2.9/couleur-hud.png" alt="Nova Connector avec un HUD bleu glace" width="100%">

Dans *Paramètres → Couleur du HUD*, l'appli et ses surimpressions prennent la couleur du HUD de ton jeu, une couleur que tu choisis, ou l'orange d'origine.

### Et aussi

- **Surimpression en jeu** : le compte à rebours jusqu'au plein pendant l'écopage, mesuré sur la jauge ; sur le panneau de route, l'alerte hors route, la prochaine étoile écopable et l'état du réacteur.
- **Tracé automatique** (expérimental, désactivé par défaut) : à l'arrivée, après un compte à rebours qu'Échap annule, l'appli trace le système suivant dans la carte de la galaxie. Elle attend le boost sur une étoile à neutrons. La carte de la galaxie doit avoir une touche clavier : une manette ne peut pas être simulée.

## Nouveautés de la 0.2.8

### La route exacte, calculée pour ton vaisseau

<table>
  <tr>
    <td width="55%" valign="top"><img src="captures/0.2.8/route-exacte.png" alt="Route exacte vers Colonia"></td>
    <td width="45%" valign="top">Dans <i>Exploration → Route Spansh</i>, le nouveau calcul <b>Route exacte</b> passe par le calculateur de la galaxie de Spansh avec <b>ton propre vaisseau</b> : le FSD et son ingénierie, les réservoirs, la masse, la cargaison, le booster FSD gardien et le ×6 du FSD SCO Mk II.<br><br>Chaque saut donne le carburant consommé et restant, et la liste signale <b>où faire le plein</b>, les <b>étoiles à neutrons</b> et les <b>injections FSD</b>. Sûr même avec un petit réservoir.</td>
  </tr>
</table>

Quatre options : passer par les étoiles à neutrons, FSD déjà suralimenté au départ, utiliser les injections FSD, éviter les étoiles secondaires. Les champs **Départ** et **Arrivée** complètent les noms de systèmes, et **Système connu le plus proche** part du système le plus proche de toi que Spansh connaît, quand il ne connaît pas encore le tien. Ces fonctions reprennent celles d'[Auto_Neutron](https://github.com/Numerlor/Auto_Neutron), de Numerlor.

<img src="captures/0.2.8/calcul-route-exacte.png" alt="Calcul d'une route exacte" width="100%">

### Et aussi

- **Portée juste pour les vaisseaux allégés par une mise à jour du jeu** (le Mandalay par exemple) : la masse de la coque vient maintenant du jeu. La portée calculée était trop courte de plusieurs années-lumière, et l'alerte carburant de la route restait désactivée pour eux.

## Nouveautés de la 0.2.7

### Le marché de ton porte-vaisseau

<table>
  <tr>
    <td width="45%" valign="top"><img src="captures/0.2.7/marche-porte-vaisseau.png" alt="Marché du porte-vaisseau"></td>
    <td width="55%" valign="top">Dans <i>Activités → Porte-vaisseau</i>, la carte <b>Marché</b> liste tes ordres de vente et d'achat, avec les prix et la progression de chaque achat ; la soute donne la valeur de chaque marchandise.<br><br>Tant qu'un ordre d'achat est ouvert et que le jeu tourne, Nova Connector relit le porte-vaisseau toutes les 15 minutes et une <b>notification Windows</b> te prévient quand il est rempli.<br><br>Pour le <b>tritium</b> : ce qu'il faut pour remplir le réservoir ou faire un trajet, ce que ta soute en contient déjà, et où acheter le reste.</td>
  </tr>
</table>

### Objectifs communautaires : où acheter, où miner

Chaque objectif donne sa distance depuis ta position. Pour un objectif de commerce ou de minage, **Où acheter** liste les stations qui vendent chaque marchandise autour de l'objectif ou de toi, et **Où miner** ouvre la recherche de points chauds sur le bon minerai autour de l'objectif. Une notification Windows prévient quand un nouvel objectif commence, et quand un objectif auquel tu es inscrit se termine dans la journée.

<img src="captures/0.2.7/objectif-minage.png" alt="Objectif communautaire de minage" width="100%">

### Ton escadron au complet

Avec la connexion à Frontier, la page **Escadron** montre aussi les avantages et les tags de l'escadron, ses membres (rang, vaisseau, dernière connexion, position quand elle n'est pas masquée), le contenu de sa banque et son porte-vaisseau d'escadron.

<img src="captures/0.2.7/escadron-membres.png" alt="Porte-vaisseau d'escadron, banque et membres" width="100%">

### Et aussi

- **Surimpression en jeu** : le compte à rebours du saut du porte-vaisseau, et ta contribution aux objectifs communautaires après chaque livraison (*Paramètres → Surimpression en jeu*).

## Nouveautés de la 0.2.6

### Tous les objectifs communautaires en cours, même sans inscription

L'onglet *Activités → Objectifs communautaires* affiche tous les objectifs en cours, d'après la liste publique de Frontier : système et station, échéance, marchandises visées, progression vers l'objectif et présentation complète. Quand tu es inscrit, ta contribution, ton palier et ton classement s'y ajoutent ; sinon, Nova Connector t'indique où t'inscrire.

<img src="captures/0.2.6/objectifs-communautaires.png" alt="Objectifs communautaires en cours" width="100%">

### La soute de ton porte-vaisseau

<table>
  <tr>
    <td width="45%" valign="top"><img src="captures/0.2.6/porte-vaisseau-soute.png" alt="Soute du porte-vaisseau"></td>
    <td width="55%" valign="top">Dans <i>Activités → Porte-vaisseau</i>, la nouvelle carte <b>Soute</b> liste chaque marchandise à bord, avec le total et la valeur de la cargaison. Le relevé vient de l'API Frontier, puis tes transferts et tes achats ou ventes au porte-vaisseau s'y ajoutent d'après le journal.<br><br>Au-dessus, la répartition de l'espace selon le jeu (marchandises, équipage, vaisseaux et modules, libre), visible même sans connexion à Frontier.</td>
  </tr>
</table>

### Une page pour ton escadron

Sous *Commandant*, la page **Escadron** réunit ton rang et son évolution, ta part de la banque de l'escadron et tes meilleures contributions aux classements. Avec la connexion à Frontier : le tag, les membres actifs, le fondateur, l'allégeance, la devise et la mission.

<img src="captures/0.2.6/escadron.png" alt="Page Escadron" width="100%">

## Correctif de la 0.2.5 : plus de fausse alerte « hors de portée »

La surimpression d'exploration pouvait annoncer qu'un saut de la route était hors de portée du FSD alors qu'il passait. Le calcul a été vérifié sur plus de 6 000 sauts réels : il suit maintenant tout de suite une amélioration du FSD chez un ingénieur, compte le boost d'une étoile à neutrons, d'une naine blanche ou d'une injection FSD, et donne le carburant consommé avec un booster FSD gardien à 0,02 % près (il était sous-estimé, parfois de plus de moitié).

## Nouveautés des 0.2.3 et 0.2.4 : l'exploration par-dessus le jeu

Deux surimpressions qui laissent passer les clics, à placer où tu veux. Depuis la 0.2.4, leur fond est transparent : seuls le texte et les icônes s'affichent, détourés en noir pour rester lisibles, et l'opacité du fond se règle de 0 à 100 %. Elles se règlent dans *Paramètres → Surimpression en jeu (exploration)*, avec le jeu en mode **fenêtré sans bordure**.

<table>
  <tr>
    <td width="40%" valign="top"><img src="captures/0.2.4/panneaux-transparents.png" alt="Panneaux d'exploration en surimpression, fond transparent"></td>
    <td width="60%" valign="top"><img src="captures/0.2.4/tableau-transparent.png" alt="Tableau du système en surimpression, fond transparent"></td>
  </tr>
  <tr>
    <td valign="top"><sub><b>Panneaux d'exploration</b> : à l'arrivée, la valeur du système et les astres qui valent le détour ; pendant l'échantillonnage, la distance aux échantillons précédents en direct ; la route et l'alerte carburant.</sub></td>
    <td valign="top"><sub><b>Tableau du système</b> : le système actuel comme sur la page Exploration, en permanence et à jour à chaque scan, dans sa propre fenêtre.</sub></td>
  </tr>
</table>

## Nouveautés de la 0.2.2

### Où acheter un module ou un vaisseau

**Ctrl+K**, puis le nom d'un module ou d'un vaisseau : les stations les plus proches qui le vendent, avec le prix, la plateforme et la date du relevé. Pour un module, tu choisis la taille, la classe et la monture ; le réacteur FSD normal et le FSD à survoltage (SSN) sont bien distingués. Dans le constructeur de vaisseau, un bouton à côté de chaque module et de la coque ouvre directement la bonne recherche. Elle part de ta position, même dans un système que Spansh ne connaît pas encore.

<img src="captures/0.2.2/ou-acheter-module.png" alt="Où acheter un réacteur FSD 5A" width="100%">

### Un assistant au premier lancement

La langue, le journal du jeu, le partage avec EDDN, EDSM et Inara, la connexion à Frontier : tout se règle en cinq écrans. Il se rouvre depuis *Paramètres → Aide et diagnostic*.

<img src="captures/0.2.2/assistant.png" alt="Assistant de démarrage" width="100%">

### Et aussi

- **Aide et diagnostic** (Paramètres) : un rapport à coller quand tu [signales un problème](https://github.com/sebhoudelet-afk/NOVA-CONNECTOR-releases/issues/new?template=bug.yml), sans tes clés API, ton nom de commandant ni ton identifiant Frontier.
- **Noms français du jeu** pour des marchandises, des matériaux et des modules mal traduits ou pas traduits ; rangs de mercenaire, d'exobiologiste et de CQC en français.
- Cases à cocher, curseurs et listes au style de l'interface ; surimpression en jeu aux coins coupés.
- Le code source de chaque version est joint à sa page de téléchargement.

## Nouveautés de la 0.2.0

### Une nouvelle interface

La clarté des terminaux d'Odyssey avec la signature du HUD du vaisseau : sélection orange, coins coupés, jauges segmentées, titres en capitales espacées et un menu regroupé par thème (Pilote, Activités, Ingénierie, Système).

### Colonisation : où acheter, quoi acheter, à quel rythme

Un clic sur une ressource liste les stations qui en vendent autour du chantier ou de toi, avec le stock, le prix et la distance. Le **plan d'achat** trouve le minimum d'arrêts pour tout ce qui manque, en déduisant ce qui est déjà dans ta soute et ton porte-vaisseau.

<table>
  <tr>
    <td width="50%"><img src="captures/0.2.0/ou-acheter.png" alt="Où acheter une ressource"></td>
    <td width="50%"><img src="captures/0.2.0/plan-achat.png" alt="Plan d'achat en un minimum d'arrêts"></td>
  </tr>
  <tr>
    <td align="center"><sub>Où acheter chaque ressource (prix et stocks d'Ardent Insight)</sub></td>
    <td align="center"><sub>Plan d'achat : la station qui couvre le plus de tonnes d'abord</sub></td>
  </tr>
</table>

Le stock de ton porte-vaisseau est lu par l'API Frontier et tenu à jour avec le journal. Le **rythme des livraisons** donne une date de fin estimée pour chaque chantier.

<img src="captures/0.2.0/rythme.png" alt="Rythme des livraisons d'un chantier" width="100%">

### Les finances du porte-vaisseau

L'entretien de chaque semaine, poste par poste (base, services actifs ou suspendus, sauts), le **solde estimé aujourd'hui** et le nombre de semaines qu'il paie encore. Une notification Windows prévient quand il baisse.

<img src="captures/0.2.0/porte-vaisseau.png" alt="Finances du porte-vaisseau" width="100%">

### Gains et commerce

D'où viennent tes crédits, par activité, par semaine et par session de jeu. Le bénéfice de tes ventes, et des itinéraires d'achat-revente calculés par Spansh depuis ta station.

<table>
  <tr>
    <td width="50%"><img src="captures/0.2.0/gains.png" alt="Gains par activité"></td>
    <td width="50%"><img src="captures/0.2.0/commerce.png" alt="Commerce"></td>
  </tr>
</table>

### Routes Spansh dans l'appli

Étoiles à neutrons, Road to Riches, exobiologie ou porte-vaisseau : la route se calcule sans quitter l'appli, et le prochain système est copié dans le presse-papiers à chaque arrivée. Il n'y a plus qu'à le coller dans la carte de la galaxie.

<img src="captures/0.2.0/route-spansh.png" alt="Route Spansh vers Colonia" width="100%">

### Recherche rapide

**Ctrl+K** n'importe où : une page, une marchandise (et où l'acheter près de toi), un matériau, un ingénieur, une route vers un système.

<img src="captures/0.2.0/recherche.png" alt="Recherche rapide" width="70%">

### Et aussi

- **Missions en cours** et **piles de massacre** : éliminations comptées par faction, ratio de la pile, crédits par élimination.
- **Notifications Windows** : mission qui expire, pile de massacre terminée, saut du porte-vaisseau, chantier terminé, solde du porte-vaisseau bas.
- Une page **Quoi de neuf** après chaque mise à jour.
- Le mode test EDDN est retiré : les données partent directement vers les vrais schémas.

## Tout ce que fait Nova Connector

| Page | Ce qu'on y trouve |
|---|---|
| **Tableau de bord** | Commandant, crédits, position, état du vaisseau, rangs, Powerplay, itinéraire tracé |
| **Escadron** | Ton rang et son évolution, banque de l'escadron, contributions aux classements ; avec la connexion Frontier : tag, allégeance, avantages, membres, contenu de la banque, porte-vaisseau d'escadron ; activité BGS par tick, système et faction, avec un rapport à copier ou à envoyer sur Discord |
| **Partage** | EDDN, EDSM et Inara, avec une file d'attente qui ne perd rien quand un service est injoignable ; API Frontier ; statut Discord (ce que tu fais en jeu) et annonces sur Discord (saut du porte-vaisseau, chantiers terminés, rapport BGS) |
| **Exploration** | Valeur de chaque astre, espèces d'exobiologie prédites, suivi des échantillons, données non vendues, routes Spansh (dont la route exacte pour ton vaisseau), surimpressions en jeu |
| **Voyage** | Avancement sur la route, prochaine étoile écopable, usure du réacteur FSD, assistant vocal, tracé automatique (expérimental) |
| **Ingénierie** | Matériaux, ingénieurs de vaisseau et à pied, listes de souhaits, négociants, constructeur de vaisseau |
| **Minage** | Sessions, prospections, rendement, annonces vocales, points chauds, meilleurs prix de vente |
| **Activités** | Missions, colonisation, objectifs communautaires en cours (même sans inscription, avec où acheter et où miner), Powerplay, permis, porte-vaisseau (soute, marché, tritium) |
| **Gains et commerce** | Crédits par activité et par session, bénéfice du commerce, itinéraires Spansh |
| **Où acheter** | Marchandises, modules et vaisseaux : les stations les plus proches de toi ou d'un chantier |

Interface en français et en anglais.

## Crédits

Nova Connector s'appuie sur les services de la communauté : [EDDN](https://github.com/EDCD/EDDN), [EDSM](https://www.edsm.net), [Inara](https://inara.cz), [Spansh](https://spansh.co.uk), [Ardent Insight](https://ardent-insight.com) et l'horloge des ticks [tick.edcd.io](https://tick.edcd.io). Ses fonctions reprennent et prolongent celles d'[EDMarketConnector](https://github.com/EDCD/EDMarketConnector), d'[OD Explorer](https://github.com/WarmedxMints/OD-Explorer), d'[EDOMH](https://github.com/jixxed/ed-odyssey-materials-helper), d'[EliteMining](https://github.com/Viper-Dude/EliteMining), d'[Auto_Neutron](https://github.com/Numerlor/Auto_Neutron), de [BGS-Tally](https://github.com/aussig/BGS-Tally) et de Wayfarer (CMDR Shadowflame#012).

Licence GPL-3.0 ou ultérieure : le code source de chaque version est joint à sa page de [téléchargement](https://github.com/sebhoudelet-afk/NOVA-CONNECTOR-releases/releases) (`nova-connector-X.Y.Z-sources.zip`). Elite Dangerous est une marque de Frontier Developments plc ; Nova Connector n'est pas affilié à Frontier Developments.

---

<details>
<summary><b>English</b></summary>

**Nova Connector** is a companion app for Elite Dangerous: your game journal live, your data shared with EDDN, EDSM and Inara, and tools for exploration, engineering, mining, trade, colonisation and your fleet carrier. The interface is available in English (Settings).

**Install**: download `Nova.Connector_x.y.z_x64-setup.exe` from the [latest release](https://github.com/sebhoudelet-afk/NOVA-CONNECTOR-releases/releases/latest). The installer isn't signed yet, so Windows SmartScreen warns on first launch ("More info", then "Run anyway"). Later versions install themselves. For market, shipyard, carrier and squadron data, log in once from **Station → Log in with Frontier**: nothing else to set up (the app tells you if Frontier ends the login).

**Fixed in 0.2.15**: since 0.2.14, a false "out of the FSD's range" warning showed during every jump and went away on arrival. Mid-jump the game already names the jump after it, and Nova Connector measured that one from the system you left, two jumps at once. The system you're jumping to now stays the next jump until the arrival, so the distance, the fuel check and the jumps left stay right mid-jump (Exploration → Route and the overlay).

**Fixed in 0.2.14**: when the game re-plots your route through neutron stars, it doesn't write the route file again, and Nova Connector stayed stuck on the old route with a false "out of the FSD's range" warning. The route (Exploration → Route and the overlay) now follows what the game says on every jump: the next jump, the destination and the jumps left, as in the galaxy map; the systems in between are unknown then, and a note says so.

**Fixed in 0.2.13**: the dashboard no longer shows the Frontier API as "Disabled" when it's on but not logged in: it says "Not logged in", with where to log in. When Frontier ends Nova Connector's login, the app says so in orange on the dashboard and with a Windows notification instead of dropping it silently.

**New in 0.2.12**: a Discord status (Settings → Discord, off by default): while you play, your profile shows "Playing Elite Dangerous" with Nova Connector's logo, what you're doing (docked, in supercruise, landed, on foot, in an SRV…), the system, your ship and since when; the location and the ship can be left out. The Discord app must be running on the PC.

**New in 0.2.11**: BGS activity in the Squadron page, after BGS-Tally: what you do for each faction, system by system, from tick to tick (mission influence and failed missions, bounties, combat bonds, exploration and exobiology data sold, trade, black market, murders; nothing on a carrier), with each faction's influence, states and conflicts, and a report to copy or send to Discord; Discord posts through a channel webhook: your carrier's scheduled jump (then its cancellation or arrival, with the departure in each reader's own time), finished colonisation sites and the BGS report.

**New in 0.2.10**: a logo of its own, a hexagon linking three nodes around a nova, in the taskbar, the Start menu, the installer and the app's menu (in the HUD colour).

**New in 0.2.9**: a Travel page, after Wayfarer by CMDR Shadowflame#012: progress along the Spansh or in-game route, the next scoopable star, neutron stars and refuels, the drive's wear from neutron boosts; a voice assistant with the Windows voices, every line rewritable; the app and its overlays in your HUD colour; an experimental auto-plot of the next system.

**New in 0.2.8**: an "Exact route" plotter in the Spansh route tab, from Auto_Neutron: Spansh's galaxy plotter with your own ship (drive and its engineering, tanks, mass, cargo, guardian booster, the SCO Mk II's ×6), each jump with the fuel used and left, refuels, neutron stars and FSD injections; system names completed in the start and destination fields, and the nearest system Spansh knows when it doesn't know yours; the right range for ships a game update made lighter (the Mandalay for one).

**New in 0.2.7**: the fleet carrier's market (sell and buy orders, each commodity's value, a notification when a buy order is filled) and its tritium (what the tank or a trip needs, what the hold has, where to buy the rest); community goals with their distance, where to buy and where to mine, and notifications when one starts or one you signed up for ends; the squadron's perks, tags, members, bank and carrier with the Frontier login; overlay panels for the carrier's jump countdown and your community goal contributions.

**New in 0.2.6**: all the running community goals, even without signing up (from Frontier's public list, with your contribution when you signed up); the fleet carrier's hold, commodity by commodity, with how its space is used; a Squadron page (your rank and its changes, squadron bank, leaderboard contributions, and with the Frontier login the tag, active members, founder and allegiance).

**Fixed in 0.2.5**: no more false "out of the FSD's range" alerts on the route (engineer upgrades, neutron/white dwarf boosts and FSD injection taken into account), and the right fuel figures with a guardian FSD booster.

**New in 0.2.4**: transparent overlays (only the outlined text shows over the game), with the background's opacity to set.

**New in 0.2.3**: in-game overlays for exploration (arrival in a system, sampling distance, route and fuel) and a second overlay with the current system's table.

**New in 0.2.2**: where to buy a module or a ship near you (Ctrl+K or the ship builder, with size, rating and mount), a welcome assistant on first launch, a diagnostic report for bug reports, the game's French names, and each version's source code attached to its release.

**New in 0.2.0**: a new interface; colonisation shopping lists (where to buy each resource, fewest stops, carrier cargo deducted, delivery pace); fleet carrier upkeep and estimated balance; earnings and trade pages; Spansh routes plotted in the app with the next system copied on arrival; quick search (Ctrl+K); missions and massacre stacks; Windows notifications.

</details>
