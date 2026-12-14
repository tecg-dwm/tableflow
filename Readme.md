# Design d’applications mobiles — Le service en salle

## 1. Le contexte et la problématique

Douze personnes partagent une table au restaurant. Les plats et les boissons ont été ajoutés à une commande commune. Au moment de payer, les demandes se multiplient : une personne règle ses consommations, une autre paie pour sa famille, une troisième offre les boissons. Une bouteille a été partagée. Certains clients paient en espèces, d’autres par carte. L’un d’eux doit partir alors que les autres souhaitent encore commander.

Pour le personnel de salle, chaque demande doit pouvoir être traitée en conservant une compréhension claire de la situation : quelle table est concernée, quelles consommations ont été commandées, qu’est-ce qui a été réglé et que reste-t-il à payer ?

Cette difficulté commence dès la prise de commande. Il faut retrouver rapidement les bons produits, comprendre une demande formulée avec un nom différent de celui de la carte, gérer les quantités, corriger une erreur et reprendre son travail après une interruption.

Votre projet consiste à concevoir une application mobile qui accompagne le personnel dans ces situations.

## 2. Votre mission

Concevez une application mobile permettant au personnel de salle de gérer les tables, de prendre et de modifier les commandes, puis de répondre aux demandes de règlement des clients.

**L’application est exclusivement utilisée par le personnel du restaurant. Les clients ne l’utilisent pas.** Leurs commandes et leurs demandes sont transmises au personnel, qui effectue toutes les opérations dans l’application.

Votre proposition doit permettre de réaliser l’ensemble des missions et des situations décrites dans cet énoncé. Vous définissez l’organisation des informations, les flux, les écrans et les interactions qui vous semblent les plus adaptés.

Vous choisissez le type d’établissement et son identité : pizzeria, brasserie, restaurant de tapas, café, bar à cocktails avec petite restauration, etc. **L’établissement doit proposer de la nourriture et des boissons.** Ce choix doit se retrouver dans la carte, les contenus et l’interface de votre application.

## 3. Le cadre commun

### Les tables et les consommations

Une commande est associée à une table. Les demandes de règlement sont traitées à partir des consommations de cette table, de leurs quantités et des parts éventuellement partagées.

La prise de commande et le paiement ne doivent pas nécessiter de créer des profils de clients, de saisir leurs noms ou d’attribuer les consommations à des places. Une personne peut prendre en charge les consommations de plusieurs personnes ou un ensemble de produits, comme les boissons.

### Les fonctions considérées comme existantes

L’application s’appuie sur la caisse et le terminal de paiement du restaurant. Pour ce projet, on considère que :

- le personnel est déjà connecté à son espace de travail ;
- les produits, leurs informations et leurs prix sont disponibles ;
- la caisse calcule les montants, les éventuels ajustements automatiques et le rendu de monnaie ;
- le terminal fournit le résultat du paiement par carte ;
- la caisse génère et conserve le ticket correspondant à chaque règlement terminé.

Ces réponses peuvent être simulées dans votre prototype. Vous concevez la manière de demander, présenter et utiliser ces informations. Les prix affichés sont exprimés en euros et correspondent aux montants à payer.

Chaque règlement terminé s’accompagne de la remise du ticket correspondant au client. Le personnel doit ensuite pouvoir retrouver ce ticket et en remettre une copie.

### Les limites du projet

Le travail porte sur le service en salle. La création du catalogue dans un espace d’administration, les réservations, la gestion des stocks, la cuisine, la gestion du personnel et la comptabilité ne font pas partie des missions demandées.

Les corrections décrites concernent une commande ou une sélection avant son règlement. Les remboursements de consommations déjà réglées, les factures professionnelles et les contributions d’un montant libre sans choix de consommations ne sont pas demandés.

Sur une table partiellement réglée, les modifications concernent les consommations restant à payer. Les consommations déjà réglées restent consultables et ne sont ni modifiées ni remises à payer lors d’une modification de la commande.

## 4. Les missions et situations à prendre en charge

Les missions suivantes décrivent ce que le personnel doit pouvoir accomplir. Elles ne correspondent pas nécessairement à des écrans différents. Une même solution d’interaction peut servir plusieurs situations.

### Mission 1 — Prendre en charge une table et retrouver son service

Un groupe s’installe. Le personnel doit identifier la table concernée et commencer sa commande. D’autres tables sont déjà occupées et certaines ont commencé à régler leurs consommations.

