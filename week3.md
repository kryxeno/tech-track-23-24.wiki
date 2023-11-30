# Week 3

Ik heb deze week gekeken naar d3, hoe dit geimplementeerd moet worden in een framework (specifiek react/next) en wat de werking is van de library zelf.
Om de werkende versies te zien van deze foto's ga naar [deze website](https://tech-track-23-24-nine.vercel.app/projects).

De volgende d3 implementaties zijn templates. Ik heb eerst gekozen om templates in mijn website te stoppen om d3 werkend te krijgen en om te zien hoe verschillende delen van d3 met elkaar in werking gaan.
Deze zijn dus compleet gekopieerd vanuit de d3 website, met een paar veranderingen om deze werkend te krijgen in react en typescript.

![img](./images/lineplot.png)
![img](./images/draggable.png)
![img](./images/contour.png)

## Barchart

Ik heb verder ook een bar chart zelf gemaakt. Ik heb met de resizeObserver api de chart responsive gemaakt en ik heb voor alle states unieke transities toegevoegd. Het heeft zeker geholpen om deze zelf te maken. Ik heb nu een stuk beter beeld van de library.

De bar chart gebruikt al de live data opgehaald door de spacex api.

Ik vind de typing van d3 alleen niet heel goed. Er zijn gewoon meerdere plekken waar de typing van d3 gewoon niet klopt zoals:

```ts
          .attr("x", (_, i) => xScale(x[i] as any) as any)
```

of

```ts
    .call(yAxis as any)
```

Ik moet hier de typing any maken (weghalen) omdat anders xScale een verkeerde type heeft, wat gewoon niet zou moeten.

![img](./images/bar.png)

## Guest lecture (Robert)

Robert heeft het gehad over animatie en transitie van D3.

Wat was voor mij waardevol?
Je kan bijvoorbeeld met .on() een hover of click state aanwijzen.
Ook had ik een beetje moeite met snappen hoe transities werken. De .join functie was daarvoor wel erg duidelijk. Deze heeft namelijk een enter, update en exit fase.

```js
.on('mouseover', (e, d) => ....)

.join(
    enter => enter.something(),
    update => update.something(),
    exit => exit.something(),
)
```

Verder had ik hier de 3 states opgedeeld van mijn eigen bar chart, en dit werkt zeer goed.
