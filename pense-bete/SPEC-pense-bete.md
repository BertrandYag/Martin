# Rubrique « Agenda & Pense-bête » — spec fonctionnelle

> Demande de Martin, décembre 2026. Nom définitif à choisir plus tard (pistes : « Mise en tête », « L'Ardoise », « La Pique », « Ça marche ! »). Prototype cliquable : `prototype-pense-bete.html`, dans la DA de l'appli (Poppins, pilules vert foncé, cercles à cocher, barre micro + « + »).

## 1. Le besoin

En cuisine et en salle, on a sans arrêt des choses à ne pas oublier qui ne sont ni de la mise en place ni des commandes : « rappeler le plombier avant le 23/03 », « appeler la banque demain », « relancer Racé pour la facture », « changer le joint du frigo ». Aujourd'hui ça finit sur un bout de papier, un post-it ou dans la tête du chef.

Le Pense-bête est le **carnet pro de la cuisine et du restaurant** : on note, **surtout à la voix**, BalaBala comprend la date et **le rappelle sur le tableau de bord** le moment venu.

## 1 bis. Agenda : les rendez-vous au même endroit

La rubrique réunit **l'agenda (les rendez-vous)** et **le pense-bête (les choses à faire)**, saisis de la même façon, à la voix.

- **Un rendez-vous** = une date + une **heure** (ou « journée »), et en option « avec qui / où ». Exemples : « RDV comptable jeudi à 15h », « livraison chambre froide demain 8h30 », « réunion d'équipe lundi 14h », « visite de l'hygiène le 12/01 à 10h ».
- BalaBala reconnaît un rendez-vous dès qu'il y a une **heure** (`15h`, `8h30`, `14:00`, `à midi`) ou un mot comme **RDV, rendez-vous, réunion, rencontre, visite, entretien**. Sinon c'est un pense-bête.
- Depuis l'onglet Agenda, un texte sans date est placé sur le jour sélectionné.
- **Onglet Agenda** : bande des 21 prochains jours (comme le planning), un point orange sous les jours chargés ; pour le jour choisi, les rendez-vous triés par heure (heure dans une pastille verte à gauche) **et les pense-bêtes qui tombent ce jour-là** ; puis « À venir ».
- Détail d'un rendez-vous : texte, date, heure, avec qui / où, notification, visible par moi / toute l'équipe, supprimer.
- **Notification d'un rendez-vous** : **1 h avant** (par défaut quand il y a une heure), 30 min avant, la veille, ou pas de rappel. Même question à l'ajout : « 🔔 On te le rappelle ? Oui / Non » avec l'heure exacte (« 1 h avant (14h00) »).
- **Tableau de bord** : carte **« Agenda du jour »** (rendez-vous du jour avec l'heure) au-dessus de « À ne pas oublier ».
- Plus tard : synchronisation avec le calendrier du téléphone (Apple / Google), et lien avec les Contacts (« avec le comptable » → numéro).

## 2. Saisie — la voix d'abord

- Barre du bas identique aux autres rubriques : champ « Noter un pense-bête… », **micro**, « + ».
- On dit ou on tape une phrase naturelle. BalaBala en tire :
  - **le texte** : « Rappeler le plombier » ;
  - **la date** : `23/03`, `23/03/27`, `23/03/2027`, `aujourd'hui`, `ce soir`, `demain`, `après-demain`, `lundi` … `dimanche` (le prochain), `dans 3 jours`, `dans 2 semaines` ;
  - **le type** : « avant le … » (échéance) ou « le … » (jour précis) ;
- Date sans année déjà passée cette année → l'année suivante.
- Rappel par défaut : la veille pour « avant le », le jour même pour « le ».
- Un toast confirme : « Noté · Rappeler le plombier · Avant le 23/03 · rappel la veille ». Tout est corrigible.
- En V1 l'analyse peut se faire avec des règles simples (comme le prototype) ; en V2 par l'IA, comme la dictée des autres modules.

## 3. Écran

- En-tête habituel, date du jour + « Aujourd'hui » en vert.
- Pilules : `À faire (n)` · `Faits (n)` · `Accueil` (aperçu de la carte du tableau de bord).
- **À faire**, groupé et trié par date :
  - **En retard** (rouge) : date dépassée ;
  - **Aujourd'hui** (orange) ;
  - **Bientôt** (jaune) : le rappel est atteint mais la date pas encore ;
  - **Plus tard** (bleu) ;
  - **Sans date** (gris).
- Chaque ligne : **cercle à cocher = fait** (même geste que la mise en place), le texte, et dessous « Avant le 23/03 », « Demain », « En retard · le 18/12 »… Une flèche › ouvre le détail.
- Détail : modifier le texte ; **Le / Avant le / Sans date** ; date au calendrier ; **Me le rappeler** : le jour même, la veille, 1 semaine avant ; **Visible par** : Moi / Toute l'équipe ; Supprimer (double toucher pour confirmer).
- **Faits** : historique avec qui l'a fait et quand (« ✓ Martin · 19/12 22:10 ») ; toucher le cercle remet la tâche à faire.

## 4. Tableau de bord

- Carte **« À ne pas oublier »** sur l'accueil de BalaBala, avec un compteur.
- Elle affiche les pense-bêtes **en retard, du jour et dont le rappel est atteint**, avec une pastille de couleur et l'échéance.
- Toucher une ligne ouvre le pense-bête dans la rubrique.
- Si rien d'urgent : « Rien d'urgent aujourd'hui. »

## 5. Rappels

- V1 : affichage sur le tableau de bord + pastille sur l'icône de la rubrique.
- V2 : **notification push** à l'heure du rappel (ex. 9 h, réglable), et rappel vocal à l'ouverture de l'appli (« Martin, n'oublie pas : rappeler le plombier avant lundi »).
- Lien futur avec **Contacts** : si le texte cite un contact (« plombier », « Racé »), proposer le bouton Appeler / Écrire directement dans le pense-bête.

## 5 bis. Notifications

Principe : **le jour où il faut appeler, bam, une notification**.

**À chaque note ajoutée, BalaBala demande : « 🔔 On te le rappelle ? Oui / Non »**, avec le moment prévu (ex. « la veille (22/03) à 9h »).
- **Oui** : notification programmée (la veille pour « avant le … », le jour même pour « le … » ; une note sans date est rappelée demain).
- **Non** : la note est gardée, sans notification.
- Modifiable ensuite sous la flèche : Le jour même / La veille / 1 semaine avant / Pas de rappel. Une cloche 🔔 sur la ligne indique qu'une notification est prévue.
- À la voix, la question peut être posée et répondue à la voix (« oui » / « non »).

La notification (push sur le téléphone, via APNs / FCM) :
- arrive à **l'heure du rappel** réglée par le chef (9 h par défaut) ;
- texte : « N'oublie pas : Rappeler le plombier — avant demain » ou « En retard : … » ;
- **actions directes** : **Fait** (coche la note), **Demain** (reporte), **Ouvrir**.

Réglages (cloche en haut à droite de la rubrique, avec un badge du nombre de choses à faire) : rappels oui / non et heure ; **résumé du matin** (une notification avec tout ce qui est à faire dans la journée, 10 h par défaut) ; **notes de l'équipe** ; **relance des retards** chaque jour.

Le prototype simule la notification par une bannière en haut de l'écran : une page web ne peut pas envoyer de vraies notifications.

## 6. Données

`pense_bete` : id, etablissement_id, **genre (`tache` / `rdv`)**, texte, **heure (rdv)**, **avec (rdv)**, type (`le` / `avant` / `sans_date`), date, rappel (tâche : `jour` / `veille` / `semaine` / `aucun` ; rdv : `1h` / `30min` / `veille` / `aucun`), visibilite (`moi` / `equipe`), cree_par, cree_le, fait (bool), fait_par, fait_le.

- `moi` : visible seulement par son auteur ; `equipe` : visible par toute la brigade, et chacun peut le cocher.

## 7. Critères d'acceptation V1

- [ ] Ajouter un pense-bête à la voix et au clavier, avec date, type et type compris automatiquement.
- [ ] Groupes En retard / Aujourd'hui / Bientôt / Plus tard / Sans date.
- [ ] Cocher = fait, avec historique ; décocher possible.
- [ ] Détail modifiable (texte, date, rappel, visibilité), suppression.
- [ ] Question « On te le rappelle ? Oui / Non » à chaque ajout, notification push à l'heure réglée avec actions Fait / Demain / Ouvrir.
- [ ] Rendez-vous reconnus (heure ou mot « RDV… »), onglet Agenda avec bande de jours, notification 1 h avant par défaut.
- [ ] Cartes « Agenda du jour » et « À ne pas oublier » sur le tableau de bord.
- [ ] DA identique aux autres rubriques.
