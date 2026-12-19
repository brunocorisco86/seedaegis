---
name: appimage-release
description: "Use esta skill para gerar, validar, versionar e publicar uma nova release .AppImage do SeedAegis no GitHub Releases usando o gh CLI."
---

# Skill: Release `.AppImage` via GitHub CLI (`appimage-release`)

Siga este procedimento sempre que publicar uma nova versão (`vX.Y.Z`) do **SeedAegis** (`bip84-offline-vault`). A referência completa também está em [docs/RELEASE_APPIMAGE_RUNBOOK.md](../../../docs/RELEASE_APPIMAGE_RUNBOOK.md).

## Passo 1 — Verificar Pré-requisitos e Autenticação

```bash
which appimagetool gh sha256sum git
gh auth status
```

- `appimagetool`: esperado no `PATH` ou em `~/.local/bin/appimagetool`.
- `gh`: esperado no `PATH` (ex.: `~/.local/bin/gh`) e autenticado com escopo `repo` (`gh auth login`).
- **Nunca** faça commit de `dist/*.AppImage`, `build/` ou `exports/` (todos ignorados no `.gitignore`).

## Passo 2 — Gates de Qualidade Obrigatórios

```bash
bash scripts/verify_wordlist.sh --allow-missing
PYTHONPATH=src pytest -q
```

*(Se `.venv/bin/ruff` estiver presente, execute também `.venv/bin/ruff format --check src tests` e `.venv/bin/ruff check src tests`.)*

Confirme com `git status --short` que não há arquivos temporários ou segredos.

## Passo 3 — Bump de Versão (SemVer)

Atualize `X.Y.Z` em todos os arquivos abaixo:

1. `src/bip84_vault/__init__.py` (`__version__ = "X.Y.Z"`)
2. `pyproject.toml` (`version = "X.Y.Z"`)
3. `packaging/aur/PKGBUILD` (`pkgver=X.Y.Z`)
4. `packaging/rpm/seedaegis.spec` (`Version: X.Y.Z` + entrada em `%changelog`)
5. `packaging/flatpak/io.github.brunocorisco86.seedaegis.metainfo.xml` (`<release version="X.Y.Z" date="YYYY-MM-DD">`)
6. `site/index.html` (badge de versão)
7. `README.pt-BR.md` e `CHANGELOG.md`

## Passo 4 — Build e Validação do `.AppImage`

```bash
bash packaging/appimage/build_appimage.sh
(cd dist && sha256sum -c BIP84OfflineVault-x86_64.AppImage.sha256)
```

*(O script baixa `qrcode==8.2` com `--require-hashes` de `requirements.lock` e gera `dist/BIP84OfflineVault-x86_64.AppImage` + `dist/BIP84OfflineVault-x86_64.AppImage.sha256`.)*

## Passo 5 — Commit, Tag e Push

```bash
git add <arquivos-alterados>
git commit -m "chore(release): bump version to vX.Y.Z"
git tag -a "vX.Y.Z" -m "Release vX.Y.Z"
git push origin main --follow-tags
```

*(Prefira `git add` explícito para não incluir pastas locais não rastreadas.)*

## Passo 6 — Publicar no GitHub Releases via `gh`

```bash
gh release create "vX.Y.Z" \
  dist/BIP84OfflineVault-x86_64.AppImage \
  dist/BIP84OfflineVault-x86_64.AppImage.sha256 \
  --title "SeedAegis vX.Y.Z" \
  --notes "<resumo da seção [X.Y.Z] do CHANGELOG.md + SHA-256>"
```

Confirme a URL retornada pelo comando (ou `gh release view vX.Y.Z`) verificando que os dois artefatos (`.AppImage` e `.sha256`) foram anexados.
