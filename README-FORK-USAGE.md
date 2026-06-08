# Cómo Usar Este Fork Localmente

Tu fork personalizado de `gauss314/skills` está en `/workspace/skills` con el branch `fox-trading-extensions`.

## 📍 Ubicación

```
/workspace/skills/
├── Branch principal: fox-trading-extensions
├── Remote origin: https://github.com/gauss314/skills.git
└── 5 nuevos skills agregados (okx-data, rootstock-defi, bitcoin-lightning, ar-bonds-yield, backtest-portfolio-integration)
```

## 🔄 Flujos de Trabajo

### 1. Usar los skills en Hermes Agent (sin instalar)

Cargo directo desde el filesystem:

```bash
# Cargar skill OKX directamente
hermes skill load /workspace/skills/skills/okx-data

# O en un prompt:
/okx-data --instId BTC-USDT --bar 1H --limit 100
```

### 2. Instalar los skills en Hermes (copia persistente)

```bash
# Instalar 1 skill
npx skills add /workspace/skills --skill okx-data

# Instalar todos los FOX extensions
npx skills add /workspace/skills --skill okx-data
npx skills add /workspace/skills --skill rootstock-defi
npx skills add /workspace/skills --skill bitcoin-lightning
npx skills add /workspace/skills --skill ar-bonds-yield
npx skills add /workspace/skills --skill backtest-portfolio-integration

# Verificar instalación
~/.hermes/skills/ ls -la | grep -E "(okx|rootstock|bitcoin-lightning|ar-bonds|backtest)"
```

### 3. Usar en diferentes perfiles

```bash
# tradingr profile
hermes -p tradingr
/okx-data --help

# tradingdev profile
hermes -p tradingdev
/backtest-portfolio-integration --help

# tradingops profile
hermes -p tradingops
/bitcoin-lightning status
```

## 🌳 Git Workflow

### Ver el estado del fork

```bash
cd /workspace/skills

# Ver branch actual
git branch -v
# → * fox-trading-extensions 6f64a37 feat: Add 5 new Fox trading extensions

# Ver commits recientes
git log --oneline -5

# Ver cambios agregados
git diff main..fox-trading-extensions --stat
```

### Sincronizar con upstream (traer updates de gauss314)

```bash
cd /workspace/skills

# Traer nuevos cambios del original
git fetch origin main

# Revisar qué cambió
git log --oneline origin/main..HEAD -5

# Merguear (si quieres los updates)
git merge origin/main --no-edit
# O, si hay conflictos:
# → editar conflictos manualmente
# → git add .
# → git commit
```

### Crear un nuevo branch de trabajo (sin tocar fox-trading-extensions)

```bash
cd /workspace/skills

# Crear branch experimental
git checkout -b feature/add-more-skills

# Agregar nuevos skills...
# mkdir skills/my-new-skill

# Commit
git add -A
git commit -m "feat: Add my-new-skill"

# Volver a main
git checkout fox-trading-extensions
```

## 📦 Compartir el Fork

### Opción A: Hacer push a tu GitHub personal

```bash
cd /workspace/skills

# Agregar tu GitHub como remote
git remote add myrepo https://github.com/TU_USER/skills.git
# O si usas SSH:
git remote add myrepo git@github.com:TU_USER/skills.git

# Push del branch
git push myrepo fox-trading-extensions

# Crear PR hacia gauss314/skills (opcional)
# 1. En GitHub, click "New Pull Request"
# 2. Compare: gauss314/skills:main ← TU_USER/skills:fox-trading-extensions
```

### Opción B: Compartir como archivo ZIP

```bash
cd /workspace/skills

# Empaquetar solo los 5 nuevos skills
mkdir -p /tmp/fox-extensions
cp -r skills/{okx-data,rootstock-defi,bitcoin-lightning,ar-bonds-yield,backtest-portfolio-integration} /tmp/fox-extensions/
cp CHANGELOG-FOX.md /tmp/fox-extensions/

# Crear ZIP
cd /tmp
zip -r fox-trading-extensions.zip fox-extensions/

# Compartir
# scp fox-trading-extensions.zip user@host:/path/to/destination
```

### Opción C: Compartir el repositorio entero

```bash
# Clonar el fork en otra máquina
git clone https://github.com/gauss314/skills.git skills-fork
cd skills-fork
git checkout fox-trading-extensions

# O, si ya está en GitHub:
git clone --branch fox-trading-extensions https://github.com/YOUR_USER/skills.git
```

## 🔗 Estructura de Branches

```
github.com/gauss314/skills (upstream)
  main
  ├── ... 31 base skills
  └── (tu fork aquí: origin/main)

Tu fork local (/workspace/skills)
  main (matches gauss314/skills:main)
  └── fox-trading-extensions ⭐ (aquí están los 5 nuevos)
```

## 💾 Backups

Si quieres hacer backup del fork:

```bash
# Opción 1: Clonar a otro lugar
git clone --mirror /workspace/skills /backup/skills.git

# Opción 2: Empaquetar
cd /workspace/skills
git bundle create /backup/skills.bundle --all

# Restaurar después
git clone /backup/skills.bundle skills-restored
```

## 🚀 CI/CD (Opcional)

Si quieres que se valide automáticamente:

```bash
cd /workspace/skills
cat > .github/workflows/validate-skills.yml << 'EOF'
name: Validate Skills

on: [push, pull_request]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: |
          cd skills/backtesting
          python scripts/validate.py
          cd ../portfolio
          pytest tests/test_portfolio.py
EOF

git add .github/workflows/validate-skills.yml
git commit -m "ci: Add validation workflow"
```

## 📚 Referencias Rápidas

| Comando | Qué Hace |
|---------|----------|
| `git log --oneline -5` | Últimos 5 commits |
| `git status` | Estado de working dir |
| `git diff fox-trading-extensions main` | Cambios del fork |
| `git rebase origin/main` | Actualizar branch (sin merge) |
| `git push myrepo fox-trading-extensions` | Push a tu GitHub |
| `git stash` | Guardar cambios temporales |
| `git reset --hard HEAD~1` | Undo último commit (CUIDADO) |

## ⚠️ Precauciones

- **NO hacer `git push` sin estar seguro** (especialmente si lo público)
- **Backup antes de hacer `git reset`** o `git rebase -i`
- **Test los skills antes de merguearlos** (ver CHANGELOG-FOX.md)
- **Sincronizar con upstream regularmente** para no divergir mucho

## 🔔 Monitoreo

Ver si hay updates en el repo original:

```bash
cd /workspace/skills
git fetch origin main
git log --oneline origin/main..HEAD | wc -l
# → Si > 0, hay nuevos commits en gauss314/skills que no tenés
```

## 📧 Soporte

Si encontrás issues con los skills:

1. Verificar syntax: `py skills/okx-data/` (si hay scripts)
2. Revisar SKILL.md en la carpeta del skill
3. Verificar README.md y CHANGELOG-FOX.md
4. Hacer PR al repo original si es fix general

---

**Última actualización:** 2026-06-08  
**Rama activa:** fox-trading-extensions  
**Total skills:** 36 (31 base + 5 Fox extensions)
