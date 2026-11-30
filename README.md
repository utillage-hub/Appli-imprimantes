# Appli-imprimantes

Piloter les imprimantes depuis le téléphone.

C'est à la fois un **module commun**, recopié dans les applications qui en ont besoin, et une
**application complète** : n'importe quelle application du téléphone doit pouvoir lui envoyer
un PDF ou une photo à imprimer.

## État

**Ossature seulement.** Rien n'est codé. Le brief complet est dans le projet Claude
« Application Android », document `claude/imprimantes-brief.md`.

## Ce que ça doit faire

### Trois familles d'imprimantes

| Famille | Langage | Remarque |
|---|---|---|
| Étiquettes | Propre à chaque marque | Dymo pour l'instant. Zebra parle ZPL (texte), Brother envoie une image point par point. **Un greffon par marque.** |
| Tickets de caisse | ESC/POS | Rouleaux thermiques 58 ou 80 mm. Le cas le plus simple et le plus prévisible : **à faire en premier**. |
| Imprimante classique | PCL6 / SPL / XPS | Dell B1260dn. Voir l'avertissement ci-dessous. |

### Trois branchements
- **Wi-Fi**, même réseau. Le plus fiable quand l'imprimante le propose.
- **USB en mode OTG.** Autorisation de l'utilisateur à chaque branchement. Permet d'atteindre
  une imprimante sans Wi-Fi.
- **Bluetooth.** Courant sur les imprimantes à tickets portables.

### Recevoir à imprimer
Se déclarer auprès d'Android pour **recevoir un PDF ou une image partagés** depuis n'importe
quelle application. À étudier : écrire un vrai **service d'impression** Android, qui ferait
apparaître les imprimantes dans la boîte d'impression du système.

## Le cas de la Dell B1260dn

Ce qu'elle a : **Ethernet 10/100** et **USB 2.0**, mais **pas de Wi-Fi**. Pilotes annoncés :
PCL6, SPL et XPS. Ni PostScript, ni Mopria, ni IPP. Son impression mobile reposait sur Google
Cloud Print, fermé en 2021.

Trois pistes, dans cet ordre :

1. **USB en mode OTG** — parler directement à l'imprimante par la classe d'impression USB,
   sans protocole réseau. La piste la plus prometteuse pour ce modèle. Essayer le PCL6.
2. **PCL6 sur le port 9100** par l'Ethernet. Certaines imprimantes de cette génération
   n'acceptent que leur langage propriétaire sur ce port.
3. **Le service d'impression d'Android** avec un module constructeur compatible.

**À trancher avant d'écrire le reste du module** : c'est ce qui décide de la forme du pilote
d'imprimante classique.

## Qui s'en sert

- `utillage-hub/Mes-comptes` — relevés, récapitulatifs, justificatifs.
- `utillage-hub/Caisse-Outils` — étiquettes, fiches de débit, récapitulatifs de calcul.
- `utillage-hub/Appli-qr-code` — planches d'étiquettes et impression directe des codes.
  **Dépendance forte** : le générateur de codes ne vaut rien sans ce module.
- Les autres applications du téléphone, par le partage d'un PDF ou d'une photo.

## Organisation du dépôt

```
java/fr/utillage/impression/   le pilote Android : USB, Bluetooth, réseau, service d'impression
java/fr/utillage/impression/greffons/   un fichier par famille d'imprimante
web/                           l'écran de réglage et d'aperçu
demo/                          application de démonstration
docs/                          le pont avec l'application hôte, les notes de protocole
tests/                         essais hors Android
```