L’application doit permettre de repérer une table, de comprendre son état et d’accéder à sa commande. Il doit être possible de distinguer une table disponible, une table en cours de service et une table dont une partie de la commande a été réglée.

Pendant le service, le personnel consulte une autre table, puis revient à la première. Il retrouve la bonne commande et les informations déjà enregistrées. Le contexte doit rester suffisamment clair pour éviter d’ajouter des produits ou d’enregistrer un règlement sur la mauvaise table.

Vous choisissez la manière de représenter les tables et leurs états.

### Mission 2 — Retrouver les produits demandés

Le personnel prend une commande. Un client demande une pizza quatre fromages. Un autre demande « la pizza aux anchois », alors que ce produit porte un autre nom dans la carte. Pour votre établissement, vous pouvez adapter cet exemple en conservant la difficulté : retrouver un produit à partir de sa composition plutôt que de son nom commercial.

Le catalogue doit permettre de parcourir la carte, de rechercher un produit par son nom complet ou partiel, et de retrouver les produits contenant un ingrédient mentionné dans leur description. Le personnel doit pouvoir limiter les produits affichés à une catégorie et les trier par nom ou par prix, dans l’ordre croissant ou décroissant.

La recherche et le filtre par catégorie doivent pouvoir être utilisés ensemble. Le personnel doit comprendre les critères actuellement appliqués, pouvoir les modifier et retrouver l’ensemble de la carte.

Pour identifier un produit et le distinguer des autres, les informations suivantes doivent être accessibles : son nom, sa catégorie, son prix et une description de sa composition. Vous décidez comment et à quel moment présenter ces informations.

Votre carte doit contenir plusieurs produits d’une même catégorie, des prix différents et au moins un produit dont le nom ne reprend pas l’ingrédient utilisé pour le rechercher. La nourriture et les boissons doivent toutes deux être présentes.

Une recherche ou une combinaison de critères peut ne produire aucun résultat. Cet état doit être compréhensible et permettre de poursuivre la recherche. Les articles déjà ajoutés à la commande sont conservés.

### Mission 3 — Constituer, vérifier et corriger une commande

À une même table, plusieurs personnes commandent des produits différents, tandis que d’autres choisissent le même produit. Le personnel doit pouvoir ajouter ces produits à la commande, définir leurs quantités et vérifier le contenu ainsi que le montant de la commande en cours.

Il continue ensuite à parcourir la carte pour ajouter des boissons. Le passage entre la recherche de produits et la consultation de la commande doit conserver le contexte de la table et les éléments déjà ajoutés.

Avant le règlement, une erreur est repérée : trois exemplaires d’un produit ont été ajoutés alors qu’il n’en fallait que deux. Un autre produit a été ajouté par erreur. Le personnel doit pouvoir corriger la quantité et retirer le produit concerné, en comprenant l’effet de ces modifications sur la commande.

Lorsqu’une ligne regroupe plusieurs exemplaires, leurs quantités doivent rester compréhensibles. Plus tard, le personnel devra notamment pouvoir faire régler deux exemplaires parmi les cinq présents dans la commande.

La commande doit également être compréhensible avant le premier ajout, lorsqu’elle est encore vide.

### Mission 4 — Reprendre et poursuivre le service

Après une première commande, la table demande une nouvelle tournée, puis des desserts ou des cafés. Entre-temps, le personnel a consulté d’autres tables.

Il doit pouvoir retrouver les consommations déjà commandées, ajouter de nouveaux produits et consulter le montant actualisé. Cette possibilité reste disponible lorsqu’un premier règlement a déjà été effectué sur la table.

Les nouvelles consommations rejoignent ce qui reste à régler. Les consommations déjà réglées et les montants déjà encaissés restent identifiables. Un ajout ne doit pas faire perdre le suivi des règlements précédents.

### Mission 5 — Répondre aux différentes demandes de règlement

Les situations suivantes doivent toutes pouvoir être réalisées. Elles peuvent se succéder sur une même table et utiliser des interactions communes.

#### Une personne règle l’ensemble de la table

Une personne invite les autres et règle la totalité de ce qui reste à payer. Le personnel doit pouvoir vérifier le montant concerné, effectuer le règlement et remettre le ticket correspondant.

Ce cas simple doit rester facile à réaliser, même si l’application permet aussi des répartitions plus complexes.

#### Chacun règle certaines consommations

