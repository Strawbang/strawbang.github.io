# strawbang · liens

Page de liens personnelle de **Strawbang**, publiée sur GitHub Pages : <https://strawbang.github.io>

*A French perspective on Thailand & beyond · Fullstack software engineer.*

## Modifier les liens

Tout est dans `index.html`, tableau `LINKS` en haut du script :

```js
{ label: "Twitch", sub: "twitch.tv/strawbang", url: "https://www.twitch.tv/strawbang", icon: "twitch", main: true },
```

- Un texte peut être traduit : `sub: { fr: "les lives", en: "live streams" }`. Les autres textes de la page sont dans l'objet `T`.
- `{ group: "Titre" }` crée une section.
- `main: true` met le lien en avant (bord rouge).
- Icônes disponibles : `twitch`, `instagram`, `threads`, `x`, `github`, `linkedin`, `globe`, `devto`, `medium`.

Un `git push` sur `main` met le site à jour en une minute environ.

## Fonctions

- Français / anglais : langue du téléphone par défaut, bouton FR · EN, ou forcée avec `?lang=en`
- Horloges Paris / Bangkok
- Bouton « Partager » (menu natif sur mobile, copie du lien sur ordinateur)
- QR code de la page, téléchargeable en SVG
