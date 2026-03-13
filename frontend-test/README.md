# Mini-Frontend — Test Configuration Cognito (Membre A)

Page HTML **autonome** (aucune dépendance, aucun build) pour vérifier que la configuration AWS Cognito du Membre A est opérationnelle.

## Configuration intégrée

| Paramètre      | Valeur                        |
|----------------|-------------------------------|
| Région         | `us-east-1`                   |
| User Pool ID   | `us-east-1_SBY9LgqaI`        |
| Client ID      | `11as6kakgkthibrv7rjvrsget2`  |
| Client Secret  | *(à renseigner dans `CFG.clientSecret` de `index.html`)* |

> **Important — SECRET_HASH** : le App Client Cognito est configuré **avec** un secret.
> Avant d'utiliser cette page, remplacez `REMPLACEZ_PAR_VOTRE_CLIENT_SECRET` dans la variable `CFG` (ligne `clientSecret`) par la valeur affichée dans :
> **AWS Console → Cognito → User Pools → `us-east-1_SBY9LgqaI` → App clients → `11as6kakgkthibrv7rjvrsget2` → Afficher le secret client**
>
> La page calcule automatiquement le `SECRET_HASH` (HMAC-SHA256 via Web Crypto API) et l'inclut dans chaque appel Cognito.

## Comment l'utiliser

### Option 1 — Ouvrir directement dans le navigateur

Double-cliquez sur `index.html` ou faites glisser le fichier dans votre navigateur.

### Option 2 — Serveur local (recommandé pour éviter les restrictions CORS)

```bash
# Python 3
python3 -m http.server 8080 --directory frontend-test
# Puis ouvrez http://localhost:8080 dans votre navigateur
```

## Fonctionnalités testées

| Carte | Action Cognito testée |
|-------|-----------------------|
| 📝 **Inscription** | `SignUp` — crée un nouveau compte utilisateur |
| ✉️ **Confirmation** | `ConfirmSignUp` — valide le code reçu par e-mail |
| 🔑 **Connexion** | `InitiateAuth` (USER_PASSWORD_AUTH) — retourne les tokens JWT |
| 🔄 **Renvoyer le code** | `ResendConfirmationCode` — renvoie le code de vérification |
| 🎫 **Token JWT** | Affichage du IdToken décodé après connexion réussie |
| 🚪 **Déconnexion** | Efface la session locale (sessionStorage) |

## Flux de test recommandé

1. **Inscription** → entrez une adresse e-mail valide + mot de passe fort (`MonMdp@2026`)
2. Vérifiez votre boîte e-mail → récupérez le code à 6 chiffres
3. **Confirmation** → collez le code et confirmez
4. **Connexion** → avec les mêmes identifiants
5. ✅ Si le token JWT apparaît en vert → la configuration Cognito est valide !

## Notes techniques

- **Aucun SDK externe** : les appels sont faits directement vers `https://cognito-idp.us-east-1.amazonaws.com/` via `fetch()`.
- **`USER_PASSWORD_AUTH`** doit être activé dans le client d'application Cognito (App Client). Si vous obtenez une erreur `NotAuthorizedException: Incorrect username or password` ou `InvalidParameterException`, vérifiez que ce flux est bien activé dans la console AWS → Cognito → App clients → Edit → Auth flows.
- **`SECRET_HASH`** : lorsque le App Client Cognito est configuré avec un secret, chaque appel API doit inclure un `SECRET_HASH` calculé avec HMAC-SHA256. Cette page calcule ce hash automatiquement via l'API `crypto.subtle` du navigateur (Web Crypto API — disponible en HTTPS ou sur `localhost`). Renseignez `CFG.clientSecret` avec la valeur du secret client disponible dans la console AWS.
- Le token est sauvegardé dans `sessionStorage` et restauré automatiquement au rechargement de la page (tant qu'il n'est pas expiré).
