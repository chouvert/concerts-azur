# Concerts Azur

Agenda de deux sortes de concerts, publié sur https://chouvert.github.io/concerts-azur/ :

- **Côte d'Azur** : tous les concerts de musique dans les Alpes-Maritimes (06), toute l'année.
- **Été en France** : les gros concerts d'été (du 21 juin au 21 septembre inclus) de **rock (metal compris), d'électro et de reggae**, partout en France hors 06, avec une grosse tête d'affiche : concert de stade ou d'aréna, ou tête d'affiche d'un grand festival (Garorock, Beauregard, Main Square, Eurockéennes, Musilac, Vieilles Charrues, Motocultor, Lollapalooza Paris, Cabaret Vert, Delta Festival, Calvi on the Rocks, Festival de Nîmes (Arènes), No Logo, Écaussystème à Gignac (Lot), Reggae Sun Ska s'il a lieu l'été…).

Le Var (83) et les autres départements n'apparaissent que dans « Été en France ». L'interface range un concert en « Côte d'Azur » si sa salle a `dept` = "06", sinon en « Été en France ».

Site statique : `index.html` lit `concerts.json`. Aucune étape de build.

## Fichiers

- `index.html` : toute l'interface (style Spotify, filtres, fiches artistes, nouveautés, été en France). Ne pas la modifier pendant une mise à jour hebdomadaire.
- `concerts.json` : les données. C'est le seul fichier que la mise à jour hebdomadaire modifie.

## Format de `concerts.json`

```json
{
  "derniere_maj": "2026-12-09T07:00:00+01:00",   // ISO 8601, heure de Paris
  "lot_initial": "2026-12-06",                   // ne jamais changer
  "concerts": [{
    "id": "2027-03-17-beth-hart-nice",           // date-artiste-ville, kebab-case, unique
    "date": "2027-03-17",                        // AAAA-MM-JJ ; pour un festival, le jour où joue la tête d'affiche
    "heure": "20:00",                            // HH:MM ou null si inconnue
    "titre": "Quattro Tour",                     // nom de tournée, « Festival (dates) », ou null
    "artistes": ["beth-hart"],                   // clés de "artistes", tête d'affiche en premier
    "salle": "palais-nikaia",                    // clé de "salles"
    "genres": ["Blues", "Rock"],                 // union des genres des artistes
    "billetterie": "https://…",                  // lien de vente (voir règles)
    "ajoute_le": "2026-12-09"                    // date d'ajout, AAAA-MM-JJ
  }],
  "artistes": { "beth-hart": { "nom": "Beth Hart", "genres": ["Blues","Rock"], "bio": "…" } },
  "salles": { "palais-nikaia": { "nom": "Palais Nikaïa", "ville": "Nice", "dept": "06", "site": "https://www.nikaia.fr" } }
}
```

`dept` est le numéro du département de la salle, quel qu'il soit ("06", "29", "93"…).

Genres autorisés (l'interface les regroupe en familles ; un genre hors liste n'apparaît dans aucun filtre) :
Pop, Variété française, Chanson française, Rock, Metal, Ska, Punk, Rap, R&B, Musiques urbaines, Slam, Électro, Jazz, Soul, Funk, Blues, Gospel, Classique, Lyrique, Musique de film, Musiques du monde, Reggae, Folk, Hommage.

« NEW » : l'interface affiche le badge sur un concert dont `ajoute_le` est différent de `lot_initial` et date de 7 jours au plus avant `derniere_maj`. Il suffit donc de mettre `ajoute_le` au jour de la mise à jour pour chaque concert ajouté, et de mettre `derniere_maj` à jour.

## Mise à jour hebdomadaire (chaque mercredi)

