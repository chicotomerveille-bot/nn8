# ⚡ n8n + OpenRouter — Automatisations Pro

20 workflows n8n prêts à l'emploi pour **Comptables**, **Gérants PME**, **Juristes** et **Commerciaux**.  
Propulsé par l'API **OpenRouter** (gratuit avec `mistral-7b-instruct:free`).

## 🚀 Déploiement rapide

### Option 1 — Vercel (recommandé, 1 clic)

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/TON_USERNAME/n8n-pro-workflows)

1. Clique sur le bouton ci-dessus
2. Connecte ton compte GitHub
3. Clique **Deploy** — c'est tout ✅

### Option 2 — GitHub Pages

1. Fork ce repo
2. Va dans **Settings → Pages**
3. Source : **Deploy from a branch** → `main` → `/ (root)`
4. Ton site sera dispo sur `https://TON_USERNAME.github.io/n8n-pro-workflows`

### Option 3 — En local

```bash
git clone https://github.com/TON_USERNAME/n8n-pro-workflows
cd n8n-pro-workflows
# Ouvrir index.html dans ton navigateur
open index.html
```

---

## 🔧 Configuration OpenRouter

1. Crée un compte sur [openrouter.ai](https://openrouter.ai)
2. Génère une clé API sur [openrouter.ai/keys](https://openrouter.ai/keys)
3. Dans chaque workflow n8n, remplace `YOUR_OPENROUTER_API_KEY` par ta clé

**Modèles recommandés :**
- `mistralai/mistral-7b-instruct:free` — Gratuit
- `anthropic/claude-3-haiku` — Rapide et précis
- `openai/gpt-4o-mini` — Bon rapport qualité/prix

---

## 📋 Workflows inclus

### 🧮 Comptable
| # | Workflow | Déclencheur |
|---|----------|-------------|
| 1 | Analyse factures par email | Email IMAP |
| 2 | Relances impayés automatiques | Planifié (9h L-V) |
| 3 | Catégorisation dépenses IA | Webhook |
| 4 | Rapport financier mensuel | Planifié (1er du mois) |
| 5 | Détection anomalies comptables | Planifié (18h L-V) |

### 💼 Gérant PME
| # | Workflow | Déclencheur |
|---|----------|-------------|
| 1 | Briefing quotidien dirigeant | Planifié (7h L-V) |
| 2 | Compte-rendu réunion auto | Webhook |
| 3 | Veille concurrentielle | Planifié (Lundi 8h) |
| 4 | Onboarding collaborateur | Webhook |
| 5 | Suivi satisfaction NPS | Planifié (1er du mois) |

### ⚖️ Juriste / Avocat
| # | Workflow | Déclencheur |
|---|----------|-------------|
| 1 | Analyse contrat et risques | Webhook |
| 2 | Veille juridique hebdo | Planifié (Vendredi 7h) |
| 3 | Rédaction mise en demeure | Webhook |
| 4 | Alertes délais procéduraux | Planifié (8h L-V) |
| 5 | Fiches jurisprudence auto | Webhook |

### 🤝 Commercial / Sales
| # | Workflow | Déclencheur |
|---|----------|-------------|
| 1 | Qualification leads entrants | Webhook |
| 2 | Propositions commerciales auto | Webhook |
| 3 | Séquence nurturing 5 emails | Planifié (Lu/Me/Ve) |
| 4 | Gestion objections IA | Webhook |
| 5 | Rapport pipeline hebdo | Planifié (Vendredi 17h) |

---

## 📦 Structure du projet

```
n8n-pro-workflows/
├── index.html       # Application complète (single-file)
├── vercel.json      # Config déploiement Vercel
└── README.md        # Ce fichier
```

---

## 🛠️ Comment utiliser un workflow

1. Sur le site, clique **📋 Copier JSON** sur le workflow souhaité
2. Dans n8n : **Menu → Workflows → Import from JSON → Coller**
3. Remplace les variables :
   - `YOUR_OPENROUTER_API_KEY` → ta clé OpenRouter
   - `VOTRE_GOOGLE_SHEET_ID` → l'ID de ton Google Sheet
   - `VOTRE_NOTION_DATABASE_ID` → l'ID de ta base Notion
4. Configure les credentials (Gmail, Slack, Notion…)
5. **Active** le workflow ✅

---

## 📄 Licence

MIT — Libre d'utilisation, modification et distribution.