Une personne demande à payer un plat et deux des cinq bières commandées. Une autre paie plusieurs plats et boissons pour sa famille.

Le personnel doit pouvoir prendre en charge exactement les articles et les quantités demandés. Il ne doit pas être nécessaire d’organiser le paiement de toute la table avant d’encaisser une première personne.

Après chaque règlement, les consommations encore à payer doivent rester compréhensibles, y compris lorsqu’une partie seulement des exemplaires d’un produit a été réglée.

#### Une personne offre les boissons

Un client souhaite régler toutes les boissons encore à payer. Certaines consommations de la table ont déjà été réglées.

Le personnel doit pouvoir identifier les boissons concernées et effectuer ce règlement. Les boissons déjà réglées ne doivent pas être comptées une seconde fois. La nourriture restante doit pouvoir être réglée ensuite selon les demandes des autres clients.

#### Une consommation est partagée

Une bouteille est répartie en trois parts égales entre trois règlements. Une entrée est partagée par moitié entre deux règlements.

Le personnel doit pouvoir associer une part de ces produits à un règlement, éventuellement avec d’autres consommations. Il doit comprendre quelle part est déjà réglée et quelle part reste à payer.

Une fois toutes les parts réglées, le produit ne doit plus apparaître comme restant à payer.

#### Une personne part avant les autres

Une personne souhaite régler ses consommations, ainsi que sa part d’une bouteille, puis quitter le restaurant. Les autres poursuivent leur repas et commandent ensuite de nouveaux produits.

Le personnel doit pouvoir terminer ce règlement tout en maintenant la table en cours de service. Il doit ensuite retrouver la commande, la compléter et encaisser les autres clients.

#### Les moyens de paiement varient

Le prototype doit couvrir le paiement par carte, le paiement en espèces et la combinaison des deux pour un même règlement.

En espèces, le personnel doit pouvoir indiquer le montant reçu et comprendre la monnaie à rendre. Dans un règlement combiné, il doit pouvoir suivre ce qui a déjà été encaissé et ce qui reste à régler.

Les calculs sont fournis par la caisse. Votre interface doit présenter les montants de manière cohérente et distinguer le montant dû, le montant reçu et, lorsque c’est nécessaire, le rendu de monnaie.

### Mission 6 — Corriger une demande et reprendre un paiement

Une personne commence à indiquer ce qu’elle souhaite régler, puis corrige sa demande avant le paiement. Le personnel doit pouvoir ajuster les consommations concernées sans recommencer toute l’opération ni perdre le contexte de la table.

Lors d’un paiement par carte, le terminal indique d’abord que le paiement est en cours, puis qu’il est refusé. L’application doit distinguer ces états d’un paiement réussi. Le refus ne doit pas être présenté comme un montant encaissé.

Le personnel peut relancer un paiement ou choisir un autre moyen de règlement. Les consommations concernées doivent rester identifiables.

Dans une variante de cette situation, une partie du montant a déjà été encaissée en espèces lorsque le paiement par carte du solde est refusé. La somme reçue en espèces reste enregistrée : seule la partie encore due doit être réglée.

### Mission 7 — Terminer la table et retrouver les règlements

Lorsque toutes les consommations ont été réglées, le personnel doit pouvoir constater qu’il ne reste rien à payer et terminer le service de la table. Celle-ci peut ensuite accueillir de nouveaux clients avec une nouvelle commande.

Les règlements précédents ne doivent pas être perdus. Le personnel doit pouvoir retrouver les montants encaissés, les moyens de paiement utilisés, les consommations ou parts concernées et les tickets associés. Il doit notamment pouvoir retrouver et remettre une copie d’un ticket déjà délivré.

La nouvelle commande d’une table réutilisée doit être clairement distinguée de celle du service précédent.

## 5. Rechercher des solutions et travailler avec des kits

Vous devez travailler à partir d’un ou plusieurs kits d’interface et rechercher des références utiles aux problèmes posés par le projet.

Constituez un **moodboard**. Il doit montrer comment vos recherches alimentent les solutions que vous explorez : retrouver un produit, gérer des quantités, suivre une commande, comprendre des montants ou reprendre un paiement après un refus, par exemple.

Chaque référence retenue comprend sa source et une courte annotation expliquant le problème auquel elle répond, ce qui vous paraît pertinent et l’utilisation ou l’adaptation envisagée dans votre application.

