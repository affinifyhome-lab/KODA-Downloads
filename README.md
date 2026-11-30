# KODA Desktop Downloads

**English** · [Português](#português)

Official public installers for **KODA Desktop** (Electron shell loading `https://kodahub.space/codex/setup`).

This repository hosts official KODA Desktop installers. Only files attached to a published release are available to install.

---

## Available downloads

| Platform | Status | File |
|----------|--------|------|
| **Windows** x64 | ✅ **Beta — available; in-app updates** | [`KODA-win-x64.exe`](../../releases/latest/download/KODA-win-x64.exe) |
| **macOS** Apple Silicon | ✅ Available — manual updates | [`KODA-mac-arm64.dmg`](../../releases/latest/download/KODA-mac-arm64.dmg) |
| **macOS** Intel | ✅ Available — manual updates | [`KODA-mac-x64.dmg`](../../releases/latest/download/KODA-mac-x64.dmg) |
| **Linux** x64 | ✅ Available — manual updates | [`KODA-linux-x64.AppImage`](../../releases/latest/download/KODA-linux-x64.AppImage) |

> **Latest tagged release:** see [Releases](../../releases).

---

## Windows (beta)

1. Download **`KODA-win-x64.exe`** (~127 MB / ~121 MiB). If the file is ~10 MB, delete it and download again.
2. Wait until the download reaches **100%**.
3. Run the installer from **File Explorer** — do not use **Open** from the browser download bar.
4. If Windows SmartScreen appears, choose **More info → Run anyway**. This build is not Authenticode-signed yet (beta).

After install, KODA opens the desktop setup at `https://kodahub.space/codex/setup`. A valid session continues to the workspace.

New Windows Desktop releases download in the app and install when it restarts. Uninstalling and downloading again is not required.

---

## macOS & Linux

Download the installer matching the computer's processor from the [latest release](../../releases/latest). macOS and Linux do not have in-app update feeds yet; install a newer release manually. Do not use unofficial mirrors.

---

## Safety

- **Source of truth:** only files attached to [GitHub Releases](../../releases) in this repo.
- **Open source app:** [affinifyhome-lab/Project_Koda](https://github.com/affinifyhome-lab/Project_Koda)
- **No account required** to download. No payment on this page.

Questions: [kodahub.space](https://kodahub.space) · Affinify

---

# Português

Instaladores públicos oficiais do **KODA Desktop** (shell Electron que abre `https://kodahub.space/codex/setup`).

Este repositório hospeda instaladores oficiais do KODA Desktop. Instale apenas arquivos anexados a um release publicado.

---

## Downloads disponíveis

| Plataforma | Status | Arquivo |
|------------|--------|---------|
| **Windows** x64 | ✅ **Beta — disponível; atualização no app** | [`KODA-win-x64.exe`](../../releases/latest/download/KODA-win-x64.exe) |
| **macOS** Apple Silicon | ✅ Disponível — atualização manual | [`KODA-mac-arm64.dmg`](../../releases/latest/download/KODA-mac-arm64.dmg) |
| **macOS** Intel | ✅ Disponível — atualização manual | [`KODA-mac-x64.dmg`](../../releases/latest/download/KODA-mac-x64.dmg) |
| **Linux** x64 | ✅ Disponível — atualização manual | [`KODA-linux-x64.AppImage`](../../releases/latest/download/KODA-linux-x64.AppImage) |

> **Release mais recente:** veja [Releases](../../releases).

---

## Windows (beta)

1. Baixe **`KODA-win-x64.exe`** (~127 MB / ~121 MiB). Se o arquivo tiver ~10 MB, apague e baixe de novo.
2. Aguarde **100%** do download.
3. Execute pelo **Explorer** — não use **Abrir** na barra de download do navegador.
4. Se o SmartScreen aparecer, escolha **Mais informações → Executar assim mesmo**. Este build ainda não tem assinatura Authenticode (beta).

Após instalar, o KODA abre o setup do Desktop em `https://kodahub.space/codex/setup`. Uma sessão válida segue direto para o workspace.

Novas versões do Desktop para Windows são baixadas pelo próprio app e instaladas ao reiniciar. Não é necessário desinstalar nem baixar novamente.

---

## macOS e Linux

Baixe o instalador compatível com o processador do computador no [release mais recente](../../releases/latest). macOS e Linux ainda não têm feed de atualização no app; instale uma nova versão manualmente. Não use espelhos não oficiais.

---

## Segurança

- **Fonte oficial:** apenas arquivos em [GitHub Releases](../../releases) neste repositório.
- **App:** [affinifyhome-lab/Project_Koda](https://github.com/affinifyhome-lab/Project_Koda)
- **Sem conta** para baixar. Sem pagamento nesta página.

Dúvidas: [kodahub.space](https://kodahub.space) · Affinify

---

## Smoke — downloads multiplataforma (CI / QA)

Checklist rápido após tag `v*.*.*` ou `workflow_dispatch`:

| # | Verificação | Comando / onde |
|---|-------------|----------------|
| 1 | README local lista os instaladores para os três sistemas | `npx vitest run tests/unit/docs/koda-downloads-readme.test.ts` |
| 2 | Notas de release geradas do template | job `Gerar notas do release` em `.github/workflows/desktop-release.yml` |
| 3 | Artefatos Windows, macOS ARM64/Intel e Linux no release | GitHub → KODA-Downloads → Releases → assets desta tabela |
| 4 | README público sincronizado | job `Sincronizar README do KODA-Downloads` (requer `gh auth`) |
| 5 | Ícone no instalador | `electron/icon.png` + `npm run desktop:icon` antes de cada `desktop:pack:*` |

O workflow envia os arquivos diretamente ao rascunho da release e não usa a cota de armazenamento de artefatos do GitHub Actions.
