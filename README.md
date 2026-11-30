# Mes acquis musicaux — v1.0

Application indépendante d’entretien des compétences d’improvisation Blues et Jazz. Elle ne modifie aucun fichier, aucune séance ni aucune validation dans les applications sources. Les données existantes sont lues dans Supabase ; les réactivations sont enregistrées dans des tables dédiées.

## Cahier des charges et fonctionnement

- Référentiel issu des documents Word du parcours Blues (135 blocs actifs) et Jazz (222 semaines). Les 357 fiches conservent leurs objectifs, travaux concrets, critères de validation et consignes d’oreille disponibles ; elles sont catégorisées par familles, contextes, étiquettes et trois niveaux de priorité. La bibliothèque de remédiation Blues S1–36 n’est pas comptée comme de nouveaux acquis.
- Éligibilité : seuls les blocs marqués maîtrisés dans le parcours source peuvent faire l’objet d’un entretien. Les deux parcours sont distincts. Les signaux qualitatifs ne valident ni n’invalident un bloc source.
- Budget hebdomadaire commun : 20, 25 (par défaut) ou 30 minutes. Durées de travail et bilan inclus ; aucun rattrapage imposé. La base contrôle un plafond absolu de 30 minutes, y compris si plusieurs appareils sont utilisés.
- Moteur adaptatif : priorité aux fondamentaux, à l’ancienneté du dernier entretien, aux fragilités, aux prochaines étapes et à la diversité. Réussite à froid → espacement ; reprise → rappel rapproché ; échec → remédiation ciblée puis retour à la référence. Transfert uniquement vers un contexte déjà acquis. Le moteur produit les variantes à partir des fiches sources et de modèles de remédiation ; les modèles sur les premiers blocs ont été détaillés individuellement, les blocs ultérieurs utilisent des règles par famille et les consignes sources.
- Synchronisation : lecture lors de l’ouverture, sur actualisation ou au retour à l’application/connectivité ; consolidation des séances par identifiants, horloges et suppressions ; les corrections des sources invalident la clé de cache correspondante. Le journal des entretiens est séparé. Le tableau de bord et les autres parcours ne sont pas modifiés.
- IA facultative : après consentement dans Réglages, une Edge Function authentifiée analyse les observations nouvelles ou modifiées, renvoie des signaux structurés et conserve les résultats en cache. Pas d'envoi d’audio ni de clé OpenAI au navigateur. Limite de 16 appels par mois, par compte, jusqu’à 8 observations par appel ; il ne s’agit pas d’un plafond monétaire. Sans API, les heuristiques textuelles indiquent les signaux à vérifier.
- La disponibilité à froid, l’acquisition historique et le transfert ne se confondent pas. Autoévaluation indispensable ; aucune analyse audio ni vérification automatique du jeu musical.

## Installation sur GitHub Pages

1. Créer un dépôt **mes-acquis-musicaux** indépendant, initialisé par un README. GitHub Pages doit être disponible pour sa visibilité. Le code est statique et ne contient ni journal personnel, ni secret OpenAI, ni mot de passe.
2. Copier à sa racine `index.html`, `style.css`, `engine.js`, `app.js`, `icon.svg`, `apple-touch-icon.png`, `manifest.webmanifest`. Activer Settings → Pages → Deploy from a branch → main / (root).
3. Ouvrir l’URL publiée dans Safari, se connecter avec le même compte Supabase que pour les applications Blues et Jazz, vérifier les compteurs d’acquis et la synchronisation, puis ajouter à l’écran d’accueil. Ne pas utiliser un compte créé à part : le référentiel est associé au compte existant.
4. Ne pas copier le code dans un dépôt des applications existantes.

## Activation facultative de l’IA

Le moteur fonctionne sans IA. La fonction serveur `piano-acquis-analyse-v1` a été déployée dans le projet Supabase existant. Configurer un projet OpenAI API et sa facturation (distincte de ChatGPT), puis dans Supabase → Edge Functions → Secrets, créer `PIANO_ACQUIS_OPENAI_KEY` avec la clé dédiée. Ne jamais coller la clé dans une conversation, dans GitHub ou dans le HTML. Facultatif : secret `PIANO_ACQUIS_OPENAI_MODEL` pour choisir un modèle compatible avec les sorties structurées ; la valeur par défaut est `gpt-4.1-mini`. Ensuite ouvrir l’application, Réglages → autoriser l’analyse des observations. La première activation doit être vérifiée par un appel authentifié réel. Prévoir un budget et des alertes OpenAI : le quota de requêtes ne constitue pas un plafond financier exact.

## Vérifications réalisées

- Contrôle des 135 + 222 fiches en base, et politiques RLS des nouvelles tables.
- Tests unitaires JS : éligibilité, budget, rotation, remédiation, intervalles, fusion et corrections des séances, semaine en Europe/Paris.
- Test du plafond de 30 minutes dans Supabase (données de test annulées).
- Test Chromium sur maquette mobile et réponses API simulées : connexion, lecture, proposition, enregistrement, historique, filtres, réglages et mode sans IA ; aucune écriture vers les sources.
- La connexion réelle depuis l’iPad et l’analyse OpenAI réelle restent à valider après publication et configuration de la clé. Cette version ne contient pas encore de modification du tableau de bord, conformément au périmètre convenu.
