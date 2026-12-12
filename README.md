# Bråkpizzan

Gästerna beställer bråkdelar av pizza: tryck på rätt antal bitar och tjäna dricks. Jämför bråk, hitta bråk som är lika mycket och avsluta med ett quiz om bråk, decimaltal och procent. Matte åk 4–6.

![Bråkpizzan](kort.png)

**Spela:** https://brakpizzan.skolappar.org · **På Skolappar:** [skolappar.org/app/brakpizzan](https://www.skolappar.org/app/brakpizzan) · öppen källkod (MIT)

## Om appen

Fyra stationer om bråk med pizza.

1. Servera – gästen vill ha till exempel 3/8 av pizzan. Tryck på bitarna och servera; rätt direkt ger mer dricks.
2. Vilken är störst? – två pizzor, två bråk. Tryck på den med mest pizza, eller = om de är lika. Hur många i rad klarar du?
3. Lika mycket – vilket bråk är lika mycket som 2/3? Pizzan skärs om så att man ser varför (förlängning).
4. Quiz – åtta frågor: bråkdel av ett tal, förkortning, täljare och nämnare, bråk som decimaltal och procent.

Lgr22, matematik 4–6: rationella tal och hur tal i bråkform används i vardagliga situationer.

## Läroplanen

Bråkpizzan följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 4–6 – Taluppfattning och tals användning:** Rationella tal, däribland negativa tal, och deras egenskaper samt hur talen kan delas upp och användas. (MA.4-6.1.1)
- **Matematik, åk 4–6 – Taluppfattning och tals användning:** Hur tal i bråk- och decimalform kan användas i vardagliga situationer. (MA.4-6.1.5)

## Om Skolappar

Bråkpizzan är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Bråkpizzan körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Filer

```
app.js
core.js
icon.svg
index.html
kort.png
manifest.webmanifest
style.css
```

## Köra

Inga byggsteg – servera mappen som den är, t.ex. `python3 -m http.server`.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