Présentez les kits utilisés, les composants sur lesquels vous vous appuyez et les adaptations importantes que vous réalisez. Les éléments issus de vos références et de vos kits doivent pouvoir être identifiés.

Vous êtes libres d’organiser cette planche selon les problèmes rencontrés pendant la conception. Elle peut évoluer au fil de votre travail. Sa pertinence tient au lien entre les références et vos décisions.

L’utilisation d’un kit ne détermine pas à votre place l’organisation de l’application. Vous devez choisir les composants adaptés aux situations, vérifier leurs différents états et assurer la cohérence de l’ensemble.

## Annexe — Mise en situation commune : une table de douze

Cette mise en situation doit pouvoir être réalisée dans votre prototype. Elle combine les situations déjà décrites et fournit une base chiffrée pour vérifier la continuité de la commande et des règlements. Elle décrit des événements du service ; vous choisissez les interactions qui permettent de les traiter.

Vous pouvez adapter les produits à votre établissement en conservant les quantités, les montants et les difficultés de cette mise en situation. Cette commande constitue un extrait de votre carte, pas son contenu complet.

Cette mise en situation complète les missions de l’énoncé. Les autres cas annoncés, notamment la recherche sans résultat, la correction d’une quantité et le règlement de deux exemplaires parmi cinq, doivent également pouvoir être réalisés.

### La commande initiale

| Produit                                                             | Quantité | Prix unitaire |   Montant |
| ------------------------------------------------------------------- | -------: | ------------: | --------: |
| Pizza quatre fromages                                               |        4 |          16 € |      64 € |
| Pizza « La Napolitaine », dont la description mentionne les anchois |        3 |          15 € |      45 € |
| Burger maison                                                       |        3 |          18 € |      54 € |
| Plat du jour                                                        |        2 |          20 € |      40 € |
| Entrée à partager                                                   |        1 |          12 € |      12 € |
| Bière                                                               |        5 |           5 € |      25 € |
| Limonade maison                                                     |        3 |           4 € |      12 € |
| Bouteille d’eau                                                     |        2 |           6 € |      12 € |
| Bouteille de vin                                                    |        1 |          30 € |      30 € |
| **Total initial**                                                   |          |               | **294 €** |

### Les événements du service

1. Une personne part. Elle règle une pizza quatre fromages, un tiers de la bouteille de vin et la moitié de l’entrée partagée : **32 € par carte**.
2. Une autre personne règle une pizza « La Napolitaine », un tiers de la bouteille et l’autre moitié de l’entrée : **31 € en espèces**. Elle remet 40 € ; la caisse indique **9 € à rendre**.
3. Une troisième personne règle un burger et le dernier tiers de la bouteille : **28 €**. Elle paie d’abord **10 € en espèces**. Le paiement des **18 € restants par carte est refusé**, puis un nouvel essai réussit. Les 10 € déjà reçus doivent être conservés pendant la reprise.
4. Une personne offre **toutes les boissons encore à payer : 49 €**. La bouteille de vin a déjà été entièrement réglée et n’est donc pas reprise dans ce montant.
5. La table commande ensuite **trois desserts à 7 € et quatre cafés à 3 €**, soit **33 € supplémentaires**. Le montant total de la commande passe à **327 €**.
6. Une personne règle pour plusieurs convives **deux pizzas quatre fromages et un plat du jour : 52 €**.
7. Une dernière personne prend en charge **tout ce qui reste à payer : 135 €**. Le service de la table peut être terminé et les tickets restent accessibles.

### Les montants à retrouver

Les valeurs ci-dessous correspondent aux étapes terminées. Pendant le refus de carte de l’étape 3, seuls les 10 € reçus en espèces s’ajoutent aux règlements précédents.

| Après l’événement                | Total de la commande | Total encaissé | Reste à payer |
| -------------------------------- | -------------------: | -------------: | ------------: |
| Commande initiale                |                294 € |            0 € |         294 € |
| 1 — Départ anticipé              |                294 € |           32 € |         262 € |
| 2 — Deuxième règlement           |                294 € |           63 € |         231 € |
| 3 — Paiement combiné terminé     |                294 € |           91 € |         203 € |
| 4 — Boissons restantes réglées   |                294 € |          140 € |         154 € |
| 5 — Desserts et cafés ajoutés    |                327 € |          140 € |         187 € |
| 6 — Règlement de plusieurs plats |                327 € |          192 € |         135 € |
| 7 — Dernier règlement            |                327 € |          327 € |           0 € |
