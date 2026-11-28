# Conjugaison latine – P3 au présent ou au parfait de l'indicatif

- `exercices_P3_present_parfait.docx` : fiche élève (exercices 1 et 2) + corrigé enseignant.
- `exercice2_gaffiot.html` : version interactive de l'exercice 2 avec un moteur de recherche Gaffiot (ouvre gaffiot.fr dans un nouvel onglet).
- `scripts/generer_exercices.js` : script qui régénère le fichier Word (`node scripts/generer_exercices.js`).
- `exemple_dossier_eleve.docx` : exemple de dossier Word produit par `aide_traduction.html`.
- `aide_traduction.html` : aide à la traduction latine (collège), page autonome qui fonctionne hors ligne. Code couleur : nominatif rouge, vocatif jaune, accusatif bleu, génitif orange, datif vert, ablatif rose ; verbe conjugué encadré en rouge ; mots invariables en noir.
  - **Parcours balisé** (le plus étayé) : les couleurs des cas sont posées automatiquement (lexique de collège intégré + terminaisons) ; l'élève identifie le temps, le mode, la voix et la personne des verbes, puis, cas par cas, la fonction et le nombre des mots, le genre au moment du vocabulaire, et traduit.
  - **Parcours tracé** (étayage normal) : l'élève repère lui-même le verbe puis les cas, étape par étape (nominatif + vocatif, accusatif, datif, ablatif, génitif), avec pour chacun la fonction et le nombre ; case « il n'y a pas de mot à ce cas » (bloquée si des mots sont colorés à ce cas).
  - **Parcours hors piste** : l'élève colore seul toute la phrase, sans ordre imposé, puis fait le mot à mot et la traduction.
  - **Mots incertains** (parcours balisé) : quand la coloration automatique hésite entre plusieurs cas, le mot affiche un « ? » (« Je suis une IA et je ne sais pas déterminer avec certitude le cas de ce mot. Appelle ton professeur, qui choisira le bon cas. ») suivi des couleurs possibles ; le choix est noté dans le Word (« cas choisi avec le professeur ») et dans les aides.
  - Boîte à outils : Gaffiot dans un panneau latéral ; tableaux de déclinaisons et de conjugaisons (indicatif, subjonctif, passif, impératif, infinitifs, participes) dans des fenêtres flottantes déplaçables.
  - Les aides utilisées sont notées ; le bouton « Télécharger mon travail (Word) » produit un `.docx` (Arial) avec le texte, chaque phrase colorée, la démarche selon le parcours suivi, les aides et la traduction.
