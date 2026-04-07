# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Contexte du projet

Ce répertoire est dédié au développement de workflows n8n assisté par IA, via le serveur MCP **n8n-mcp** et les skills **n8n-skills**. L'objectif est de créer, valider et gérer des workflows n8n en utilisant Claude comme assistant.

---

## Serveur MCP : n8n-mcp

Le serveur MCP expose 20 outils permettant à Claude d'interagir directement avec n8n.

### Configuration Claude Desktop

Fichier : `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "n8n-mcp": {
      "command": "npx",
      "args": ["n8n-mcp"],
      "env": {
        "MCP_MODE": "stdio",
        "LOG_LEVEL": "error",
        "N8N_API_URL": "http://<ton-instance-n8n>:5678",
        "N8N_API_KEY": "<ta-clé-api>"
      }
    }
  }
}
```

### Variables d'environnement

| Variable | Description |
|---|---|
| `MCP_MODE` | `stdio` pour Claude Desktop (obligatoire) |
| `N8N_API_URL` | URL de l'instance n8n |
| `N8N_API_KEY` | Clé API n8n |
| `LOG_LEVEL` | Verbosité des logs (`error`, `info`, `debug`) |
| `N8N_MCP_TELEMETRY_DISABLED` | Désactiver la télémétrie |

### Outils MCP disponibles (20)

**Documentation (sans API n8n) :**
- `tools_documentation`, `search_nodes`, `get_node`, `validate_node`, `validate_workflow`, `search_templates`, `get_template`

**Gestion de workflows (nécessitent `N8N_API_URL` + `N8N_API_KEY`) :**
- `n8n_create_workflow`, `n8n_get_workflow`, `n8n_update_full_workflow`, `n8n_update_partial_workflow`, `n8n_delete_workflow`, `n8n_list_workflows`, `n8n_validate_workflow`, `n8n_autofix_workflow`, `n8n_workflow_versions`, `n8n_deploy_template`, `n8n_test_workflow`, `n8n_executions`, `n8n_health_check`

### Couverture

- 1 084 nodes indexés (537 core + 547 community)
- 2 709 templates de workflows
- 87% de couverture de documentation

---

## Skills n8n : n8n-skills

Suite de 7 skills Claude Code pour construire des workflows n8n production-ready.

### Installation

```bash
# Via Claude Code (recommandé)
/plugin install czlonkowski/n8n-skills

# Manuel
git clone https://github.com/czlonkowski/n8n-skills.git
cp -r n8n-skills/skills/* ~/.claude/skills/
```

### Les 7 skills (activation automatique par contexte)

| Skill | S'active quand... |
|---|---|
| **Expression Syntax** | Utilisation de `{{}}`, variables n8n |
| **MCP Tools Expert** | Recherche de nodes, validation |
| **Workflow Patterns** | Création/connexion de nodes |
| **Validation Expert** | Débogage d'erreurs de validation |
| **Node Configuration** | Configuration d'un node spécifique |
| **Code JavaScript** | Écriture de logique dans un Code node JS |
| **Code Python** | Python dans les Code nodes |

Les skills se composent automatiquement pour les requêtes complexes.

---

## Règle de sécurité critique

> **Ne jamais modifier directement un workflow de production avec l'IA.**
> Toujours : copier le workflow → tester en dev → valider → déployer en production.

---

## Démarrage rapide (développement local du serveur MCP)

```bash
npm install && npm run build && npm run rebuild
npm start          # mode stdio
npm run start:http # mode HTTP
npm test           # tests
npm run dev        # développement avec auto-reload
```
