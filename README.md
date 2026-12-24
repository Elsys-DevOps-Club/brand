<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo/wordmark/wordmark-on-dark.svg">
  <img src="logo/wordmark/wordmark-on-light.svg" alt="TUES DevOps" width="320">
</picture>

# Бранд на DevOps клуба в ТУЕС

Логото, цветовете, шрифтовете и готовите графики на клуба. Пълните насоки са в [`brand/brand-guide.pdf`](brand/brand-guide.pdf).

## Знаци

- **Надпис** (`wordmark`): „TUES / DEV⎈PS“, кормилото на Kubernetes стои на мястото на „O“. За хоризонтални места: банери, слайдове, хедъри, README, сайт.
- **Печат** (`seal`): кръгла емблема с иконата на Kubernetes и „TUES · DEVOPS“ по окръжността. За кръгли и квадратни места: стикери, аватари, тениски, значки.
- **Кормило** (`helm`): само колелото. За favicon, иконки и най-малките размери.

## Суфикси

- `on-light`, `on-dark`: пълноцветна версия за светъл или тъмен фон, фонът е прозрачен.
- `compact`: надпис без „TUES“, под около 120 px ширина.
- `simple`: печат без текст, под около 96 px.
- `mono-ink`, `mono-white`, `mono-blue`: един цвят, за щампа, лазер, бродерия и снимки.
- `tile-*`: кормило върху квадрат със заоблени ъгли.

## Структура

```
logo/
  wordmark/     надпис
  seal/         печат
  helm/         кормило
social/         аватари 512 px, банери 1280×640 и 1500×500 (SVG)
  png/          същите в PNG, плюс банерът за Sigma
print/
  stickers/     печат в 6 варианта, надпис, хексагон 2″×2.3″
    hex-options/  варианти на хексагона
web/            favicon.svg, favicon-32.png, apple-touch-icon-180.png, icon-512.png
brand/          brand-guide.pdf, colors.css, tokens.json
fonts/          Space Grotesk, JetBrains Mono
```

`avatar-tues3-*` е препоръчаният аватар: „TUES“ над „DevOps“, както при другите клубове.

> [!NOTE]
> В `banner-sigma-3296x800.png` текстът минава под логото нарочно. Вариантът с изрязано поле около логото е отхвърлен.

## Цветове

- Kubernetes Blue `#326CE5`: колелото, акценти
- Ink `#0B1220`: основен тъмен фон и текст
- White `#FFFFFF`
- Slate `#5B6577`: вторичен текст върху светло
- Mist `#A9B4C7`: вторичен текст върху тъмно
- Sky `#7FA6F2`: акцентен текст върху тъмно

Същите стойности са в [`brand/colors.css`](brand/colors.css) като CSS променливи и в [`brand/tokens.json`](brand/tokens.json).

## Шрифтове

Space Grotesk Bold е за логото и латинските заглавия. Няма кирилица, затова българският текст е с JetBrains Mono. Текстът във всички SVG е превърнат в криви и не зависи от инсталирани шрифтове.

## Права

> [!IMPORTANT]
> Логото и графиките са идентичността на клуба. Всички права запазени. Подробности в [`COPYRIGHT.txt`](COPYRIGHT.txt).

Иконата и кормилото са от официалния CNCF artwork ([`cncf/artwork`](https://github.com/cncf/artwork)), без промени в геометрията. Kubernetes е търговска марка на The Linux Foundation. Шрифтовете са под SIL Open Font License 1.1, текстът на лиценза е до всеки шрифт в `fonts/`.
