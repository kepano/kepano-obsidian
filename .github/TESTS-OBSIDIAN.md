# Protocole de vérification du coffre français

**État de validation (22 décembre 2026) :** tests fonctionnels déclarés concluants par le mainteneur. Le détail de chaque essai n’a pas été vérifié indépendamment.

## Contrôles statiques effectués

- 52 modèles Markdown ; 30 Bases, 75 vues et 16 formules conservés.
- Toutes les propriétés de type déclaré ont une structure compatible dans les données non vides (les variables de modèles sont traitées à part).
- YAML et JSON lisibles, liens précédemment résolus conservés, aucune inclusion de vue Base non résolue.
- Chemins des réglages de notes quotidiennes, Modèles, Créateur de note unique et pièces jointes valides.
- Échantillon de six notes appartenant aux catégories attendues et filtres de Bases correspondants.
- 12 réglages de tri hérités convertis, 2 sections de libellés mises au format actuel.
- 49 cibles littérales non résolues dans les exemples : les concepts, les notes prévues mais pas encore créées et les références absentes sont conservés volontairement. Il ne faut pas les créer artificiellement.
- Aucun test d'exécution dans Obsidian : les vérifications ci-dessus ne garantissent pas la syntaxe d'expression ou le résultat de chaque Base dans l'application.

## Tests manuels dans Obsidian (environ 10 à 15 minutes)

Ouvrir une copie du coffre de test, pas le coffre personnel. Activer les modules principaux Modèles, Notes quotidiennes et Bases si nécessaire. Pour les cartes, installer le module communautaire officiel [Maps](https://obsidian.md/help/bases/views/map) (Obsidian 1.10+).

- [ ] Ouvrir Livres, Films, Jeux vidéo, Jeux de société, Captures, Evergreen et Recettes : les notes d'exemple attendues sont visibles et les modèles exclus.
- [ ] Dans une note vierge, insérer « Modèle - Livre » ; contrôler les propriétés françaises et leurs types, puis la présence de la note dans la Base Livres.
- [ ] Créer une note quotidienne par la commande officielle ; contrôler son emplacement et le modèle.
- [ ] Ouvrir Modèles.base : la Base liste les modèles situés dans le dossier correspondant.
- [ ] Ouvrir une personne (Steph Ango, Kevin Kelly ou un autre exemple) : vérifier que les inclusions des vues d'auteur et d'invité fonctionnent.
- [ ] Créer un produit de test : prix 120, acquisition environ 12 mois avant la date du test, utilisations-mensuelles 10. Vérifier un coût d'environ 1 par utilisation, puis que le champ reste vide sans utilisation.
- [ ] Afficher Carte.base puis une note de lieu (Kyoto). Contrôler la présence du marqueur, son icône et sa couleur.
- [ ] Vérifier qu'un titre traduit, une note de catégorie et une vue sont accessibles en cliquant sur les wikiliens.
- [ ] Vérifier le format de la recette : cm, g, ml et °C.

## Sources de la vérification

- [Bases syntax](https://obsidian.md/help/bases/syntax)
- [Functions](https://obsidian.md/help/bases/functions)
- [Migration de la syntaxe Bases 1.9.2](https://obsidian.md/changelog/2025-06-05-desktop-v1.9.2/)
- [Map view](https://obsidian.md/help/bases/views/map)

## Validation finale

Tests manuels déclarés concluants par le mainteneur. La couverture d’*Out of Control* est conservée à l’identique à sa demande. Ses droits de republication n’ont pas été vérifiés.
