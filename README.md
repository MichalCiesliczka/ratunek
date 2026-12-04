# ratunek

`ratunek.age` jest zaszyfrowany frazą narzędziem [age](https://age-encryption.org). Odszyfrowanie na dowolnym komputerze, bez instalacji i bez uprawnień administratora. Pobieraj komendą `curl`, nie przeglądarką: wtedy system nie blokuje pobranego programu.

Wynik pokazuje się tylko na ekranie. Nie zapisuj go do pliku. Po przeczytaniu zamknij okno.

## Windows (PowerShell)

```powershell
cd $env:TEMP
curl.exe -fsSL -o age.zip "https://dl.filippo.io/age/latest?for=windows/amd64"
tar -xf age.zip
curl.exe -fsSL -o ratunek.age https://raw.githubusercontent.com/MichalCiesliczka/ratunek/main/ratunek.age
.\age\age.exe -d ratunek.age
# po przeczytaniu:
Remove-Item -Recurse -Force age, age.zip, ratunek.age
```

## macOS (Terminal)

```bash
cd "$(mktemp -d)"
curl -fsSL -o age.tar.gz "https://dl.filippo.io/age/latest?for=darwin/arm64"   # Intel: darwin/amd64
tar xzf age.tar.gz
curl -fsSL -o ratunek.age https://raw.githubusercontent.com/MichalCiesliczka/ratunek/main/ratunek.age
./age/age -d ratunek.age
# po przeczytaniu:
cd ~ && rm -rf "$OLDPWD"
```

## Linux

```bash
cd "$(mktemp -d)"
curl -fsSL -o age.tar.gz "https://dl.filippo.io/age/latest?for=linux/amd64"     # ARM: linux/arm64
tar xzf age.tar.gz
curl -fsSL -o ratunek.age https://raw.githubusercontent.com/MichalCiesliczka/ratunek/main/ratunek.age
./age/age -d ratunek.age
# po przeczytaniu:
cd ~ && rm -rf "$OLDPWD"
```

## Gdy coś nie działa

- `dl.filippo.io` nie odpowiada: `https://github.com/FiloSottile/age/releases`, plik dla swojego systemu (`windows-amd64.zip`, `darwin-arm64.tar.gz`, `linux-amd64.tar.gz`).
- Brak `curl`: pobierz oba pliki przeglądarką. macOS zablokuje wtedy program: `xattr -d com.apple.quarantine age/age`. Windows SmartScreen: *Więcej informacji* → *Uruchom mimo to*.
