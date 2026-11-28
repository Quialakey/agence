# Organisation du tableau

Le site https://quialakey.github.io/agence/ est publie depuis ce depot avec le workflow `.github/workflows/deploy-agency.yml`. Il telecharge le code commun de `Quialakey/quialakey-core` et applique `agency.json`.

Les deux agences utilisent un seul projet Supabase nomme `Agence`. Leurs identifiants techniques restent `century21lesminimes` et `quialakeycentury21` pour conserver les donnees et les regles d'acces existantes. Le nom du projet Supabase est un libelle ; son identifiant dans l'URL technique ne doit pas etre modifie.

Les mots de passe ne doivent jamais figurer dans ce depot. Voir la documentation du depot `quialakey-core` avant d'ajouter une agence.
