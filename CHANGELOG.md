# Historique des versions

Format inspiré de [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/). Les versions antérieures sont dans l'historique Git du dépôt.

## 2026-12-01

### Ajouté
- 3e : case « Épreuve DNB » pour projeter une épreuve chronométrée sur les thèmes choisis (mode classique ou détaillé). Durée réglable (20 minutes par défaut) et nombre de questions réglable (9 par défaut). Les questions défilent seules (durée ÷ nombre de questions), sans thème ni bouton de correction, avec le temps restant de l'épreuve. À la fin : correction question par question ou sur une page, avec le barème sur 6 et un tableau de conversion de la note.

## 2026-11-21

### Ajouté
- Nouveaux automatismes de 3e, inspirés des deux sujets de référence 2027 : fractions à rendre irréductibles, calculs avec des puissances de 10, produit de conjugués avec une racine, rangement de nombres d'écritures différentes, développement avec un signe moins, factorisation de a² − b², équation avec x des deux côtés, racine carrée d'un carré, nombre divisible par plusieurs diviseurs, patron du cylindre, rosace et rotations.
- Les mêmes questions sont proposées dans la console profs et dans AutoDNB3ème.
- Mode détaillé : 9 nouveaux sous-thèmes dans « Nombres & calculs », « Algèbre & équations » et « Géométrie plane ».
- Thalès : 5 nouveaux types de questions pour le théorème et 5 pour sa réciproque, tous avec un schéma (triangles emboîtés, configuration en papillon, lampadaire et ombre) : calcul d'une longueur, égalité à reconnaître ou à compléter, parallèles ou non, valeur pour que les droites soient parallèles, conclusion par la réciproque ou la contraposée.
- Mode détaillé : un sous-menu pour chaque thème de 3e (9 thèmes ajoutés) et de 6e (5 thèmes ajoutés).
- Thalès en 4e : 4 nouveaux types de questions pour le théorème et 4 pour sa réciproque, tous avec un schéma, limités aux triangles emboîtés (le papillon reste réservé à la 3e).

## 2026-11-05

### Sécurité
- Politique de sécurité du contenu (CSP) stricte : seul le script de la page s'exécute, aucune connexion réseau.
- Les attributs `onclick` et `onchange` en ligne sont remplacés par un écouteur d'événements unique. Le comportement de l'application est inchangé.

## 2026-11-05

### Ajouté
- Pied de page avec auteur, licence GNU GPL v3, appartenance à la Forge des Communs Numériques Éducatifs, code source et tickets.
- Pages `mentions-legales.html` et `accessibilite.html` (déclaration « non conforme » tant qu'aucun audit n'est fait).
- Fichiers `SECURITY.md` et `CHANGELOG.md`, README complété.
- Icône du site et balises de description.

### Modifié
- Les polices Syne et DM Sans sont désormais copiées dans le dépôt : plus aucune connexion à Google Fonts.