1. Lis `concerts.json` en entier.
2. **Nettoyage** : supprime les concerts dont la date est passée (avant aujourd'hui). Supprime ensuite les artistes et les salles qui n'ont plus aucun concert.
3. **Recherche**, avec WebFetch puis WebSearch :
   - **Côte d'Azur (06)** : Songkick, zones https://www.songkick.com/metro-areas/28903-france-nice (pages `?page=2`…) et https://www.songkick.com/metro-areas/28857-france-cannes ; puis 3 à 5 recherches web courtes : festivals d'été du 06 (Nice Jazz Fest, Jazz à Juan, Big Reggae Festival, Nuits du Sud à Vence, Les Plages électroniques, Nuits carrées), annonces au Palais Nikaïa, au Palais des Festivals de Cannes, à Anthéa Antibes, à Allianz Riviera. Ne retiens que des **concerts de musique** dont la ville est dans le 06 (pas Monaco). Écarte l'humour, le théâtre, la danse, le cirque, la magie, les comédies musicales, les spectacles pour enfants et les soirées DJ de clubs et de plages privées sans artiste identifiable.
   - **Été en France** : 4 à 6 recherches web courtes sur les annonces de l'été à venir, par exemple « festivals été AAAA têtes d'affiche », « concert stade été AAAA », « festival reggae été AAAA », « festival électro été AAAA », « festival rock metal AAAA », et les grands festivals cités plus haut. Ne retiens que les dates du 21 juin au 21 septembre, hors 06, de rock/metal, d'électro ou de reggae, avec une tête d'affiche de premier plan. Une entrée par jour de festival où joue une tête d'affiche qui remplit ces critères : cette tête d'affiche en premier dans `artistes`, puis les autres noms rock/électro/reggae de ce jour ; `titre` = « Nom du festival (dates) ». N'ajoute pas les artistes d'autres genres (rap, pop…) du même jour.
4. **Ajout** : pour chaque concert absent de `concerts.json` (même date + même artiste + même ville = doublon) :
   - `ajoute_le` = date du jour ; `id` = `date-artiste-ville` (ajoute `-2` en cas de collision).
   - Crée l'artiste s'il n'existe pas : `nom`, `genres` (liste autorisée), `bio` = une phrase factuelle en français, écrite avec tes propres mots ; mets `null` si tu n'es pas sûr de l'identité de l'artiste.
   - Crée la salle si elle n'existe pas, avec son `dept` et son `site` officiel ou `null`.
   - `billetterie` : dans l'ordre de préférence, le lien direct de la billetterie officielle (site de la salle ou du festival, Ticketmaster, Fnac Spectacles, See Tickets, Weezevent, cannesticket.com…), sinon la page Songkick de l'événement (elle liste les vendeurs officiels), sinon le site officiel du festival ou l'article qui annonce la date. Jamais de site de revente (Viagogo, StubHub, TicketSwap…).
   - Renseigne `heure` et `titre` seulement si une source les donne.
5. **Concerts existants** : si une source indique qu'un concert est annulé, supprime-le. S'il est reporté, change sa date (sans toucher `ajoute_le`). Pour un jour de festival déjà présent, ajoute dans `artistes` les nouveaux noms rock/électro/reggae annoncés pour ce jour. Améliore au passage jusqu'à 15 liens `billetterie` qui pointent vers Songkick ou vers un article en les remplaçant par le lien direct de la billetterie officielle quand tu le trouves.
6. Mets `derniere_maj` à maintenant (heure de Paris), trie `concerts` par date puis heure, valide le JSON (`python3 -m json.tool concerts.json > /dev/null`) et vérifie que chaque `artistes[]` et `salle` d'un concert existe bien dans les dictionnaires.
7. Commit sur `main` avec le message « Mise à jour AAAA-MM-JJ : N ajout(s), M retrait(s) », `git pull --rebase` puis push.

N'invente jamais un concert, une date ou un lien : en cas de doute, n'ajoute pas.

## Résumé de fin de mise à jour

En français, court : « 🎵 N nouveau(x) concert(s) », puis une ligne par nouveauté (date, artiste, ville) — 15 lignes au plus, les plus connus d'abord, avec « ☀ » devant celles de « Été en France » —, puis « M concert(s) passé(s) ou annulé(s) retiré(s) » et le lien https://chouvert.github.io/concerts-azur/#/nouveautes. Sans nouveauté : « Aucun nouveau concert cette semaine. »
