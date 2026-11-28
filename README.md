# Conjugaison latine – P3 au présent ou au parfait de l'indicatif

- `exercices_P3_present_parfait.docx` : fiche élève (exercices 1 et 2) + corrigé enseignant.
- `exercice2_gaffiot.html` : version interactive de l'exercice 2 avec un moteur de recherche Gaffiot (ouvre gaffiot.fr dans un nouvel onglet).
- `scripts/generer_exercices.js` : script qui régénère le fichier Word (`node scripts/generer_exercices.js`).
- `exemple_dossier_eleve.docx` : exemple de dossier Word produit par `aide_traduction.html`.
- `aide_traduction.html` : aide à la traduction latine (collège), page autonome qui fonctionne hors ligne. Code couleur : nominatif rouge, vocatif jaune, accusatif bleu, génitif orange, datif vert, ablatif rose ; verbe conjugué encadré en rouge ; mots invariables en noir.
  - **Niveau 1 – parcours tracé** : 1. verbe (listes déroulantes temps et mode / voix / personne ; la liste des temps propose 4 choix au hasard, dont le bon) ; 2a à 2e : nominatif (+ vocatif), accusatif, datif, ablatif, génitif, avec pour chaque cas la question de la fonction ; 3. vocabulaire ; 4. traduction. La consigne de chaque étape est au-dessus de la phrase.
  - **Niveau 2 – parcours balisé** : mêmes étapes, mais l'icône 🎨 colore tous les mots d'un coup (lexique de collège intégré + hypothèses d'après la terminaison, marquées « ? ») ; l'élève tranche les hypothèses et relie chaque cas à sa fonction.
  - **Niveau 3 – parcours hors piste** : pas d'étapes ; palette complète pour colorer seul la phrase, puis mot à mot et traduction.
  - Boîte à outils : Gaffiot dans un panneau latéral ; tableaux de déclinaisons et de conjugaisons (indicatif, subjonctif, passif, impératif, infinitifs, participes) dans des fenêtres flottantes déplaçables.
  - Les aides utilisées sont notées ; le bouton « Télécharger mon travail (Word) » produit un `.docx` (Arial) avec le texte, chaque phrase colorée, la démarche (selon le parcours suivi pour chaque phrase), les aides et la traduction.
