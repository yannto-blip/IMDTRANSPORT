# Migration Vercel → Cloudflare Pages — plan (27/11/2026)

**Statut : migration terminée le 29/11/2026. imdtransport.fr est servi par Cloudflare Pages. Vercel conservé pour le retour arrière.** Branche `feat/cloudflare-pages` (issue de `feat/imd-website-redesign`). Zone DNS préparée mais inactive (serveurs de noms inchangés), aucun domaine personnalisé, aucune fusion dans `main`, aucune dépense.

## 1. Audit du compte Cloudflare (lecture seule, complet)

Réalisé le 27/11/2026 dans le tableau de bord Cloudflare (session Chrome de Yann, consultation uniquement : aucun clic de création, modification ou suppression), complété par le connecteur « Cloudflare Developer Platform » pour les ressources Workers.

| Élément | Résultat |
|---|---|
| Comptes accessibles | 1 : « Yann.tondon@gmail.com's Account » (ID `02de78bf7e23f7d7ce917c82bdfe2a6c`) |
| Abonnements | **Workers Free** (actif) + zone `bloomly.fr` en **Free Plan** (actif) |
| Services payants | **aucun** ; aucun mode de paiement enregistré (donc aucune facturation possible en l'état) |
| Zones (domaines) | 1 seule : `bloomly.fr` (active, offre Free). **`imdtransport.fr` absent** |
| Zone `bloomly.fr` | 10 enregistrements DNS, tous « DNS uniquement » : site servi par **Vercel** (CNAME apex + www), e-mail via **Cloudflare Email Routing** (MX/SPF/DKIM), vérifications TikTok et Vercel |
| Règles de redirection / Page Rules (`bloomly.fr`) | aucune règle créée (seuls les modèles proposés s'affichent) |
| Projets Workers & Pages | **aucun** (« No projects found ») |
| Workers, KV, D1, Hyperdrive | 0 |
| R2 | non activé |

**Conflits pour IMD Transport : aucun.**
- Le nom de projet Pages `imdtransport` est libre dans ce compte (aucun projet existant). Le sous-domaine `imdtransport.pages.dev` étant global à Cloudflare, sa disponibilité ne se vérifie qu'à la création ; s'il est pris, Cloudflare ajoute un suffixe, sans incidence sur le domaine final.
- Ajouter la zone `imdtransport.fr` n'interagit pas avec `bloomly.fr` : zones, DNS et règles sont isolés par domaine. Bloomly (Vercel + Email Routing) reste intact.
- Tout reste dans l'offre gratuite : aucun service payant ni moyen de paiement constaté lors de l'audit.

## 2. Compatibilité avec l'offre gratuite

| Limite Cloudflare Pages Free | IMD Transport |
|---|---|
| 500 builds / mois, 1 build à la fois | quelques builds par mois |
| 20 000 fichiers par site, 25 Mio par fichier | ~50 fichiers, le plus gros ≈ 200 Ko |
| 100 domaines personnalisés par projet | 2 (apex + www) |
| `_headers` : 100 règles, `_redirects` : 2 100 | 5 règles d'en-têtes, 6 redirections |
| Previews illimitées | oui |

Le site est 100 % statique (aucune fonction serveur) : aucune consommation Workers, donc rien de facturable. Usage commercial : contrairement au plan Hobby de Vercel, l'offre gratuite Cloudflare n'est pas présentée comme réservée à un usage non commercial — à confirmer à la lecture des conditions en vigueur au moment de la bascule.

## 3. Ce qui est déjà prêt dans la branche `feat/cloudflare-pages`

- `build.mjs` génère `dist/_headers` et `dist/_redirects` **depuis `vercel.json`** (source unique : en-têtes de sécurité, CSP avec `data.geopf.fr`, cache, 6 redirections 301). Ces fichiers ne sont produits que si `CF_PAGES=1` (variable fournie automatiquement par Cloudflare Pages lors de ses builds) ou `IMD_CF=1` (variable locale, pour reproduire un build Cloudflare sur sa machine) ; jamais sur Vercel. Les deux sont prises en charge par la même condition dans `build.mjs`. Le mode preview (noindex) dépend lui de `CF_PAGES_BRANCH`, que seul Cloudflare fournit : un build local `IMD_CF=1` produit donc la version de production (sauf ajout de `IMD_PREVIEW=1`).
- Détection des previews Cloudflare : toute branche autre que `main` (`CF_PAGES_BRANCH`) → `noindex, nofollow`, `robots.txt` bloquant et en-tête `X-Robots-Tag: noindex`.
- Testé avec l'émulateur officiel `wrangler pages dev` : URL propres (`/page.html` et `/page/` → 308 vers `/page`), 6 redirections 301, page 404 avec statut 404, tous les en-têtes de sécurité et de cache, CSP réelle (API IGN autorisée, tout autre domaine bloqué), 57 tests de parcours + 61 tests d'autocomplétion, axe-core 0 violation, aucun débordement.

## 4. Point structurant : le domaine

Pour servir l'**apex** `imdtransport.fr` depuis Pages, le domaine doit devenir une zone Cloudflare, donc **changer les serveurs de noms chez Hostinger** vers ceux de Cloudflare (offre DNS gratuite). Sans ce changement, seul un sous-domaine (`www`) pourrait pointer vers Pages par CNAME. → Modification DNS soumise à votre validation.

**Même compte obligatoire** : la zone `imdtransport.fr` et le projet Pages doivent être créés dans le **même** compte Cloudflare, ici le seul compte existant (« Yann.tondon@gmail.com's Account »).

Avant la bascule, relever **tous** les enregistrements DNS actuels chez Hostinger (A/CNAME Vercel, `www`, TXT de vérification Google/Search Console, éventuels MX ou SPF) pour les recréer à l'identique dans la zone Cloudflare. **Conserver un export complet** (fichier de zone Hostinger ou capture de chaque enregistrement) : l'import automatique de Cloudflare peut en manquer, et chaque enregistrement importé doit être comparé à cet export avant le changement de serveurs de noms.

## 5. Plan de migration

**Phase 0 — Décisions (vous)** : valider Cloudflare Pages ; audit terminé le 27/11/2026 (compte unique, aucun conflit) ; compte cible confirmé.

**Phase 1 — Projet Pages (aucun impact production)**
1. Workers & Pages → Créer → Pages → connecter GitHub, dépôt `yannto-blip/IMDTRANSPORT` (autoriser l'application Cloudflare sur ce seul dépôt).
2. Branche de production : `main` ; build : `node build.mjs` ; sortie : `dist` ; aucune variable nécessaire (`CF_PAGES` est fourni par Cloudflare).
3. Previews : branches `feat/*` → URL `*.pages.dev` non indexées. Option : protéger les previews par Cloudflare Access (gratuit jusqu'à 50 utilisateurs).
4. Tester la preview de `feat/cloudflare-pages` sur mobile et ordinateur (formulaire WhatsApp/e-mail, autocomplétion IGN, en-têtes).

**Phase 2 — Zone DNS préparée (aucun impact tant que les NS ne changent pas)**
5. Ajouter `imdtransport.fr` comme zone (offre Free) dans le même compte que le projet Pages, importer les enregistrements, puis les comparer un par un à l'export Hostinger et compléter les manquants, sans activer.

**Phase 3 — Bascule (sur validation explicite, créneau calme)**
6. Fusionner `feat/cloudflare-pages` dans `main` → build de production Pages.
7. Pages → Domaines personnalisés : `imdtransport.fr` et `www.imdtransport.fr`.
8. Redirection `www` → apex : règle de redirection de zone (Redirect Rules, incluses dans l'offre Free), car `_redirects` ne gère pas les redirections de domaine.
9. Chez Hostinger : remplacer les serveurs de noms par ceux indiqués par Cloudflare. Propagation : quelques minutes à 48 h. **Objectif : aucune coupure**, à contrôler et non garanti : pendant la transition, les visiteurs sont servis par Vercel ou par Cloudflare (même contenu), à condition que les domaines personnalisés Pages soient actifs et que les certificats HTTPS soient émis côté Cloudflare. Vérifier leur statut dans Pages → Domaines personnalisés avant et après le changement.
10. Contrôles : statut « Actif » des deux domaines personnalisés et certificats HTTPS valides (apex et `www`), puis accueil, pages prestations, redirections, `robots.txt`, `sitemap.xml`, en-têtes, formulaire, certificat HTTPS.

**Phase 4 — Après bascule**
11. Garder le projet Vercel actif 2 semaines pour un retour arrière. **Retour arrière rapide** : dans la zone Cloudflare, remplacer les enregistrements apex et `www` (domaines personnalisés Pages) par les valeurs Vercel relevées dans l'export (A `76.76.21.21` / CNAME `cname.vercel-dns.com`, à confirmer à la bascule), effet en quelques minutes. Revenir aux serveurs de noms Hostinger reste possible mais impose une nouvelle propagation (jusqu'à 48 h) : dernier recours. Supprimer le projet Vercel seulement après ces 2 semaines.
12. Search Console : propriété domaine (TXT dans la zone Cloudflare), soumission du sitemap.

**Référencement préservé** : mêmes URL, mêmes canonicals, même sitemap, mêmes 301 ; pas de changement de domaine.

**Coût prévu : 0 €** pour Pages et DNS (offres Free). L'audit du 27/11/2026 confirme qu'aucun abonnement payant ni moyen de paiement n'existe sur le compte cible ; à revérifier juste avant la bascule.

**Vérification indépendante des tests** : les résultats de la section 3 se reproduisent depuis la branche avec `IMD_CF=1 node build.mjs`, `npx wrangler pages dev dist`, puis `python3 scripts/interact.py http://localhost:8788 <chemin vers axe.min.js>` et `python3 scripts/test_autocomplete.py http://localhost:8788 <chemin vers axe.min.js>` (Playwright requis).

## 6. Annexe — intégration Cloudflare pour Claude Code et Codex (à lancer sur le Mac)

Principes Stravion Studio : vérifier l'existant, pas d'installation globale massive de skills, pas de CLI `cf` pour l'instant.

```bash
# 1. Vérifier l'existant
claude mcp list
claude plugin list 2>/dev/null
codex mcp list
grep -n -i cloudflare ~/.codex/config.toml 2>/dev/null
ls ~/.agents/skills 2>/dev/null | grep -i cloudflare

# 2. Claude Code : uniquement le serveur MCP officiel (pas le plugin complet ni les skills)
claude mcp add --transport http cloudflare https://mcp.cloudflare.com/mcp --scope user
#   puis dans Claude Code : /mcp → cloudflare → Authenticate (OAuth dans le navigateur)

# 3. Codex : uniquement le serveur MCP officiel (pas de « skills add --skill '*' --global »)
codex mcp add cloudflare --url https://mcp.cloudflare.com/mcp
codex mcp login cloudflare
```

Lors de l'autorisation OAuth, ne sélectionner que le compte Cloudflare concerné. Les skills Cloudflare pourront être ajoutés plus tard, un par un et au niveau du projet, si un besoin réel apparaît.

## 7. Compte rendu de la phase 1 (27/11/2026)

- **Projet** : `imdtransport` (compte `02de78bf7e23f7d7ce917c82bdfe2a6c`), relié à `yannto-blip/IMDTRANSPORT`. Application GitHub « Cloudflare Workers and Pages » installée en **Only select repositories** : ce seul dépôt.
- **Configuration** : branche de production `main`, aucun framework, `node build.mjs`, sortie `dist`, aucune variable.
- **Build de production `main` (eea8162)** : échec attendu (`build.mjs` absent de l'ancien site sur `main`). Aucun impact : aucun domaine rattaché, `imdtransport.fr` reste sur Vercel.
- **Preview `feat/cloudflare-pages`** : URL stable `https://feat-cloudflare-pages.imdtransport.pages.dev` (chaque commit a aussi son URL, ex. `https://12ef671f.imdtransport.pages.dev` pour 37edb83). Build réussi en 12 s, 13 pages, 6 redirections et 6 règles d'en-têtes reconnues.
- **Anomalie trouvée et corrigée (commit 7bd0d6b)** : en preview, `_headers` contenait deux blocs `/*` ; Cloudflare n'a gardé que le second (noindex), donc CSP, HSTS, `X-Frame-Options` et `Permissions-Policy` manquaient. `build.mjs` fusionne désormais les règles par chemin. Vérifié après redéploiement : tous présents.
- **Contrôles effectués sur la preview** : 12 pages principales en 200 avec `noindex, nofollow` et `X-Robots-Tag: noindex` ; `robots.txt` = `Disallow: /` ; page inexistante en 404 ; 6 anciennes URL redirigées vers la bonne cible ; `/page.html` → URL propre ; `_headers` et `_redirects` non publics (404) ; cache immuable CSS/JS, 7 jours images ; canonicals vers `https://imdtransport.fr` ; autocomplétion IGN réelle (2 requêtes acceptées par la CSP, coordonnées GPS récupérées) ; formulaire : URL `wa.me` et `mailto:imdtransport92@gmail.com` construites avec liens Google Maps (ouverture interceptée, rien envoyé).
- **Non vérifié** : code exact des redirections (301) — le navigateur suit la redirection sans exposer le code, mais les 6 règles sont déclarées en 301 et reconnues par Cloudflare ; affichage sur un vrai téléphone ; envoi réel WhatsApp/e-mail.
- **À savoir** : les déploiements automatiques sont actifs pour toutes les branches ; chaque push sur une branche `feat/*` crée une preview Cloudflare non indexée. La nouvelle adresse `pages.dev` a mis quelques minutes à devenir joignable.

## 8. Relevé DNS de `imdtransport.fr` (27/11/2026, lecture seule)

**Confirmé le 29/11/2026 dans le compte Hostinger titulaire** (qui ne contient que `imdtransport.fr`) : bureau d'enregistrement Hostinger, créé le 24/11/2026, expire le 24/11/2029, renouvellement automatique actif. Le premier relevé du 27/11 avait été fait depuis un autre compte Hostinger. Export conservé : `docs/dns/imdtransport.fr-hostinger-2026-11-29.zone`.

Éditeur DNS Hostinger : **2 enregistrements seulement**, identiques au relevé public ci-dessous. Aucune redirection Hostinger, aucune clé DNSSEC, historique : 2 mises à jour le 24/11/2026.

Relevé public (Google Public DNS), non exhaustif : un sous-domaine non interrogé ne peut pas être découvert de l'extérieur.

| Type | Nom | Valeur | Priorité | TTL |
|---|---|---|---|---|
| NS | imdtransport.fr | lunar.dns-parking.com | — | 86400 (≈21591 restant en cache) |
| NS | imdtransport.fr | solar.dns-parking.com | — | 86400 (idem) |
| SOA | imdtransport.fr | lunar.dns-parking.com dns.hostinger.com, série 2026112601 | — | 3600 |
| A | imdtransport.fr | 216.198.79.1 (Vercel) | — | 300 |
| CNAME | www.imdtransport.fr | 435b8d08864d0002.vercel-dns-017.com (Vercel) | — | 300 |

Absents : AAAA, MX (aucune messagerie sur le domaine), TXT (ni SPF, ni vérification Search Console, ni `_vercel`), CAA, `_dmarc`, `mail`, `ftp`, `autodiscover`.
**DNSSEC : désactivé** (aucun DS chez l'Afnic, aucune DNSKEY).

Conséquences pour la phase 2 : zone très simple (2 enregistrements utiles), aucun e-mail à préserver ; DNSSEC désactivé, donc rien à désactiver avant le changement de serveurs de noms ; les TTL de 300 s permettent un retour arrière rapide. Confirmé depuis le compte titulaire : aucun autre enregistrement. Le changement de serveurs de noms se fera depuis ce compte (onglet DNS / Serveurs de noms).

## 9. Compte rendu de la phase 2 (29/11/2026)

- Vérification préalable : aucune zone `imdtransport.fr` dans le compte (seul `bloomly.fr`, non modifié).
- Zone **`imdtransport.fr` ajoutée en offre Free** (0 $, aucun moyen de paiement) dans le compte `02de78bf7e23f7d7ce917c82bdfe2a6c`, le même que le projet Pages `imdtransport`. Import choisi : **saisie manuelle** (pas d'analyse automatique), pour maîtriser chaque enregistrement.
- Enregistrements saisis et comparés à l'export Hostinger :

| Type | Nom | Valeur Cloudflare | Valeur Hostinger | Proxy | TTL | Identique |
|---|---|---|---|---|---|---|
| A | imdtransport.fr | 216.198.79.1 | 216.198.79.1 | DNS uniquement | 300 (5 min) | oui |
| CNAME | www.imdtransport.fr | 435b8d08864d0002.vercel-dns-017.com | 435b8d08864d0002.vercel-dns-017.com | DNS uniquement | 300 (5 min) | oui |

- **Serveurs de noms attribués par Cloudflare : `joyce.ns.cloudflare.com` et `tate.ns.cloudflare.com`.** À saisir chez Hostinger en phase 3 seulement, à la place de `lunar.dns-parking.com` et `solar.dns-parking.com`.
- Statut de la zone : **en attente** (« Pending Nameserver Update »). Elle ne répond qu'aux requêtes adressées directement aux serveurs Cloudflare ; le public continue d'utiliser la zone Hostinger. Aucun impact sur le site en ligne.
- Réglages laissés par défaut à la création : politiques de robots IA « Autoriser » et « Bot Preference Sync » activé. Sans effet tant que les enregistrements sont en « DNS uniquement » ; à revoir avant tout passage en proxy.
- **Échéance** : selon la documentation Cloudflare, une zone restée en attente 28 jours est supprimée automatiquement, soit vers le **27/12/2026**. Passé ce délai, il suffira de la recréer (2 enregistrements).

## 10. Version finale et contrôles avant bascule (29/11/2026)

**Validations** : tous les points en attente validés par le dirigeant le 29/11/2026 (photo, logos, mentions légales, registre, visuels, robots IA). Détail : `docs/autorisations.md` et `docs/MISE-EN-PRODUCTION.md`.

**Modifications de la version finale** (branche `feat/cloudflare-pages`) :
- Mentions légales : registre des transporteurs (licence communautaire n° 2026 11 0003253, valable jusqu'au 16/10/2036) ; hébergeur Cloudflare, Inc. (mentions légales et politique de confidentialité) ; données légales marquées comme vérifiées.
- Production : en-tête `X-Robots-Tag: noindex` sur l'adresse technique `imdtransport.pages.dev` uniquement, pour éviter un doublon indexé ; `imdtransport.fr` reste indexable.

**Contrôles exécutés sur le build de production** (`CF_PAGES=1 CF_PAGES_BRANCH=main`, émulateur officiel `wrangler pages dev`) : 13 pages générées, contrôle automatique sans problème ; pages en `index, follow`, `robots.txt` et `sitemap.xml` de production ; CSP, HSTS, `X-Frame-Options`, `Permissions-Policy` présents ; 6 redirections en **301** vers la bonne cible (code vérifié), `.html` → 308 vers l'URL propre, page inconnue en 404 ; 57/57 tests de parcours et formulaire, 61/61 tests d'autocomplétion ; axe-core 0 violation sur 12 pages × 2 largeurs ; aucune requête tierce au chargement.

## 11. Phase 3 — déroulé prévu (à lancer uniquement sur feu vert)

Ordre conçu pour que le site reste servi à chaque étape.

1. **Fusion** de `feat/cloudflare-pages` dans `main` (pull request GitHub). Effets : Cloudflare construit la production sur `imdtransport.pages.dev` ; Vercel, toujours relié au dépôt, publie aussi la nouvelle version sur `imdtransport.fr` (même contenu) tant que les serveurs de noms n'ont pas changé.
2. **Contrôle** de `https://imdtransport.pages.dev` : pages, formulaire, en-têtes, `X-Robots-Tag: noindex`.
3. **Pages → Domaines personnalisés** : ajouter `imdtransport.fr` puis `www.imdtransport.fr`. Cloudflare remplace les deux enregistrements Vercel de la zone (encore inactive) par des enregistrements vers Pages. Sans effet public tant que les serveurs de noms n'ont pas changé.
4. **Règle de redirection** de zone `www` → `https://imdtransport.fr` (301, chemin et paramètres conservés), offre Free.
5. Zone : désactiver « Bot Preference Sync » pour que le `robots.txt` du site reste celui publié (robots IA autorisés, choix validé).
6. **Hostinger (compte titulaire)** : remplacer `lunar.dns-parking.com` / `solar.dns-parking.com` par `joyce.ns.cloudflare.com` / `tate.ns.cloudflare.com`. DNSSEC déjà désactivé.
7. Attendre l'activation de la zone (en général 1 à 2 h, jusqu'à 24 h), puis vérifier : zone « Active », deux domaines personnalisés « Actif », certificats HTTPS émis.
8. **Contrôles finaux** sur `https://imdtransport.fr` et `https://www.imdtransport.fr` : accueil, prestations, redirections 301, 404, `robots.txt`, `sitemap.xml`, en-têtes, formulaire WhatsApp/e-mail, autocomplétion IGN.
9. **Après** : Search Console (propriété domaine, TXT dans la zone Cloudflare, sitemap) ; garder le projet Vercel 2 semaines puis retirer le domaine et le projet.

**Retour arrière** : dans la zone Cloudflare, retirer les domaines personnalisés Pages et remettre `A @ 216.198.79.1` et `CNAME www 435b8d08864d0002.vercel-dns-017.com` en « DNS uniquement » (TTL 300) ; effet en quelques minutes. Revenir aux serveurs de noms Hostinger seulement en dernier recours (propagation jusqu'à 48 h).

**Échéance** : bascule à faire avant le 27/12/2026 environ (suppression automatique d'une zone restée 28 jours en attente).

## 12. Compte rendu de la phase 3 — bascule (29/11/2026)

Autorisée par Yann le 29/11/2026 à 15:16.

| Heure | Action |
|---|---|
| 15:17 | Fusion de `feat/cloudflare-pages` dans `main` (commit `4797aa2`). Build de production Cloudflare réussi (`imdtransport.pages.dev`) ; Vercel a aussi publié la nouvelle version sur le domaine (continuité). |
| 15:18 | Règle de redirection de zone : `https://www.imdtransport.fr/*` → `https://imdtransport.fr/${1}`, 301, chaîne de requête conservée. |
| 15:20 | Hostinger (compte titulaire) : serveurs de noms remplacés par `joyce.ns.cloudflare.com` et `tate.ns.cloudflare.com`. Registre Afnic à jour à 15:20. |
| ≈15:45 | Zone `imdtransport.fr` **active** sur Cloudflare. |
| 15:48 | Pages → domaines personnalisés `imdtransport.fr` et `www.imdtransport.fr` : enregistrements Vercel remplacés par `CNAME imdtransport.pages.dev` (proxy). Les deux domaines « Actif, SSL activé » en quelques minutes. |
| 15:49 | AI Crawl Control : **Bot Preference Sync désactivé** (Cloudflare n'ajoute rien au `robots.txt`). |

**Écart au plan** : Cloudflare refuse de rattacher un domaine apex à Pages tant que la zone n'est pas active ; les serveurs de noms ont donc été changés avant le rattachement. Aucune coupure : pendant l'attente, la zone renvoyait vers Vercel, qui servait déjà la nouvelle version.

**Contrôles via Cloudflare** (navigateur passant par le réseau Cloudflare, point de présence CDG, TLS 1.3, HTTP/2 ; `server: cloudflare`, `cf-ray` présent) :
- HTTPS valide sur `imdtransport.fr` et `www.imdtransport.fr` ; `http://www.imdtransport.fr/zones-intervention?x=1` aboutit à `https://imdtransport.fr/zones-intervention?x=1`.
- 12 pages en 200, **aucun `X-Robots-Tag`**, balise `index, follow` ; page inconnue en 404 (`noindex`) ; `_headers` et `_redirects` non publics.
- 6 anciennes URL redirigées vers la bonne cible ; `.html` → URL propre.
- En-têtes : CSP (avec `data.geopf.fr`), HSTS 2 ans, `X-Frame-Options: DENY`, `Permissions-Policy`, `nosniff`.
- `robots.txt` identique au fichier du site : `User-agent: *` / `Allow: /`, robots IA autorisés (lignes de blocage commentées), `Sitemap: https://imdtransport.fr/sitemap.xml`.
- `sitemap.xml` : 12 URL, toutes sur `https://imdtransport.fr`.
- Mentions légales : licence communautaire n° 2026 11 0003253 et hébergeur Cloudflare, Inc. présents.
- Formulaire : autocomplétion IGN réelle (2 requêtes, coordonnées GPS), liens `wa.me/33688494533` et `mailto:imdtransport92@gmail.com` construits avec liens Google Maps (ouverture interceptée, rien envoyé) ; aucune requête tierce au chargement.
- `imdtransport.pages.dev` : `X-Robots-Tag: noindex` (contrôlé après la fusion).
- DNS publics (Cloudflare 1.1.1.1, Google 8.8.8.8) : `imdtransport.fr` et `www` résolus vers Cloudflare (104.21.85.248, 172.67.212.252, IPv6 2606:4700::).

**Propagation** : certains résolveurs (dont celui de la box de Yann) gardent encore en cache les anciens serveurs Hostinger (TTL jusqu'à 24 h) et envoient vers Vercel, qui sert la même version. Aucune action requise.

**Retour arrière** (non utilisé) : retirer les deux domaines personnalisés Pages, remettre `A @ 216.198.79.1` et `CNAME www 435b8d08864d0002.vercel-dns-017.com` en « DNS uniquement ». Projet Vercel conservé.

**Reste à faire (hors phase 3)** : Search Console (propriété domaine via TXT dans la zone Cloudflare, soumission du sitemap) ; après 2 semaines sans incident, retirer le domaine du projet Vercel ; Hostinger conserve encore une copie de l'ancienne zone (sans effet, peut rester).
