## 1. Installer Git

#### Windows
Follow instructions [here](https://git-scm.com/install/windows)
#### Mac
The best in my opinion is to use [Homebrew Package Manager](https://brew.sh/).
- Install homebrew 
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
- Then install Git
```bash
brew install git
```
When working with github, it is a good idea to connect your computer to your GitHub account with an SSH key, so you don't need to type your password every time you push and pull. see our [SSH Key Guide](gitSSHGuide.md)


---

## 2. Opret en GitHub konto

Hvis du ikke allerede har en GitHub-konto, kan du oprette en gratis her: [GitHub Signup](https://github.com/join)

---

## 3. Tilføj din SSH-nøgle

For at gøre det nemmere at pushe kode til GitHub, skal du forbinde din GitHub-konto til din computer via SSH.  
Se vores guide: [[SSH Guide]]

---

## 4. Clone projektet

1. Find den mappe på din computer, hvor du vil have projektet.
2. Højreklik og vælg **New Terminal** i folderen (eller tilsvarende i Windows).
3. Kør følgende kommando:

```bash
git clone git@github.com:mario-projekt-gruppe-7/mario-projekt-gruppe-7.git
```