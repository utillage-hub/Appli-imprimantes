# Consignes pour Claude — Appli-imprimantes

Module commun d'impression. L'utilisateur écrit en français ; l'interface et la documentation
restent en français, tutoiement dans l'interface.

Aucune donnée réelle dans ce dépôt : la démo, les tests et la documentation n'utilisent que
des données inventées.

## Avant de coder quoi que ce soit

1. **Essayer la Dell B1260dn en USB OTG**, puis en PCL6 sur le port 9100. Ce résultat décide
   de la forme du pilote d'imprimante classique. Tant qu'il n'est pas connu, ne pas écrire ce
   pilote.
2. **Demander les références exactes des imprimantes à étiquettes.** Chaque marque parle son
   propre langage : le module ne peut pas être écrit sans elles.
3. Commencer par **ESC/POS** (tickets de caisse) : c'est le cas le plus prévisible, et il sert
   de squelette aux autres.

## Structure

- Un **greffon par famille d'imprimante**, pour en ajouter sans toucher au reste.
- Le **transport** (Wi-Fi, USB, Bluetooth) est séparé du **langage** (ESC/POS, ZPL, PCL6) :
  les deux se combinent librement.
- Garder une liste des imprimantes connues avec leurs réglages, pour ne pas tout
  reconfigurer à chaque fois.

## Points ouverts

Aperçu avant impression, format de papier, marges, nombre de copies, mise à l'échelle d'une
photo ou d'un PDF, comportement quand l'imprimante ne répond pas (file d'attente ou échec
annoncé).

## Règles communes à tous les modules

- **Un seul dépôt de référence.** Toute correction se fait ici, puis est recopiée dans chaque
  application. Jamais de variante propre à une application.
- `VERSION` en semver, historique dans `CHANGELOG.md`, consignes dans ce fichier.
- Chaque application qui intègre le module note la version embarquée (`VERSION_IMPRESSION`).
- La frontière avec l'application hôte — pont Android, manifeste, variables CSS de couleur —
  se garde stable. La casser, c'est une version majeure.
- `demo/` contient une application de démonstration pour essayer le module sans toucher aux
  vraies applications.

## Ergonomie (vaut pour tout ce qui s'affiche)

- **Tout se déplace par appui long** : icônes, tuiles, éléments de liste, onglets. L'ordre
  choisi est enregistré.
- **Tout tient sur un écran de 320 px de large.** Aucune valeur coupée, pas de texte qui se
  chevauche. Sur petit écran, on retire le superflu plutôt que de tasser. Vérifier à 320 px
  et 390 px avant chaque version.
- Cibles de 44 px au moins. Rien qui dépende du survol. Jamais la couleur seule pour porter
  un sens.
- Interface et documentation en français, tutoiement dans l'interface.

## Compatibilité

Android 7 et plus, donc **WebView Chrome 78** : pas de `??` ni `?.`, pas de `min()`/`max()`/
`clamp()` sans repli déclaré deux fois, pas de `gap` en flex, pas de `inset`, pas de
`:focus-visible`, pas de `:where()`, pas de `dvh`, pas de `overflow:clip`.

## Outil de débogage

Reprendre la dernière version de `utillage-hub/outil-debogage` (`dist/debogage.js`) avant de
publier. Voir le `CLAUDE.md` de ce dépôt pour l'intégration.
