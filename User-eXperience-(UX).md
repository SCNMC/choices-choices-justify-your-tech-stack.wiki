# UX

## Lighthouse performance 

Tijden het project heb ik een lighthouse check gedaan om te kijken wat de perfomance is. De site is op dit moment nog niet af maar heeft nu al een performance van 88%. Ik heb gemerkt dat het meeste komt door gebruik van javascript. Naar mijn idee vergt een framework als vue veel javascript rekenkracht dan heb ik het meer over de combinatie met prismic. Ik heb gemerkt dat bijna de gehele libary word ingeldan terwijl ik sommige functies niet gebruik. 

<img width="500" alt="Schermafbeelding 2022-10-31 om 13 29 14" src="https://user-images.githubusercontent.com/90189750/199007945-fdc339e5-8647-4b5c-b001-328c0d0661f5.png">


First Contentful Paint

FCP meet hoe lang het duurt voor de browser om het eerste deel van de DOM content te renderen nadat een een gebruiker navigeert naar jou pagina. Images, non-white <canvas> elements, and SVGs worden gezien als DOM content. Voor een goede user experience is het belangrijk dat een gebruiker niet lang hoeft te wachten voordat hij tekst te zien krijgt. Het moet vlotte ervaring zijn en niet stroef. 

Mogelijkheden om te verbeteren:

- Minify JavaScript

Om dit te verbeteren kan je je javascript minifyen. Dit zou ik meenemen als developer voordat je aan een project begint met een javascript framework. 


```diff
- 1.2s

```
Time to Interactive
```diff
+1.2s

```

Speed Index
```diff
+ 1.2s

```

Total Blocking Time
```diff
+ 0ms

```

Largest Contentful Paint

Largest Contentful Paint meet de tijd wanneer de grootste text of image zichtbaar is. Dit kan langer duren omdat de payload size van de javascript files groot zijn. Door het te minifyen verminder je de payload size en de parse time.

```diff
- 1.6s

```
Mogelijkheden om te verbeteren:
- Enable text compression
- Minify JavaScript

Het minifyen van javascript lijkt me logisch aangezien je veel met javascript bezig bent in een framework. Het minifyen ervan is dus ook iets om aan te denken.


- Reduce unused JavaScript

De laatste optie is naar mijn idee een nadeel van het gebruiken van een js framework. Ik heb namelijk gezien dat er veel functies uit de libraries die ik gebruik al worden ingeladen zonder dat ik deze aan het gebruiken ben. Dit is wel op te lossen door bijvoorbeeld gebruik te maken van code splitting. Dit is wel een interessante bevinding om een beslissing te maken welke tech stack je gaat gaat gebruiken voor een opdracht. 


Cumulative Layout Shift
```diff
- 0.139

```
Dit heeft niks te maken met het gebruik van vue 3. Dit kan ik verbeteren door niet te grote shifts in mij layout te maken.

# Accessibility check

<img width="500" alt="Schermafbeelding 2022-10-31 om 17 48 36" src="https://user-images.githubusercontent.com/90189750/199063288-63109bd1-ae2d-4a12-ad76-6d75df593efd.png">

De lighthouse geeft een score van 100% aan voor accessibility. Dit is natuurlijk al een goed begin als accessibility jou doel is voor de website met het gebruik van een framework. Natuurlijk geeft een lighthouse check niet volledig aan dat je website optimaal is. Het volgen van de handmatige Ally checklist zorgt ervoor dat je minder over het hoofd ziet.

# client side 

Vue 3 is een een client side framework. Dit betekent dus dat wanneer javascript eruit ligt de gebruiker de website niet meer kan gebruiken. Dit is nadelig voor de user experience. De optie voor ssr is er wel maar dat is wel meer werk. Ik zou dan liever kiezen voor Nuxt 3 die al een ingebouwde ssr heeft. 
