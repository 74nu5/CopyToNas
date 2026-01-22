# Documentation CopyToNas - Static Web App

Ce dossier contient la documentation statique de CopyToNas, conçue pour être hébergée sur Azure Static Web Apps.

## 📄 Pages Disponibles

- **index.html** - Page d'accueil avec présentation générale
- **getting-started.html** - Guide de démarrage et installation
- **configuration.html** - Options et paramètres de configuration
- **api-reference.html** - Référence complète de l'API CLI et des services

## 🚀 Déploiement sur Azure Static Web Apps

### Prérequis

- Compte Azure actif
- Azure CLI installé (optionnel)
- Accès au portail Azure

### Méthode 1: Déploiement via le Portail Azure

1. **Créer une Static Web App**
   - Connectez-vous au [portail Azure](https://portal.azure.com)
   - Cliquez sur "Create a resource" > "Static Web App"
   - Remplissez les informations:
     - **Name**: `copytonas-docs` (ou votre nom choisi)
     - **Region**: Choisissez la région la plus proche
     - **Source**: GitHub (ou Azure DevOps)
     - **Repository**: Sélectionnez votre dépôt
     - **Branch**: `main` ou votre branche principale

2. **Configuration du Build**
   - **App location**: `/static`
   - **API location**: (laisser vide)
   - **Output location**: (laisser vide)

3. **Déployer**
   - Cliquez sur "Review + create"
   - Azure créera automatiquement un workflow GitHub Actions
   - Le déploiement se fera automatiquement à chaque push

### Méthode 2: Déploiement via Azure CLI

```bash
# Installer Azure Static Web Apps CLI
npm install -g @azure/static-web-apps-cli

# Se connecter à Azure
az login

# Créer la Static Web App
az staticwebapp create \
  --name copytonas-docs \
  --resource-group votre-resource-group \
  --source https://github.com/votre-repo/CopyToNas \
  --location "West Europe" \
  --branch main \
  --app-location "/static" \
  --login-with-github
```

### Méthode 3: Déploiement Manuel avec SWA CLI

```bash
# Installer SWA CLI
npm install -g @azure/static-web-apps-cli

# Se placer dans le dossier static
cd /chemin/vers/CopyToNas/static

# Démarrer en local pour tester
swa start

# Déployer vers Azure
swa deploy --app-location . --deployment-token <DEPLOYMENT_TOKEN>
```

## 🔧 Configuration

Le fichier `staticwebapp.config.json` contient:

- **Routes**: Configuration des chemins et des en-têtes HTTP
- **Navigation Fallback**: Redirection vers index.html pour les routes non trouvées
- **Headers de Sécurité**: Protection XSS, MIME sniffing, etc.
- **Cache Control**: Optimisation du cache (1 heure)

### Personnalisation

Pour modifier les en-têtes de cache, éditez `staticwebapp.config.json`:

```json
{
  "routes": [
    {
      "route": "/index.html",
      "headers": {
        "cache-control": "public, max-age=7200"
      }
    }
  ]
}
```

## 🌐 Domaine Personnalisé

Pour ajouter un domaine personnalisé:

1. Accédez à votre Static Web App dans le portail Azure
2. Cliquez sur "Custom domains"
3. Cliquez sur "Add"
4. Entrez votre domaine (ex: `docs.copytonas.com`)
5. Suivez les instructions pour configurer les enregistrements DNS

### Configuration DNS

Ajoutez un enregistrement CNAME dans votre DNS:

```
CNAME docs.copytonas.com -> <votre-static-app>.azurestaticapps.net
```

## 📊 Monitoring

Azure Static Web Apps fournit:

- **Application Insights**: Monitoring des performances
- **Analytics**: Statistiques de trafic
- **Logs**: Journaux d'accès et d'erreurs

Accédez-y via le portail Azure > votre Static Web App > "Application Insights".

## 🔒 Sécurité

Les en-têtes de sécurité suivants sont configurés:

- **X-Content-Type-Options**: `nosniff` (empêche le MIME sniffing)
- **X-Frame-Options**: `DENY` (protection contre le clickjacking)
- **X-XSS-Protection**: `1; mode=block` (protection XSS)
- **Referrer-Policy**: `strict-origin-when-cross-origin`

## 🧪 Test en Local

Pour tester localement avant le déploiement:

```bash
# Option 1: Serveur HTTP simple Python
cd static
python3 -m http.server 8000

# Option 2: SWA CLI
npm install -g @azure/static-web-apps-cli
cd static
swa start

# Option 3: live-server (Node.js)
npm install -g live-server
cd static
live-server
```

Ouvrez ensuite `http://localhost:8000` dans votre navigateur.

## 📝 Structure des Fichiers

```
static/
├── index.html                    # Page d'accueil
├── getting-started.html          # Guide de démarrage
├── configuration.html            # Configuration
├── api-reference.html            # Référence API
├── staticwebapp.config.json      # Configuration Azure
└── README.md                     # Ce fichier
```

## 🔄 Workflow GitHub Actions

Azure crée automatiquement un workflow `.github/workflows/azure-static-web-apps-*.yml`:

```yaml
name: Azure Static Web Apps CI/CD

on:
  push:
    branches:
      - main
  pull_request:
    types: [opened, synchronize, reopened, closed]
    branches:
      - main

jobs:
  build_and_deploy_job:
    runs-on: ubuntu-latest
    name: Build and Deploy Job
    steps:
      - uses: actions/checkout@v3
      - name: Build And Deploy
        uses: Azure/static-web-apps-deploy@v1
        with:
          azure_static_web_apps_api_token: ${{ secrets.AZURE_STATIC_WEB_APPS_API_TOKEN }}
          repo_token: ${{ secrets.GITHUB_TOKEN }}
          action: "upload"
          app_location: "/static"
```

## ✅ Checklist de Déploiement

- [ ] Compte Azure créé et actif
- [ ] Dépôt GitHub/Azure DevOps configuré
- [ ] Static Web App créée dans Azure
- [ ] Workflow GitHub Actions fonctionnel
- [ ] Test local effectué
- [ ] Premier déploiement réussi
- [ ] Domaine personnalisé configuré (optionnel)
- [ ] SSL/TLS activé (automatique avec Azure)
- [ ] Application Insights configuré (optionnel)

## 🆘 Dépannage

### Le déploiement échoue

- Vérifiez les logs dans GitHub Actions
- Assurez-vous que le token de déploiement est valide
- Vérifiez que `app_location` pointe vers `/static`

### Les fichiers ne se chargent pas

- Vérifiez que tous les fichiers HTML sont présents
- Testez en local avec `swa start`
- Vérifiez la configuration dans `staticwebapp.config.json`

### Erreurs 404

- Assurez-vous que `navigationFallback` est configuré
- Vérifiez que les routes sont correctement définies

## 📚 Ressources

- [Documentation Azure Static Web Apps](https://docs.microsoft.com/azure/static-web-apps/)
- [SWA CLI Documentation](https://azure.github.io/static-web-apps-cli/)
- [Configuration de staticwebapp.config.json](https://docs.microsoft.com/azure/static-web-apps/configuration)

## 📧 Support

Pour toute question ou problème, ouvrez une issue sur le dépôt GitHub.
