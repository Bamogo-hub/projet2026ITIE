# 🚀 Guide de déploiement sur Render (gratuit)
## Registre National des Bénéficiaires Effectifs
### Ministère de la Justice — République du Sénégal

---

## Étape 1 — Pousser le code sur GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/VOTRE_NOM/registre-beneficiaires.git
git push -u origin main
```

---

## Étape 2 — Créer la base PostgreSQL sur Render

1. **render.com** → Nouveau compte / Se connecter
2. **New +** → **PostgreSQL**
3. Remplir :
   - Name : `beneficiaires-db`
   - Region : **Frankfurt** (EU, plus proche du Sénégal)
   - Plan : **Free**
4. **Create Database**
5. Copier la valeur **Internal Database URL** (commence par `postgresql://...`)

---

## Étape 3 — Créer le Web Service

1. **New +** → **Web Service**
2. Connecter votre repo GitHub
3. Remplir :
   - Name : `registre-beneficiaires-sn`
   - Region : **Frankfurt**
   - Runtime : **Python 3**
   - Build Command : `pip install -r requirements.txt`
   - Start Command : `gunicorn app:app`
   - Plan : **Free**
4. **Add Environment Variables** :

| Variable | Valeur |
|----------|--------|
| `DATABASE_URL` | (coller l'Internal Database URL de l'étape 2) |
| `SECRET_KEY` | (générer avec : `python -c "import secrets; print(secrets.token_hex(32))"`) |
| `UPLOAD_FOLDER` | `/tmp/uploads` |

5. **Create Web Service** → attendre le déploiement (~3 min)

La base de données est créée **automatiquement** au premier démarrage. ✅

---

## Comptes par défaut (changer immédiatement !)

| Rôle | Email | Mot de passe |
|------|-------|--------------|
| Administrateur | admin@justice.sn | Admin@2024 |
| Utilisateur | user@justice.sn | User@2024 |

---

## Infos techniques

- **Python** : 3.14 (dernière version Render) ✅
- **Driver PostgreSQL** : `psycopg` v3 (compatible Python 3.14) ✅
- **Pas de migrations** : `db.create_all()` crée les tables automatiquement ✅
- **Fichiers uploadés** : stockés dans `/tmp/uploads` (temporaire sur Render Free)

## ⚠️ Limitation plan gratuit Render

- Le serveur "dort" après 15 min d'inactivité (réveil en ~30 secondes)
- Les fichiers uploadés sont perdus au redémarrage (`/tmp` est éphémère)
- Pour des fichiers persistants : ajouter **Cloudinary** (gratuit jusqu'à 25 Go)

---

Votre app sera accessible sur :
`https://registre-beneficiaires-sn.onrender.com`
