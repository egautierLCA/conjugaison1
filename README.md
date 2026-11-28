# Conjugaison latine – P3 au présent ou au parfait de l'indicatif

- `exercices_P3_present_parfait.docx` : fiche élève (exercices 1 et 2) + corrigé enseignant.
- `exercice2_gaffiot.html` : version interactive de l'exercice 2 avec un moteur de recherche Gaffiot (ouvre gaffiot.fr dans un nouvel onglet).
- `scripts/generer_exercices.js` : script qui régénère le fichier Word (`node scripts/generer_exercices.js`).
- `exemple_dossier_eleve.docx` : exemple de dossier Word produit par `aide_traduction.html`.
- `aide_traduction.html` : aide à la traduction latine (collège), page autonome qui fonctionne hors ligne. Code couleur : nominatif rouge, vocatif jaune, accusatif bleu, génitif orange, datif vert, ablatif rose ; verbe conjugué encadré en rouge ; mots invariables en noir.
  - **Parcours balisé** (le plus étayé) : les couleurs des cas sont déjà en place ; l'élève identifie le temps, le mode, la voix et la personne des verbes, puis, cas par cas, la fonction et le nombre des mots, le genre au moment du vocabulaire, et traduit.
  - **Parcours tracé** (étayage normal) : l'élève repère lui-même le verbe puis les cas, étape par étape (nominatif + vocatif, accusatif, datif, ablatif, génitif), avec pour chacun la fonction et le nombre ; case « il n'y a pas de mot à ce cas » (bloquée si des mots sont colorés à ce cas).
  - **Parcours hors piste** : l'élève colore seul toute la phrase, sans ordre imposé, puis fait le mot à mot et la traduction.
  - **Espace professeur** : le professeur colle le texte, la page colore automatiquement (lexique de collège + terminaisons), il corrige les couleurs puis télécharge un fichier d'exercice `.html` (copie de la page contenant le texte et ses couleurs) à distribuer ; le parcours peut être imposé. Sans exercice, le parcours balisé utilise la coloration automatique, signalée comme non vérifiée.
  - Boîte à outils : Gaffiot dans un panneau latéral ; tableaux de déclinaisons et de conjugaisons (indicatif, subjonctif, passif, impératif, infinitifs, participes) dans des fenêtres flottantes déplaçables.
  - Les aides utilisées sont notées ; le bouton « Télécharger mon travail (Word) » produit un `.docx` (Arial) avec le texte, chaque phrase colorée, la démarche selon le parcours suivi, les aides et la traduction.
