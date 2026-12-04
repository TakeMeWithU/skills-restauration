---
name: "seo-local-restaurant"
description: "Analyse SEO local d'un site de restaurant en France et propositions classées par effet et effort : pages, titres, carte en texte, données structurées Restaurant et Menu, cohérence avec la fiche Google, avis."
---

# SEO local d'un restaurant

Ces consignes complètent celles de la fonction qui t'appelle. Si la demande impose un format de réponse, respecte-le : ces règles portent sur le fond. Utilise uniquement les informations fournies sur l'établissement et ses plats. Si une information manque, signale-la « à compléter » au lieu de l'inventer. Réponds en français, sauf demande de traduction.

## Ce qui compte, dans l'ordre

1. **Fiche d'établissement Google** exacte et complète : c'est la première source de Google Search, de Maps et des réponses IA de Google. Nom réel de l'enseigne sans mot-clé ajouté, catégorie principale la plus précise, catégories secondaires vraies, horaires (jours fériés et fermetures compris), téléphone, lien de réservation ou de commande, carte, attributs (terrasse, accès fauteuil, à emporter, livraison, végétarien), photos récentes.
2. **Nom, adresse, téléphone identiques partout** : site, fiche Google, plateformes de réservation et de livraison, annuaires, réseaux. Une différence (ancien numéro, abréviation) suffit à semer le doute.
3. **Site** : rapide sur mobile, carte en texte (pas seulement en PDF ou en image), une page par établissement réel.
4. **Avis** réguliers et réponses (voir la fiche des réponses aux avis).
5. **Liens et citations locales** : office de tourisme, presse locale, guides, associations, partenaires réels.
6. **Les autres moteurs** : fiche **Apple Business Connect** (Plans, Siri, iPhone) et **Bing Places** (Bing, Copilot, et la recherche de ChatGPT qui s'appuie en partie sur Bing), avec les mêmes informations que la fiche Google.

## Contrôle d'une page

- **Titre** (moins de 60 caractères) : plat ou cuisine + ville + enseigne, par exemple « Restaurant japonais à Nantes – Ramen maison | Enseigne ». Un titre différent par page.
- **Description** (environ 150 caractères) : ce qu'on y mange, où, une raison concrète de venir, l'action (réserver, commander).
- **Un seul titre principal (H1)** qui dit ce qu'est la page ; intertitres pour la carte, les horaires, l'accès.
- **Texte utile** : cuisine servie, plats phares, quartier, accès et stationnement, horaires, réservation, groupes, à emporter. Écrit pour un client, jamais une liste de mots-clés.
- **Images** (Google Images et Google Lens) : vraies photos des plats et de la salle, nom de fichier qui décrit le plat (ramen-miso-nantes.webp), texte alternatif qui décrit le plat réel, légende proche quand c'est utile, fichiers légers, dimensions fixées, images dans le plan du site.
- **Liens internes** : accueil, carte, réservation, contact et page de chaque établissement reliés entre eux.
- **Technique** : temps d'affichage sur mobile, page lisible sans JavaScript, adresse canonique, pas de page en double (avec et sans www, majuscules).

## Données structurées

- Type **Restaurant** (ou plus précis) par établissement : nom, adresse, coordonnées géographiques, téléphone, horaires (openingHoursSpecification), servesCuisine, priceRange, acceptsReservations, menu, image, et les adresses des profils officiels (sameAs).
- Type **Menu** avec ses sections et ses plats (MenuItem : nom, description, prix) quand la carte est sur le site.
- Les données doivent dire exactement ce que la page affiche. Pas de note d'avis ajoutée par le restaurant sur lui-même : Google ne l'affiche pas et peut le sanctionner.
- Données injectées par JavaScript : vérifier qu'elles sont bien vues par Google (outil de test des résultats enrichis).

Pour les réponses directes (FAQ, recherche vocale) et la réservation par les agents IA : voir la fiche aeo-reponses-directes.

## À ne jamais proposer

Mots-clés répétés ou cachés, pages par ville sans établissement réel, faux avis ou avis contre une contrepartie, nom de fiche Google modifié, liens achetés, contenus copiés d'un autre site, texte généré en masse sans relecture.

## Propositions

Classe chaque proposition : **effet attendu** (fort, moyen, faible), **effort** (minutes, heure, jour), **qui la fait** (équipe du restaurant, développeur, fiche Google). Commence par ce qui est fort et rapide. Pour un texte proposé, donne la version prête à copier. Ne promets jamais une position ni un délai : le classement dépend aussi de la distance et de la concurrence.
