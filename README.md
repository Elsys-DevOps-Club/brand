<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo/wordmark/wordmark-on-dark.svg">
  <img src="logo/wordmark/wordmark-on-light.svg" alt="TUES DevOps" width="320">
</picture>

# Бранд на DevOps клуба в ТУЕС

Логото, цветовете, шрифтовете и готовите графики на клуба. Кой вариант къде се ползва и какво не се прави с логото е в [насоките](guidelines.md).

## Структура

```
logo/
  wordmark/     надпис
  seal/         печат
  helm/         кормило
social/         аватари 512 px, банери (SVG)
  png/          същите в PNG, плюс банерът за Sigma
print/
  stickers/     печат в 6 варианта, надпис, хексагон 2″×2.3″
    hex-options/  варианти на хексагона
web/            favicon.svg, favicon-32.png, apple-touch-icon-180.png, icon-512.png
brand/          цветовете и шрифтовете като colors.css и tokens.json
fonts/          Space Grotesk, JetBrains Mono
```

## Лиценз

> [!IMPORTANT]
> Логото и графиките са идентичността на клуба. Всички права запазени, условията са в [`LicenseRef-TUES-DevOps-Brand`](LICENSES/LicenseRef-TUES-DevOps-Brand.txt).

- Надписът, печатът, банерите, стикерите и аватарите: всички права запазени, без кормилото в тях.
- Кормилото и всичко, което е само кормило (`logo/helm/`, `web/`, `avatar-helm-512`): CC-BY-4.0, The Kubernetes Authors. [Лицензът](https://github.com/kubernetes/kubernetes/blob/master/logo/LICENSE) е от `kubernetes/kubernetes`, файлът е от [`cncf/artwork`](https://github.com/cncf/artwork). Променени са само цветът и фонът, не и геометрията.
- `brand/colors.css` и `brand/tokens.json`: CC0-1.0.
- Шрифтовете: OFL-1.1, текстът е и до всеки шрифт в `fonts/`.
- Останалото: CC-BY-4.0.

Kubernetes е търговска марка на The Linux Foundation. Клубът не е свързан с нея и не е одобрен от нея.

Лицензирането следва спецификацията [REUSE](https://reuse.software). Точният лиценз на всеки файл е в [`REUSE.toml`](REUSE.toml), текстовете са в [`LICENSES/`](LICENSES/).
