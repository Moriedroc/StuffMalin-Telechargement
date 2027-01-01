# Stuff Malin

[English](README.md) | **Français**

**Tu fais peu ou pas de donjons ? Équipe-toi à l'hôtel des ventes.**

Add-on pour **WoW Forever**, pour les joueurs qui font peu ou pas de donjons : il trouve à l'hôtel des ventes les armes, armures et bijoux meilleurs que ceux que tu portes.

## [⬇ Télécharger Stuff Malin 1.7.0](https://github.com/Moriedroc/StuffMalin-Telechargement/raw/main/StuffMalin.zip)

## Ce qu'il fait

- Compare les pièces en vente à ton équipement et affiche la meilleure pour chaque emplacement.
- Ouvre la liste des meilleures pièces d'un emplacement, pour comparer et prendre celle que tu préfères.
- Tient compte de ton niveau, de ta classe, de ton budget et de ton style de jeu (mêlée, agilité, lanceur de sorts, soigneur, tank).
- Ne propose que les armes que ton personnage sait manier, et te prévient si ta compétence est faible.
- Écarte les objets que tu ne peux pas utiliser (métier, classe ou réputation requis).
- Affiche le gain de chaque pièce en points, et cache les améliorations minuscules.
- Montre les reliques en vente pour les chamans, paladins et druides, avec leur effet.
- Un petit plus : montre le meilleur butin de donjon pour ton personnage, avec le boss et le donjon (avec l'add-on gratuit [Dungeon Journal](https://www.curseforge.com/wow/addons/dungeonjournal) d'Exehn).
- Fait le bilan de ce que tu gagnes et perds si tu achètes tout.
- Se règle avec quelques questions simples, sans chiffre à taper. Des réglages avancés permettent de choisir la valeur de chaque caractéristique.
- Fonctionne seul, ou avec Auctionator s'il est installé.

L'add-on n'achète rien à ta place : c'est toujours toi qui valides. L'interface est en français, anglais ou allemand, selon la langue du jeu.

## Installation

1. Télécharge `StuffMalin.zip`.
2. Extrais-le dans `World of Warcraft\_forever_\Interface\AddOns`.
   Tu dois obtenir `AddOns\StuffMalin\StuffMalin.toc`, sans dossier StuffMalin en double.
3. Ferme complètement WoW et relance-le.

**Mise à jour :** télécharge le nouveau zip et remplace l'ancien dossier `StuffMalin`, puis refais un scan. Tes réglages sont gardés.

## Utilisation

1. Ouvre l'hôtel des ventes : la fenêtre s'affiche toute seule.
2. Clique sur **Scanner** et laisse l'hôtel des ventes ouvert jusqu'à la fin. Le jeu impose 15 minutes entre deux scans.
3. Choisis un onglet : **Armures et anneaux** ou **Armes et bijoux**. L'onglet **Donjons** montre quoi viser en donjon. L'onglet **Réglages** te demande comment tu joues. Pour les réglages avancés, voir le [guide des réglages](GUIDE.fr.md).
4. Clique sur **Chercher** pour trouver une pièce, ou sur **Choix** pour voir les autres bonnes pièces de l'emplacement.

| Commande | Effet |
|---|---|
| `/stuff` | Ouvre ou ferme la fenêtre |
| `/stuff test` | Affiche les bonus lus sur ton équipement |
| `/stuff reset` | Oublie les pièces que tu as choisies et revient aux pièces conseillées |

## Limites

- Les prix datent du dernier scan : une pièce peut déjà être vendue.
- Les effets spéciaux (« Utiliser », « Chances quand vous touchez ») ne sont pas comptés. Les reliques sont montrées avec leur effet, mais pas classées.
- La vitesse des armes est affichée, mais ne compte pas dans le choix.

## Un problème ?

Ouvre un ticket dans l'onglet **Issues**, avec une capture de l'erreur et le résultat de `/stuff test`.

## Licence

© 2026 Moriedroc, tous droits réservés. Utilisation personnelle gratuite, republication interdite sans accord : voir [LICENCE.txt](LICENCE.txt).
