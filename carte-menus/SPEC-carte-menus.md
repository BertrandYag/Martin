# Rubrique « Carte & Menus » — spec fonctionnelle

> Demande de Martin, décembre 2026. Prototype cliquable dans ce dossier : `prototype-carte-menus.html`. Il reprend la DA actuelle de l'appli (Poppins, fond gris clair, pilules vert foncé, cercles à cocher, barre micro + bouton « + » en bas) : à ouvrir sur téléphone ou dans un navigateur.

## 1. Le problème

À Panaille, la carte change chaque semaine. Aujourd'hui :
- on tape la carte dans les notes de l'iPhone ;
- on ajoute les allergènes à la main ;
- on la copie-colle dans le groupe WhatsApp de l'équipe ;
- rien n'est archivé, donc on ne retrouve pas ce qu'on a servi il y a un mois.

## 2. Principe n° 1 : le chef est libre

Chaque chef compose ses menus à sa façon. **BalaBala n'impose aucune structure** : ni le rythme, ni les sections, ni la façon dont le client choisit, ni la façon d'afficher les prix. L'appli propose des valeurs par défaut (Entrées / Plats / Desserts, à la semaine, prix par plat) que le chef peut toutes modifier, carte par carte. Ses derniers réglages deviennent ses valeurs par défaut.

## 2 bis. L'objectif

