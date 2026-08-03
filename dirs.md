# Klasör Yapısı & Repolar

```
~/dev/
├── work/           # Agito / ViennaLife işleri
├── personal/       # kendi projelerim
├── oss/            # open source fork / katkı
└── sandbox/        # denemeler, throwaway
```

## Kurulum

```bash
mkdir -p ~/dev/{work,personal,oss,sandbox}
```

## personal/ — aktif

| Repo | Açıklama | Clone |
|------|----------|-------|
| dotfiles | bu repo (local setup) | `git@github.com:ouzsrcm/dotfiles.git` |
| schemantic | schema / semantic araç | `git@github.com:ouzsrcm/schemantic.git` |
| ticksy | proje yönetimi | `git@github.com:ouzsrcm/ticksy.git` |
| vault | terminal komut kaydı (TS + SQLite CLI) | `git@github.com:ouzsrcm/vault.git` |
| wallet | cüzdan / finans | `git@github.com:ouzsrcm/wallet.git` |
| quranic-wallpaper | wallpaper projesi | `git@github.com:ouzsrcm/quranic-wallpaper.git` |

## personal/ — planlanan / henüz repo yok

dirs.md'de adı geçen ama public GitHub'da görünmeyen fikirler; oluşturunca buraya taşınır:

- tinylm
- nur-yolu
- lugat-i-yevmi
- cihannuma

## personal/ — arşiv (ihtiyaç olursa)

Eski ama anlamlı projeler; aktif geliştirme yoksa clone zorunlu değil:

| Repo | Not |
|------|-----|
| go-notification | Go |
| go-exchangerates | Go |
| efatura | Go e-fatura client |
| seyrusuluk-android / seyrmobile / maneviyolculuk | mobil / manevi yolculuk hattı |

## oss/ — takip / katkı

| Repo | Neden |
|------|-------|
| vakitler | namaz vakitleri — katkı verdiğin fork |
| codebase-memory-mcp | MCP / code intelligence |
| turkish-microservice-architecture-book | TR microservice kitabı |
| pljson | Oracle PL/JSON (iş / DB hattı) |

```bash
# oss clone örnekleri
cd ~/dev/oss
git clone git@github.com:ouzsrcm/vakitler.git
git clone git@github.com:ouzsrcm/codebase-memory-mcp.git
git clone git@github.com:ouzsrcm/turkish-microservice-architecture-book.git
git clone git@github.com:ouzsrcm/pljson.git
```

## Toplu clone (personal aktif)

```bash
cd ~/dev/personal
for repo in schemantic ticksy vault wallet quranic-wallpaper; do
  [ -d "$repo" ] || git clone "git@github.com:ouzsrcm/${repo}.git"
done
```

> `dotfiles` zaten `~/dev/personal/dotfiles` altında varsayılıyor; tekrar clone etme.
