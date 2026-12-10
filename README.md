# Dictionnaires pour Cahier Étudiant

Modules de dictionnaire hors ligne pour l’application **Cahier Étudiant** (Windows et Android).

| Fichier | Contenu | Taille |
|---|---|---|
| `Dictionnaire-fr-essentiel.cedico.json` | Français léger : 3 sens par mot, synonymes, traductions (conseillé sur téléphone) | 37 Mo |
| `Dictionnaire-fr.cedico.json` | Français complet : définitions courtes et détaillées, exemples, étymologie, synonymes, contraires, traductions | 70 Mo |
| `Dictionnaire-en.cedico.json` | Anglais ⇄ français | 10 Mo |
| `Dictionnaire-la.cedico.json` | Latin ⇄ français, formes fléchies analysées | 6 Mo |
| `Dictionnaire-grc.cedico.json` | Grec ancien ⇄ français, formes fléchies analysées | 2 Mo |
| `Dictionnaire-he.cedico.json` | Hébreu (biblique et moderne) ⇄ français | 0,2 Mo |

## Installer

- **Windows** : dans un cahier, 📖 Dictionnaire › Gérer › bouton ⬇ de la langue voulue. Il faut internet une seule fois.
- **Android** : pareil, 📖 Dictionnaire › Gérer › bouton ⬇ : le dictionnaire se télécharge et s’installe dans l’application (Wi-Fi conseillé pour le français). Si le téléchargement échoue, l’application propose de copier le lien, de télécharger le fichier avec Chrome, puis de l’importer.
- Ou téléchargez un fichier ci-dessus et importez-le : 📖 Dictionnaire › Gérer › Importer un fichier dictionnaire.

Les fichiers commencent par `CEDICO1` puis contiennent des données JSON Lines compressées (gzip) ; ils ne s’ouvrent pas dans un éditeur de texte.

## Source et licence

Contenu issu du [Wiktionnaire](https://fr.wiktionary.org) en français, rédigé par ses contributeurs bénévoles, extrait avec [wiktextract](https://kaikki.org/frwiktionary) (données de décembre 2026).

Licence **Creative Commons Attribution – Partage dans les mêmes conditions 4.0** ([CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.fr)). Vous pouvez copier et redistribuer ces fichiers, y compris modifiés, en citant la source et en gardant la même licence.
