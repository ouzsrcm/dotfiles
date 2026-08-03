# dotfiles

Ubuntu local setup notları: kurulacak araçlar, klasör düzeni ve shell alias'ları.

## İçerik

| Dosya | Açıklama |
|-------|----------|
| [packages.md](packages.md) | Kurulu / kurulacak tool checklist'i |
| [dirs.md](dirs.md) | `~/dev` klasör yapısı ve oss clone listesi |
| [aliases.zsh](aliases.zsh) | zsh alias'ları |

## Hızlı başlangıç

```bash
# 1) klasörler
mkdir -p ~/dev/{work,personal,oss,sandbox}

# 2) bu repo (zaten buradaysan atla)
git clone git@github.com:ouzsrcm/dotfiles.git ~/dev/personal/dotfiles

# 3) alias'ları yükle
echo 'source ~/dev/personal/dotfiles/aliases.zsh' >> ~/.zshrc
source ~/.zshrc
```

Kurulacak paketler için `packages.md` içindeki öncelik sırasına bak.
Oss clone komutları `dirs.md` içinde.
