# Kurulu / Kurulacak Tool'lar

Ubuntu 26.04 local setup checklist. `[x]` = şu an sistemde var.

## Terminal & Shell
- [x] zsh + oh-my-zsh
- [ ] starship          # prompt
- [ ] eza               # modern ls
- [x] bat (`batcat`)    # cat with syntax highlight; `alias bat=batcat`
- [ ] ripgrep (`rg`)    # sistem paketi olarak (cursor-bundled sayılmaz)
- [ ] fd-find (`fd`)
- [ ] fzf
- [ ] zoxide            # smarter cd
- [ ] tmux
- [x] nala              # apt frontend
- [ ] gh                # GitHub CLI

## Development
- [x] git, curl, wget, jq
- [ ] docker-ce + docker compose plugin
- [x] lazygit
- [ ] direnv
- [ ] JetBrains Rider   # .NET / Agito işleri
- [ ] .NET SDK
- [ ] DBeaver           # DB (Oracle/Postgres)
- [ ] Bruno             # API client (Postman alternatifi)
- [ ] Node.js (via fnm / nvm)
- [ ] Python (uv)

## Editör & IDE
- [x] Cursor
- [ ] Neovim (opsiyonel)

## Sistem izleme
- [x] btop
- [x] nvtop
- [x] ncdu

## Prodüktivite
- [x] Flameshot
- [x] Ulauncher
- [ ] Flatseal          # flatpak app izinleri (önce flatpak gerekir)

## Gaming
- [x] Steam
- [x] MangoHud
- [ ] Lutris
- [ ] ProtonUp-Qt
- [ ] flatpak           # Steam/Proton yardımcıları için faydalı

## AI / Local LLM
- [ ] Ollama
- [ ] Open WebUI        # ollama üzerinde UI

## Öncelik sırası (ilk kurulum)
1. Terminal seti: `starship eza ripgrep fd-find fzf zoxide tmux gh`
2. Dev temel: `docker-ce direnv` + `.NET SDK` / `fnm` / `uv`
3. DB & API: DBeaver, Bruno
4. AI: Ollama (+ isteğe bağlı Open WebUI)
5. Gaming ekstra: Lutris, ProtonUp-Qt
