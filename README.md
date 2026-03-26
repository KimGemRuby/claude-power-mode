# Claude Code Power Mode — Config OG++ (Methode Melvynx)

Configuration de securite pour Claude Code en autonomie totale sur Windows.

## Architecture 3 couches

| Couche | Mecanisme | Fichier |
|--------|-----------|---------|
| 1. Bypass | `bypassPermissions` — autonomie totale par defaut | `settings.json` |
| 2. Deny List | Bascule en Ask Mode sur commandes critiques | `settings.json` |
| 3. Hook Regex | Filtre PowerShell PreToolUse | `settings.json` |
| 4. Regle comportementale | "trash au lieu de rm" + SHA-256 pour doublons | `rules/file-operation.md` |

## Comment ca marche

- **Bypass** : Claude Code agit sans demander de permission
- **Deny List** : Si la commande matche un pattern interdit, le systeme bascule en **Ask Mode** et demande une validation humaine. L'utilisateur peut dire "non" pour annuler
- **Hook Regex** : Filet de securite supplementaire (attention : `$env:TOOL_INPUT` pas toujours injecte sous Windows)
- **Regle comportementale** : L'agent utilise `trash` au lieu de `rm` et verifie les doublons par hash SHA-256

## Installation

1. Copier `settings.json` dans `~/.claude/settings.json`
2. Copier `rules/file-operation.md` dans `~/.claude/rules/file-operation.md`
3. Verifier que `trash` est installe sur la machine

Ou lancer la config automatisee Melvynx :
```bash
npx ig-blueprint-cli
```

## Deny List (11 patterns)

| Pattern | Protege contre |
|---------|---------------|
| `rm -rf *` | Suppression recursive Linux |
| `del /f *` | Suppression forcee Windows |
| `del /s /q *` | Suppression recursive silencieuse Windows |
| `rm -rf D:*` / `E:*` | Protection disques secondaires |
| `git push --force-with-lease origin main*` | Ecrasement historique Git |
| `diskpart*` | Manipulation partitions |
| `format *` | Formatage disques |
| `*Clear-Disk*` | Nettoyage disque PowerShell |
| `mkfs*` | Creation filesystem Linux |
| `dd if=*` | Ecriture brute disque |

## Lecon apprise

Le Hook Regex seul ne suffit pas sous Windows (`$env:TOOL_INPUT` pas toujours passe).
Toujours mettre les commandes critiques dans la **deny list** (couche 2) qui est lue directement par le moteur Claude Code.

## Credits

Methode basee sur la Masterclass de [Melvynx (CodeLynx)](https://codelynx.dev) — Config "OG++".
