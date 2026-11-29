# Mise en production — procédure

État au 27/11/2026 : site validé par le dirigeant. Branche `feat/imd-website-redesign` prête, pull request ouverte vers `main`, **non fusionnée**. La production (imdtransport.fr) sert toujours l'ancien site.

## Avant de fusionner (bloquant)
1. **Hébergement** : le projet Vercel est très probablement sur l'offre Hobby, réservée à un usage non commercial. Choisir :
   - Vercel Pro (20 $/mois) : rien d'autre à changer ;
   - ou Cloudflare Pages / Netlify (gratuits, usage commercial autorisé) : migration du dossier `dist/` (commande `node build.mjs`), transposition des en-têtes de `vercel.json`, puis bascule DNS chez Hostinger.
2. **Droit à l'image** : autorisation écrite du chauffeur photographié (usage sur le site, durée, retrait possible).
3. **Mentions légales** : confirmer les données de l'entreprise et fournir le n° d'inscription au registre des transporteurs (`legal.transportLicence` dans `site.json`).
4. **Logos clients** : accords écrits de Kiloutou, Loxam, Colas et Bouygues Bâtiment (sinon `"logo": ""` → affichage en texte).

## Mise en ligne (si l'hébergement Vercel est conservé)
1. Fusionner la pull request dans `main` (bouton « Merge » sur GitHub).
2. Vercel construit automatiquement la production (`VERCEL_ENV=production` → pages indexables, `robots.txt` et sitemap de production).
3. Vérifier sur https://imdtransport.fr : accueil, une page prestation, formulaire (WhatsApp + e-mail), `https://imdtransport.fr/robots.txt`, `https://imdtransport.fr/sitemap.xml`, redirection `www`.
4. Retour arrière si besoin : dans Vercel, « Instant Rollback » vers le déploiement du 16/04/2026, ou revert du merge.

## Après la mise en ligne
- Google Search Console : propriété « domaine » imdtransport.fr (TXT chez Hostinger), soumission de `/sitemap.xml`, demande d'indexation de l'accueil.
- Fiche Google Business : renseigner l'URL du site ; ajouter son URL dans `site.json` (`googleBusinessUrl`).
- Mesurer les Core Web Vitals réels après quelques semaines.

## Bloquants restants — état au 29/11/2026

Déjà validé (ne pas redemander) : site et textes, dont les 6 axes sécurité (dirigeant, 27/11) ; photo du chauffeur authentique fournie par le dirigeant ; fichiers des 4 logos et accord oral du dirigeant pour ces références ; choix de Cloudflare Pages (phases 1 et 2 faites) ; coordonnées de contact ; zone DNS.

| Bloquant | Page | Correction proposée |
|---|---|---|
| Droit à l'image du chauffeur | `/` (accueil), section Sécurité, bloc « Derrière chaque transport… » (`equipe-480/960.webp`) | Autorisation écrite signée par la personne (usage site et supports IMD, durée, retrait). À défaut : retirer la photo, garder le texte |
| Données légales issues de societe.com, non confirmées | `/mentions-legales`, `/politique-confidentialite` (adresse), `/a-propos` (SIREN, TVA) | Confirmation du dirigeant : SAS, capital 30 000 €, siège 20 allée des Jonquilles 92150 Suresnes (publication obligatoire), SIRET 978 360 477 00019, RCS Nanterre, TVA FR56978360477, présidente Messaouda Slama = directrice de la publication |
| Registre des transporteurs absent | `/mentions-legales` | Registre public DRIEAT (liste 92, mise à jour 27/11/2026) : licence communautaire n° 2026 11 0003253, valable du 17/10/2026 au 16/10/2036. À confirmer sur la licence papier, puis renseigner `legal.transportLicence` |
| Hébergeur | `/mentions-legales`, `/politique-confidentialite` | Si bascule Cloudflare : remplacer Vercel par Cloudflare, Inc., 101 Townsend St, San Francisco, CA 94107, États-Unis (`legal.host`) au moment de la phase 3 |
| Logos clients sans accord écrit | `/` (accueil), bandeau « Ils nous font confiance » | Accords écrits de Kiloutou, Loxam, Colas, Bouygues Bâtiment. À défaut : publier les noms en texte (`"logo": ""`), logos ajoutés après accord |
