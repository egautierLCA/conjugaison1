# Conjugaison latine – P3 au présent ou au parfait de l'indicatif

- `exercices_P3_present_parfait.docx` : fiche élève (exercices 1 et 2) + corrigé enseignant.
- `exercice2_gaffiot.html` : version interactive de l'exercice 2 avec un moteur de recherche Gaffiot (ouvre gaffiot.fr dans un nouvel onglet).
- `scripts/generer_exercices.js` : script qui régénère le fichier Word (`node scripts/generer_exercices.js`).
- `exemple_dossier_eleve.docx` : exemple de dossier Word produit par `aide_traduction.html`.
- `aide_traduction.html` : aide à la traduction latine (collège), page autonome qui fonctionne hors ligne.
  - **Niveau 1 – parcours tracé** : l'élève colore lui-même les mots selon leur cas (nominatif rouge, vocatif jaune, accusatif bleu, génitif orange, datif vert, ablatif rose ; verbe conjugué encadré en rouge ; mots invariables en noir).
  - **Niveau 2 – parcours balisé** : l'icône 🎨 colore les mots automatiquement (lexique de vocabulaire de collège intégré + hypothèses d'après la terminaison pour les autres mots, marqués « ? ») ; quand plusieurs cas sont possibles, les hypothèses sont empilées ou clignotent, et l'élève choisit.
  - Questions guidées dans les deux niveaux : verbe, cas, sujet (dont le sujet à l'accusatif d'une infinitive), COD, autres mots, vocabulaire, traduction.
  - Boîte à outils : Gaffiot dans un panneau latéral (avec lien de secours vers gaffiot.fr) ; tableaux, dans des fenêtres flottantes déplaçables et redimensionnables, de déclinaisons (noms, adjectifs, pronoms) et de conjugaisons (5 conjugaisons + sum, possum, eo, fero, volo, tous les temps de l'indicatif, passif, impératif, infinitifs, participes).
  - Les aides utilisées sont notées ; le bouton « Télécharger mon travail (Word) » produit un `.docx` (Arial) avec le texte, la phrase colorée, la démarche, les aides et la traduction.
