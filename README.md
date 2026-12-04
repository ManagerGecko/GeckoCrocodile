# Gecko's Crocodiles — GitHub-Pages-Paket

Statische, deutschsprachige Projektseite für das Resourcepack. `index.html` liegt im Repository-Hauptverzeichnis. Der Ordner `downloads/` enthält die Resourcepack-ZIP, die direkt über die Seite geladen wird.

## Veröffentlichen

1. Erstelle auf GitHub ein neues Repository, zum Beispiel `geckos-crocodiles-resourcepack`.
2. Lade **den Inhalt dieses Ordners** in den Hauptordner des Repositorys hoch, einschließlich `.github/workflows/pages.yml` und `.nojekyll`.
3. Öffne im Repository **Settings → Pages** und wähle unter **Build and deployment → Source** die Option **GitHub Actions**.
4. Der Workflow veröffentlicht die Seite nach einem Push auf `main`. Den Veröffentlichungsstatus und die URL findest du im Tab **Actions** beziehungsweise unter **Settings → Pages**.

GitHub Pages stellt die Seite öffentlich im Internet bereit. Das Resourcepack liegt im Repository unter `downloads/` und ist damit ebenfalls öffentlich abrufbar.

## Voraussetzungen und Projektlinks

- [Minecraft Java Edition 26.3 — Versionshinweise](https://www.minecraft.net/en-us/article/minecraft-java-edition-26-3)
- [Fabric Installer](https://fabricmc.net/use/installer/)
- [Entity Model Features (EMF) auf Modrinth](https://modrinth.com/mod/entity-model-features) · [Quellcode](https://github.com/Traben-0/Entity_Model_Features)
- [Entity Texture Features (ETF) auf Modrinth](https://modrinth.com/mod/entitytexturefeatures) · [Quellcode](https://github.com/Traben-0/Entity_Texture_Features)

## Inhalt

- Responsives, deutschsprachiges One-Page-Layout ohne externe Laufzeit-CDNs
- Download-Link zur fertigen Resourcepack-ZIP
- Modellbeschreibung, Kompatibilität und Installationsschritte
- Eigene SVG-Illustration und Resourcepack-Texturvorschau
- GitHub-Actions-Workflow für GitHub Pages

## Pack-Details

- Minecraft Java Edition 26.3, Fabric
- Entity Model Features (EMF) und Entity Texture Features (ETF)
- Exakter Nametag `Krokodil`; normale Schildkröten bleiben unverändert
- Adulte und Baby-Schildkröten, 16 Modellwürfel je Modell, 64×64-Textur
- Schwanzwelle und dezenter diagonaler Gang
- Statische Strukturprüfung bestanden; die Ingame-Prüfung der zentrierten Fassung ist noch offen

## Hinweis vor öffentlicher Veröffentlichung

Die mitgelieferte Resourcepack-ZIP enthält Textur-/UV-Assets aus der bereitgestellten EMF_BUILD-Referenz. In dieser Referenz-ZIP war keine Lizenz angegeben. Bitte kläre die Nutzungsrechte für diese Assets, bevor du das Repository oder die Pack-ZIP öffentlich veröffentlichst. Dieses Paket fügt selbst keine Lizenz hinzu.

## Veröffentlichung

- [GitHub Pages: Source konfigurieren](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
