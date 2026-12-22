# Aetherion Linux — repozytorium pakietów

Publiczne repozytorium pacman dla Aetherion Linux (x86_64). Przechowuje gotowe pakiety własne projektu.

## Konfiguracja

Po opublikowaniu podpisanych pakietów i zaufanego klucza projektu dodaj do `/etc/pacman.conf` (oraz do konfiguracji pacmana używanej przez archiso):

```ini
[aetherion]
SigLevel = Required DatabaseOptional
Server = https://raw.githubusercontent.com/tr9x/aetherion-repo/main
```

Na początku repozytorium nie zawiera pakietów. Nie wyłączaj weryfikacji podpisów. Przed instalacją pakietów należy dodać zweryfikowany klucz publiczny podpisującego do keyringu pacmana.

## Struktura

- `aetherion.db` — skompresowana baza pakietów (nazwa wymagana przez pacmana).
- `aetherion.files` — baza list plików pakietów.
- `aetherion.db.tar.gz`, `aetherion.files.tar.gz` — archiwa baz utrzymywane przez `repo-add`.
- `*.pkg.tar.zst` — gotowe paczki x86_64 lub any.
- `*.pkg.tar.zst.sig` — podpisy pakietów.
- Publiczny klucz GPG projektu (docelowo pakiet `aetherion-keyring`); nigdy klucz prywatny.

## Publikacja pakietu

Na Arch Linux lub Aetherion Linux zbuduj pakiet przez `makepkg --sign`, skopiuj paczkę wraz z podpisem do lokalnego klonu tego repozytorium, a następnie wykonaj z katalogu repozytorium:

```bash
repo-add aetherion.db.tar.gz nazwa-wersja-1-x86_64.pkg.tar.zst
# repo-add tworzy dowiązania; w GitHub Raw potrzebne są rzeczywiste pliki.
rm -f aetherion.db aetherion.files
cp aetherion.db.tar.gz aetherion.db
cp aetherion.files.tar.gz aetherion.files
git add aetherion.db* aetherion.files* nazwa-wersja-1-x86_64.pkg.tar.zst*
git commit -m "Publish package"
git push
```

Zastąp przykładową nazwę rzeczywistą nazwą paczki. Po publikacji i skonfigurowaniu zaufanego klucza można odświeżyć system i sprawdzić zawartość: `sudo pacman -Syu`, `pacman -Sl aetherion`.

Nie dodawaj danych uwierzytelniających ani kluczy prywatnych. Dla binariów przekraczających limit 100 MiB zwykłego Git użyj odpowiedniego hostingu plików; zmiana hostingu może wymagać zmiany adresu Server.

Dokumentacja: [repo-add](https://man.archlinux.org/man/repo-add.8), [pacman.conf](https://man.archlinux.org/man/pacman.conf.5), [limity GitHub](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github).
