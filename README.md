# ProActif — Site vitrine

Site vitrine one-page pour ProActif (coaching sportif en entreprise), conçu dans
Claude Design puis implémenté ici.

## Contenu

- `index.html` : **page d'accueil, l'offre particuliers** depuis le 02/12/2026 (créée le
  24/11/2026 sous le nom `particuliers.html`). Vidéo et portraits dans `assets/particuliers/`.
  Les prix sont dans les cartes ET dans la liste du formulaire.
- `entreprises.html` : l'offre entreprise, qui était la page d'accueil jusqu'au 01/12/2026.
  Les deux pages partagent le même socle CSS/JS, copié de l'une à l'autre : une
  modification du socle est à reporter des deux côtés.
- La balise `google-site-verification` (Search Console) doit rester sur `index.html` :
  Google la cherche sur la page d'accueil.
- **Tutoiement sur `index.html` (particuliers), vouvoiement sur `entreprises.html`**, décision du
  02/12/2026. Les pages légales restent au vous.
- Nutrition : on écrit « accompagnement nutritionnel », jamais « plan nutritionnel »
  ni « nutritionniste » (titres et actes réglementés), décision du 02/12/2026.
- `assets/` — logo, visuel hero, photo de la section "L'approche"

## Lancer le site

Ouvre simplement `index.html` dans un navigateur (double-clic). Aucune
installation requise. Les polices (Spectral + Libre Franklin) sont chargées via
Google Fonts, donc une connexion internet est nécessaire au premier affichage.

## Sections

Header ancré · Hero · Le constat (chiffré) · L'approche · Bénéfices ·
Comment ça marche (4 étapes) · Nos solutions (4 cartes) · FAQ ·
CTA + formulaire de contact · Footer.

## À personnaliser avant publication

- **Coordonnées** : email `contact@proactifcoaching.fr` (footer). Téléphone
  retiré du site à la demande de Quentin (non publié). Le panneau de contact l'avait
  réintroduit (boutons WhatsApp et appel) : **retiré à nouveau le 02/12/2026, ne jamais le remettre**,
  ni en lien `tel:`, ni en lien `wa.me` (qui contient le numéro en clair).
- **Chiffres du "constat"** (4 000 €, 87 %, 7 h) : ordres de grandeur d'études de
  référence, à vérifier et sourcer avant publication.
- **Mentions légales / Politique de confidentialité** : liens vides à compléter (footer).
- **Formulaire** : actif. Branché sur Web3Forms (sans serveur), les demandes arrivent
  sur `contact@proactifcoaching.fr`. Protection anti-spam par honeypot (champ piège
  `botcheck` invisible). Pour changer l'adresse de réception : générer une nouvelle clé
  sur web3forms.com et remplacer `WEB3FORMS_KEY` dans `index.html`.
- **Mentions légales** : page encore à créer. Il manque la raison sociale, le SIRET et
  l'adresse postale (voir l'encadré "À compléter" dans `confidentialite.html`).
- **Politique de confidentialité** : page `confidentialite.html` créée et liée depuis le
  footer. À finaliser avec les infos légales manquantes.
- **Polices** : Spectral et Libre Franklin sont hébergées en local dans `fonts/`
  (plus d'appel à Google Fonts), pour la conformité RGPD. La feuille `fonts/fonts.css`
  est chargée par les pages du site.
- **Témoignages** : section volontairement retirée tant qu'il n'y a pas de clients.

## Évolutions possibles

- Connecter le formulaire (Formspree, email, Calendly...)
- Réintégrer une section témoignages quand les premiers retours clients arrivent
