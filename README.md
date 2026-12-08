# Mettre Lou en ligne (gratuit, environ 30 minutes, sans rien installer)

À la fin, Lou aura sa propre adresse, du genre `lou-xxx.vercel.app`, que tu pourras envoyer à tes proches. Ils n'auront besoin d'aucun compte.

## Ce que contient ce dossier

| Fichier | À quoi il sert |
|---|---|
| `public/index.html` | La page : la boule, les flammes, la musique, le journal, la voix et le micro du navigateur |
| `api/chat.js` | Le petit serveur : il ajoute la personnalité de Lou et interroge Claude. **C'est lui qui garde ta clé secrète.** |
| `package.json` | Indique à Vercel d'installer la bibliothèque officielle de Claude |

## Ce que ça coûte

- **Hébergement Vercel** : 0 € (offre gratuite « Hobby »).
- **Voix et micro** : 0 €, c'est le navigateur qui s'en charge.
- **L'IA (Claude Haiku)** : tu paies à l'usage. Une conversation de 20 échanges coûte **moins d'un centime**. Avec 5 € de crédit, tes proches peuvent parler à Lou des centaines de fois.

---

## Étape 1 : la clé de l'IA (10 min)

1. Va sur **console.anthropic.com** et crée un compte. Ce n'est pas le même compte que claude.ai.
2. Dans **Billing**, ajoute un petit crédit, par exemple 5 €.
3. **Important** : dans **Limits**, fixe une limite de dépenses mensuelle, par exemple 5 €. Ainsi, quoi qu'il arrive, tu ne pourras jamais payer plus.
4. Dans **API Keys**, clique sur **Create Key** et nomme-la « lou ». Copie la clé (elle commence par `sk-ant-`) et garde-la de côté.

> ⚠️ Cette clé, c'est comme ta carte bancaire : ne l'envoie à personne, ne la colle jamais dans un fichier et ne la publie pas sur GitHub. Elle va uniquement dans Vercel, à l'étape 3. Si elle fuit, supprime-la dans la console et crée-en une autre.

## Étape 2 : mettre les fichiers sur GitHub (10 min)

1. Crée un compte sur **github.com**.
2. En haut à droite, clique sur **+** puis **New repository**. Nomme-le `lou` et choisis **Private**, puis clique sur **Create repository**.
3. Sur la page suivante, clique sur le lien **uploading an existing file**.
4. Fais glisser **le contenu** de ce dossier : les dossiers `api` et `public`, et les fichiers `package.json` et `README.md`. Vérifie que les dossiers `api` et `public` apparaissent bien avec leurs fichiers.
5. Clique sur **Commit changes**.

## Étape 3 : mettre en ligne avec Vercel (5 min)

1. Va sur **vercel.com**, puis **Sign Up** et **Continue with GitHub**. Choisis l'offre **Hobby**, qui est gratuite.
2. Clique sur **Add New… → Project**, puis sur **Import** à côté de ton dépôt `lou` (autorise Vercel à y accéder si on te le demande).
3. Avant de déployer, ouvre **Environment Variables** et ajoute :
   - Name : `ANTHROPIC_API_KEY`
   - Value : la clé copiée à l'étape 1
4. Clique sur **Deploy**. Après une minute environ, Vercel te donne l'adresse de ton site.

## Étape 4 : tester

1. Ouvre l'adresse dans **Chrome** ou **Edge** (sur ordinateur ou sur Android), ou dans **Safari** sur iPhone.
2. Choisis Lou, entre, touche la boule et autorise le micro.
3. Si quelque chose ne va pas, le message sous la boule te dit quoi :
   - « clé manquante » : la variable `ANTHROPIC_API_KEY` est absente ou mal recopiée. Corrige-la dans Vercel (**Settings → Environment Variables**), puis **Deployments → Redeploy**.
   - « ce navigateur ne sait pas écouter » : Firefox ne gère pas le micro. Tu peux écrire en bas, ou passer à Chrome.

## Modifier Lou plus tard

- **Son caractère** : modifie le texte `rules` dans `api/chat.js`, directement sur GitHub (icône crayon). Vercel remet le site à jour tout seul en une minute.
- **Changer de modèle** : ajoute dans Vercel une variable `LOU_MODEL`, par exemple `claude-sonnet-5-5`, pour des réponses plus fines, mais nettement plus chères (vérifie les tarifs dans la console).

## Ce qu'il faut savoir (honnêtement)

- **La voix** dépend de l'appareil. Sur Chrome et Edge, il y a souvent des voix « Google » ou « Natural » assez naturelles. Sur d'anciens téléphones, la voix peut sonner robotique. Le bouton « Voix » permet d'essayer les voix disponibles.
- **Le journal** est enregistré dans le navigateur de chaque personne, pas dans un compte. Si elle change de téléphone ou vide son historique, ses pages disparaissent. Les comptes avec sauvegarde en ligne pourront venir dans une prochaine version.
- **Protection contre les abus** : le serveur limite chaque visiteur à 40 messages par tranche de 10 minutes. La vraie sécurité reste la limite de dépenses fixée à l'étape 1.
- **Vie privée** : les messages passent par Anthropic, le temps que Claude réponde. Ni toi ni Vercel ne les stockez. Dis-le à tes testeurs.
- **Cadre** : pour l'instant, c'est un test entre proches, pas un service médical. Avant de l'ouvrir au public ou de le faire payer, il faudra des mentions légales et une politique de confidentialité, puisque ce sont des données sensibles au sens du RGPD.