Une nouvelle rubrique **Carte & Menus** qui permet de :
1. **créer** une carte ou un menu, à la voix ou au clavier ;
2. **renseigner les allergènes** de chaque plat, validés par le chef ;
3. **communiquer** la carte à la salle et à la cuisine (WhatsApp pour l'instant) ;
4. **archiver** toutes les cartes et menus (jour, semaine, mois, événement) pour les retrouver et les réutiliser.

## 3. Modèle de données

**Carte**
| Champ | Type | Notes |
|---|---|---|
| id | uuid | |
| etablissement_id | uuid | une carte appartient à une cuisine |
| type | texte libre | ex. « Carte », « Menu du jour », « Menu groupe », « Menu dégustation » |
| service | enum | `dejeuner`, `diner`, `dejeuner_et_diner` ; affiché sous le titre et dans le message envoyé |
| rythme | enum | `date` (une date ou une période choisie au calendrier : du … au …), `jour`, `semaine`, `mois`, `saison`, `evenement`, `sans_date` |
| titre | texte | rempli automatiquement à partir des dates : « Du 21 au 26 déc. », « Le 12 déc. » ; modifiable (« Le 12 déc. · Menu groupe TLB ») |
| date_debut / date_fin | date, nullable | vides si rythme `sans_date` ; `service` : date + midi/soir |
| sections | liste ordonnée {nom, ordre, choix_client, nb_a_choisir?} | **sections libres** créées, renommées, réordonnées, supprimées par le chef ; `choix_client` = `au_choix` (le client choisit parmi les plats) ou `impose` (plat unique servi à tous) ; `nb_a_choisir` optionnel (ex. « 2 entrées au choix parmi 4 ») |
| mode_prix | enum | `plat`, `menu`, `les_deux`, `aucun` (voir § 6) |
| formules | liste de références vers « Mes formules » (copie figée {libellé, prix} à l'envoi) | ex. « Entrée + Plat + Dessert — 32 € », « Menu dégustation 6 temps — 65 € », « Supplément fromage — +4 € » ; utilisé si mode `menu` ou `les_deux` |
| statut | enum | `brouillon`, `envoyee`, `archivee` |
| envoyee_le / envoyee_par | datetime / user | |
| cree_par, cree_le, modifie_le | | |

**Plat de la carte**
| Champ | Type | Notes |
|---|---|---|
| id | uuid | |
| carte_id | uuid | |
| section | ref | une des sections de la carte |
| ordre | int | |
| nom | texte | |
| description | texte | optionnel |
| prix | texte | optionnel et libre : « 9 € », « +6 € » (supplément), « selon arrivage », « 45 € pour 2 » |
| recette_id | uuid, nullable | lien vers une fiche du module **Recettes** |
| allergenes | liste d'enum | les 14 allergènes réglementaires (§ 5) |
| source_allergenes | enum | `fiche_recette`, `ia`, `manuel` |
| allergenes_valides | bool | |
| valide_par / valide_le | user / datetime | traçabilité |

## 4. Écrans (voir prototype)

**En-tête** : identique aux autres rubriques (☰, titre « Carte & Menus », profil).

**Barre de date** : flèches ‹ › pour passer d'une carte à la précédente ou la suivante, icône calendrier pour sauter à une date, sous-titre vert « En cours » ou gris « Bibliothèque · type ». Le menu ⋮ ouvre les **réglages de la carte** : nom, rythme, sections (ajouter, renommer, supprimer, « Au choix » / « Imposé »), mode de prix, formules.

**Pilules** : `Carte (n plats)` / `Bibliothèque de menus (n)`.

**Vue Carte**
- **Écran épuré** : chaque plat tient sur une ligne (cercle, nom, prix, petite flèche ›). Description, allergènes, origine et « Modifier les allergènes » s'affichent seulement en touchant la flèche (ou le nom). Aucun texte d'aide permanent à l'écran.
- Pilule « Allergie client ▾ » repliée par défaut ; elle déplie les 14 allergènes. Si le serveur touche « Fruits à coque », les plats qui en contiennent passent en rouge (« Contient : Fruits à coque ») et les autres affichent « ✓ Sans fruits à coque ». C'est l'outil de la salle pendant le service.
- Bloc **Formules** si le mode de prix l'affiche.
- Plats groupés par les sections du chef (pastille de couleur + compteur, comme les postes de la mise en place), avec l'étiquette « au choix » ou « imposé ». Toucher une section la choisit pour la barre d'ajout (« Ajouter en Fromage… »).
- Chaque plat : **cercle à gauche = allergènes validés par le chef** (même geste que cocher une tâche) ; cercle orange = à valider.
- Détail déplié d'un plat non validé : allergènes suggérés en orange et lien « Modifier les allergènes » (grille des 14 allergènes à cocher).
- Bouton **Envoyer à l'équipe** en bas de liste.
- Barre du bas comme partout : champ « Ajouter en Plats… », micro, « + ».

**Vue Bibliothèque de menus**
- Recherche « Chercher un plat… » : filtre les cartes qui contiennent ce plat et affiche le plat trouvé en orange (« quand est-ce qu'on a fait la joue de bœuf ? »). Recherche insensible aux accents.
- Liste groupée par mois, avec type, nombre de plats et bouton **Reprendre**.
- Toucher une carte l'ouvre en lecture seule ; bouton « Reprendre cette carte » pour la copier dans la carte en cours.

## 5. Allergènes — règles

- La liste est fixe : les 14 allergènes réglementaires (Gluten, Crustacés, Œufs, Poissons, Arachides, Soja, Lait, Fruits à coque, Céleri, Moutarde, Sésame, Sulfites, Lupin, Mollusques).
- **Ordre de priorité** pour remplir les allergènes d'un plat :
  1. le plat est relié à une fiche **Recettes** → on reprend les allergènes de la fiche, déjà validés (`source = fiche_recette`) ;
  2. sinon, l'IA propose des allergènes à partir du nom, de la description et des ingrédients dictés (`source = ia`, `allergenes_valides = false`) ;
  3. le chef peut toujours corriger à la main (`source = manuel`).
- **Toute modification remet `allergenes_valides` à false.**
- **On ne peut pas envoyer une carte qui contient un plat non validé** : le bouton Envoyer affiche « n plats à valider » et fait défiler jusqu'au premier.
- L'IA ne valide jamais seule : c'est le restaurant qui est responsable de l'information allergènes donnée au client. On garde `valide_par` / `valide_le`.
- Si l'IA rapproche un plat dicté d'une fiche recette existante (même nom ou presque), proposer « Relier à la fiche “Joue de bœuf braisée” ? ».

## 6. Liberté du chef : rythme, composition, choix du client, prix

**Rythme** : à une date précise ou une période choisie au calendrier (du … au …), au jour, à la semaine, au mois, à la saison, pour un événement, ou sans date (carte permanente). L'archivage suit le rythme choisi.

**Service** : déjeuner, dîner, ou les deux. Une même période peut avoir une carte du déjeuner et une carte du dîner différentes.

**Composition** : sections libres. Exemples à supporter : Entrées / Plats / Desserts ; Entrée / Plat / Fromage / Dessert ; « À partager », « Pour 2 », « Le marché du jour » ; menu dégustation en 6 temps imposés ; menu unique sans choix.

**Choix du client**, par section : au choix parmi les plats, ou imposé. Option « nombre à choisir ».

**Prix** : rien n'est imposé. Réglage par carte, dans le menu ⋮ :
- `plat` : prix affiché à côté de chaque plat ;
- `menu` : seulement les formules (« Entrée + Plat + Dessert 32 € ») ;
- `les_deux` ;
- `aucun` : pas de prix (utile pour un menu groupe déjà vendu).

Le prix d'un plat est un texte libre (supplément « +6 € », « selon arrivage », prix pour 2). Les formules ont un libellé et un prix libres.

**Mes formules (enregistrées pour le compte)** : la plupart des chefs gardent les mêmes formules et les mêmes prix, souvent sur plusieurs gammes (ex. menu à 32 € et menu à 46 €). Chaque formule créée est enregistrée automatiquement dans la bibliothèque de formules de la cuisine (`formule` : id, etablissement_id, libellé, prix). Sur une nouvelle carte, toutes les formules enregistrées sont cochées d'office ; le chef décoche celles qu'il ne sert pas cette fois. Modifier une formule (ex. passer de 32 à 34 €) la met à jour pour les cartes suivantes, sans toucher aux cartes déjà dans la bibliothèque de menus (on y garde une copie figée). Reprendre une ancienne carte ajoute ses formules à « Mes formules » si elles n'y sont pas.

Les derniers réglages choisis (rythme, sections, mode de prix, formules) deviennent les valeurs par défaut de la cuisine pour la carte suivante.

## 7. Saisie à la voix

Le chef dicte, l'IA structure. Exemples à gérer :
- « Carte de la semaine du 21 décembre. Entrées : velouté de potimarron noisettes, 9 euros ; œuf parfait champignons, 10 euros. Plats : … Formule entrée plat dessert 32 euros. » → crée la carte complète ;
- « Ajoute en dessert : pain perdu brioché, caramel, glace vanille, 8 euros » → ajoute un plat dans la section qui correspond, ou la crée si elle n'existe pas ;
- « Ajoute une section fromage, imposée » → crée la section ;
- « Menu du jour : soupe de légumes, blanquette, flan, 19,50 » → crée un menu du jour.

Après chaque dictée : récapitulatif à l'écran, plats ajoutés en état « à valider ». Même moteur que la dictée des autres modules.

## 8. Envoi à l'équipe

La salle n'a pas de compte BalaBala pour l'instant.

**V1 (à faire maintenant)** — bouton « Envoyer à l'équipe » qui ouvre une feuille avec :
- l'aperçu du message, avec **le prix des formules tout en haut**, juste sous le titre et le service, puis les plats, formaté pour WhatsApp (gras `*…*`, italique `_…_`, une ligne ⚠️ allergènes sous chaque plat) ;
- **Partager sur WhatsApp** : feuille de partage native du téléphone, ou lien `https://wa.me/?text=…`. L'utilisateur choisit le groupe ;
- **Copier le texte** ;
- **PDF salle** : la carte + un tableau plats × 14 allergènes, à imprimer ou à afficher en salle.

Après l'envoi : statut `envoyee`, date et auteur enregistrés.

**V2 (à étudier)** — connecter le groupe WhatsApp de l'équipe pour envoyer en un geste, comme les commandes fournisseurs. À vérifier côté technique : ce que permet l'API WhatsApp Business pour les groupes (numéro professionnel, conditions et coût par message). Si ce n'est pas faisable simplement, on garde la V1.

**V3 (plus tard)** — comptes « salle » en lecture seule : la carte en cours et le filtre allergie directement dans l'appli, avec une notification à chaque nouvelle carte.

## 9. Archivage

- Une carte passe en `archivee` automatiquement quand sa `date_fin` est dépassée, ou quand une nouvelle carte du même type est envoyée. Une carte `sans_date` reste active jusqu'à ce que le chef la remplace.
- Les cartes archivées sont en lecture seule. On ne supprime rien par défaut : c'est l'historique de la cuisine.
- **Reprendre** copie les sections, tous les plats, prix, formules et allergènes dans une nouvelle carte en brouillon. Les allergènes restent validés seulement s'ils viennent d'une fiche recette ; sinon ils repassent « à valider ».
- Plus tard : statistiques (plats les plus servis, saisonnalité) et lien avec le calendrier des produits de saison et le food cost du module Factures.

## 10. Critères d'acceptation V1

- [ ] Créer une carte au clavier et à la voix, avec sections, plats, prix et formules.
- [ ] Rythme, sections (libres, au choix / imposé), mode de prix et formules réglables par carte ; rien d'imposé.
- [ ] Les allergènes viennent de la fiche recette si le plat y est relié, sinon ils sont suggérés puis validés d'un geste.
- [ ] Impossible d'envoyer tant qu'un plat n'est pas validé.
- [ ] Filtre « allergie client » fonctionnel sur la carte en cours et sur la bibliothèque de menus.
- [ ] Envoi : partage WhatsApp, copie du texte et PDF salle.
- [ ] Navigation ‹ › entre les cartes, bibliothèque de menus groupée par mois, recherche par plat, bouton Reprendre.
- [ ] DA identique aux autres rubriques (Poppins, pilules, cercles, barre du bas).
