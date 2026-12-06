# Concerts Azur

Agenda des concerts dans les Alpes-Maritimes (06) et le Var (83), publié sur https://chouvert.github.io/concerts-azur/.
Site statique : `index.html` lit `concerts.json`. Aucune étape de build.

## Fichiers

- `index.html` : toute l'interface (style Spotify, filtres, fiches artistes, nouveautés). Ne pas la modifier pendant une mise à jour hebdomadaire.
- `concerts.json` : les données. C'est le seul fichier que la mise à jour hebdomadaire modifie.

## Format de `concerts.json`

```json
{
  "derniere_maj": "2026-12-09T07:00:00+01:00",   // ISO 8601, heure de Paris
  "lot_initial": "2026-12-06",                   // ne jamais changer
  "concerts": [{
    "id": "2027-03-17-beth-hart-nice",           // date-artiste-ville, kebab-case, unique
    "date": "2027-03-17",                        // AAAA-MM-JJ (date de début pour un festival)
    "heure": "20:00",                            // HH:MM ou null si inconnue
    "titre": "Quattro Tour",                     // nom de tournée/festival, ou null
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

Genres autorisés (l'interface les regroupe en familles ; un genre hors liste n'apparaît dans aucun filtre) :
Pop, Variété française, Chanson française, Rock, Metal, Ska, Punk, Rap, R&B, Musiques urbaines, Slam, Électro, Jazz, Soul, Funk, Blues, Gospel, Classique, Lyrique, Musique de film, Musiques du monde, Reggae, Folk, Hommage.

« NEW » : l'interface affiche le badge sur un concert dont `ajoute_le` est différent de `lot_initial` et date de 7 jours au plus avant `derniere_maj`. Il suffit donc de mettre `ajoute_le` au jour de la mise à jour pour chaque concert ajouté, et de mettre `derniere_maj` à jour.

## Mise à jour hebdomadaire (chaque mercredi)

1. Lis `concerts.json` en entier.
2. **Nettoyage** : supprime les concerts dont la date est passée (avant aujourd'hui). Supprime ensuite les artistes qui n'ont plus aucun concert. Garde les salles.
3. **Recherche** des concerts à venir dans le 06 et le 83, avec WebFetch puis WebSearch :
   - Songkick, zones : https://www.songkick.com/metro-areas/28903-france-nice (pages `?page=2`…), https://www.songkick.com/metro-areas/28857-france-cannes, https://www.songkick.com/metro-areas/28929-france-toulon (pages `?page=2`…), https://www.songkick.com/metro-areas/61656-france-frejus.
   - Puis 4 à 8 recherches web courtes pour ce que Songkick couvre mal : programmation des festivals d'été (Nice Jazz Fest, Jazz à Juan, Nuits du Sud à Vence, Festival de Ramatuelle, Le Son by Toulon, Les Plages électroniques, Nuits carrées), annonces de concerts au Palais Nikaïa, au Zénith Toulon, au Palais des Festivals de Cannes, à Anthéa Antibes, à Allianz Riviera, au Théâtre Romain de Fréjus.
   - Ne retiens que des **concerts de musique** dont la ville est dans le 06 ou le 83. Écarte l'humour, le théâtre, la danse, le cirque, la magie, les comédies musicales, les spectacles pour enfants, les soirées DJ de clubs et de plages privées sans artiste identifiable, et Monaco (hors 06).
4. **Ajout** : pour chaque concert absent de `concerts.json` (même date + même artiste + même ville = doublon) :
   - `ajoute_le` = date du jour ; `id` = `date-artiste-ville` (ajoute `-2` en cas de collision).
   - Crée l'artiste s'il n'existe pas : `nom`, `genres` (liste autorisée), `bio` = une phrase factuelle en français, écrite avec tes propres mots ; mets `null` si tu n'es pas sûr de l'identité de l'artiste.
   - Crée la salle si elle n'existe pas, avec `dept` "06" ou "83" et `site` officiel ou `null`.
   - `billetterie` : ouvre la fiche (Songkick ou autre) et prends, dans l'ordre de préférence, le lien direct de la billetterie officielle (site de la salle ou du festival, Ticketmaster, Fnac Spectacles, See Tickets, Weezevent, cannesticket.com…), sinon la page Songkick de l'événement (elle liste les vendeurs officiels). Jamais de site de revente (Viagogo, StubHub, TicketSwap…).
   - Renseigne `heure` et `titre` seulement si une source les donne.
5. **Concerts existants** : si une source indique qu'un concert est annulé, supprime-le. S'il est reporté, change sa date (sans toucher `ajoute_le`). Améliore au passage jusqu'à 15 liens `billetterie` qui pointent encore vers Songkick en les remplaçant par le lien direct de la billetterie officielle quand tu le trouves.
6. Mets `derniere_maj` à maintenant (heure de Paris), trie `concerts` par date puis heure, valide le JSON (`python3 -m json.tool concerts.json > /dev/null`) et vérifie que chaque `artistes[]` et `salle` d'un concert existe bien dans les dictionnaires.
7. Commit sur `main` avec le message « Mise à jour AAAA-MM-JJ : N ajout(s), M retrait(s) », `git pull --rebase` puis push.

N'invente jamais un concert, une date ou un lien : en cas de doute, n'ajoute pas.

## Résumé de fin de mise à jour

En français, court : « 🎵 N nouveau(x) concert(s) », puis une ligne par nouveauté (date, artiste, ville) — 15 lignes au plus, les plus connus d'abord —, puis « M concert(s) passé(s) ou annulé(s) retiré(s) » et le lien https://chouvert.github.io/concerts-azur/#/nouveautes. Sans nouveauté : « Aucun nouveau concert cette semaine. »
