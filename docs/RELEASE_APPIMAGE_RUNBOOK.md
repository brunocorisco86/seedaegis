# 🚀 Runbook — Release de Nova Versão `.AppImage` (SeedAegis)

Este runbook descreve o processo padrão para gerar, validar, versionar e publicar uma nova release `.AppImage` do **SeedAegis** (`bip84-offline-vault`).

---

## 1. Pré-requisitos do Ambiente de Build

- Python `>= 3.10` com `.venv/` configurado (`pytest`, `ruff`).
- `appimagetool` disponível no `PATH` ou em `~/.local/bin/appimagetool` (ou `~/Downloads/appimagetool-x86_64.AppImage`).
- `sha256sum` e `git` (e `gh` CLI caso publique diretamente no GitHub Releases).
- Dependência vendored `qrcode` fixada por hash SHA-256 em [`requirements.lock`](../requirements.lock).

---

## 2. Checklist de Qualidade Pré-Release

Antes de empacotar o `.AppImage`, execute todos os gates obrigatórios:

```bash
.venv/bin/ruff format --check src tests
.venv/bin/ruff check src tests
bash scripts/verify_wordlist.sh --allow-missing
.venv/bin/pytest -q
```

Confirme que `git status --short` está limpo de artefatos temporários ou arquivos em `exports/`.

---

## 3. Bump de Versão (SemVer)

Atualize a versão (`X.Y.Z`) nos seguintes arquivos antes do build:

1. [`src/bip84_vault/__init__.py`](../src/bip84_vault/__init__.py) (`__version__ = "X.Y.Z"`)
2. [`pyproject.toml`](../pyproject.toml) (`version = "X.Y.Z"`)
3. [`packaging/aur/PKGBUILD`](../packaging/aur/PKGBUILD) (`pkgver=X.Y.Z`)
4. [`packaging/rpm/seedaegis.spec`](../packaging/rpm/seedaegis.spec) (`Version: X.Y.Z` + entrada em `%changelog`)
5. [`packaging/flatpak/io.github.brunocorisco86.seedaegis.metainfo.xml`](../packaging/flatpak/io.github.brunocorisco86.seedaegis.metainfo.xml) (`<release version="X.Y.Z" date="YYYY-MM-DD">`)
6. [`site/index.html`](../site/index.html) (badge de versão)
7. [`README.pt-BR.md`](../README.pt-BR.md) e [`CHANGELOG.md`](../CHANGELOG.md)

---

## 4. Build do `.AppImage`

Execute o script oficial de empacotamento:

```bash
bash packaging/appimage/build_appimage.sh
```

O script realiza automaticamente:
1. Limpeza e montagem de `build/BIP84OfflineVault.AppDir`.
2. Cópia de `src/`, `tools/seedaegis-watch-fetch.py`, ícones hicolor (`256x256`, `512x512`, `.svg`), `.desktop` e AppStream `.metainfo.xml`.
3. Instalação isolada de `qrcode` com `--require-hashes` a partir de `requirements.lock`.
4. Empacotamento via `appimagetool` para `dist/BIP84OfflineVault-x86_64.AppImage`.
5. Geração do checksum em `dist/BIP84OfflineVault-x86_64.AppImage.sha256`.

---

## 5. Validação do `.AppImage` Gerado

### 5.1 Verificar Checksum SHA-256
```bash
(cd dist && sha256sum -c BIP84OfflineVault-x86_64.AppImage.sha256)
```

### 5.2 Smoke Test de Execução e Versão (com ou sem FUSE)
```bash
APPIMAGE_EXTRACT_AND_RUN=1 ./dist/BIP84OfflineVault-x86_64.AppImage --version 2>&1 || true
```
*(Em sistemas sem `libfuse2`, `APPIMAGE_EXTRACT_AND_RUN=1` extrai e executa o `AppRun` diretamente.)*

### 5.3 Teste Funcional em Ambiente Extraído
```bash
mkdir -p /tmp/seedaegis_appimage_test
(
  cd /tmp/seedaegis_appimage_test
  /caminho/para/dist/BIP84OfflineVault-x86_64.AppImage --appimage-extract >/dev/null
  PYTHONPATH="squashfs-root/usr/lib/bip84_vault/src:squashfs-root/usr/lib/bip84_vault/vendor" \
    python3 -c "import bip84_vault; print(bip84_vault.__version__)"
)
rm -rf /tmp/seedaegis_appimage_test
```

### 5.4 Teste Manual na UI
- Abrir `./dist/BIP84OfflineVault-x86_64.AppImage` em sessão gráfica GTK4.
- Testar:
  1. Geração de carteira + validação de 3 posições + exportação de pacote.
  2. Aba **Recuperar & Auditar**: reconstruir pelos códigos `0001–2048` e confirmar na aba **USB / Disco** que **`Usar carteira ativa`** foi habilitado e preenchido.
  3. Aba **Recuperar & Auditar**: auditar um pacote `.zip`/`.gpg` e confirmar na aba **USB / Disco** que o pacote foi pré-selecionado para gravação redundante.

---

## 6. Commit, Tag e Push

```bash
git add -A
git commit -m "chore(release): bump version to vX.Y.Z"
git tag -a "vX.Y.Z" -m "Release vX.Y.Z"
git push origin main --follow-tags
```

---

## 7. Publicação dos Artefatos no GitHub Releases

Com `gh` CLI autenticado (ou via interface web do GitHub):

```bash
gh release create "vX.Y.Z" \
  dist/BIP84OfflineVault-x86_64.AppImage \
  dist/BIP84OfflineVault-x86_64.AppImage.sha256 \
  --title "SeedAegis vX.Y.Z" \
  --notes-file CHANGELOG.md
```

> **Nota:** Nunca faça commit de `dist/*.AppImage` ou `build/` no repositório Git (ambos estão no `.gitignore`); os binários devem ser anexados exclusivamente aos **GitHub Releases**.
