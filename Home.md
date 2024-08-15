# Het begin ....

##### 14 augustus


Ik ben met dit project begonnen omdat ik graag alvast het een en ander van sveltekit wilde leren. Ik was begonnen met een crash course van net ninja, maar daar kwamen dingen in voor die al wat verouderd zijn. Toen kwam ik [deze video](https://youtu.be/v5Ncz5AcXjI?si=TGp6XuHl2TNcJcql) tegen van Prismic zelf tegen, waar ze Sveltekit, Prismic en GSAP gebruiken om een website te maken, de zelfde dingen als die we in semester 3 ook gaan gebruiken -- ideaal dus!

Vol goede moed begonnen aan dit avontuur, maar kwam er al snel achter dat het misschien toch wel weer wat moeilijker was dan verwacht. 

De setup zelf was wel erg simpel, dat doet prismic eigenlijk vrijwel allemaal. Nog het een en ander installeren met npm en klaar om te gaan. 

Toen kwam de man in de video ook nog er mee dat we Tailwind gingen gebruiken, dus nog meer nieuwe technologie voor mij. Maar waarom ook niet he? 


## Analyse

tja. valt niet veel te zeggen hier eigenlijk. Ik heb niet zoveel geanalyseerd. Tenzij je bovenstaande rekent tot analyseren, het analyseren van de *kwaliteit* van de tutorial?

Wel houd ik een file bij met allemaal notities over dit project en Sveltekit in het algemeen.

## Ontwerp

Ik ben eigenlijk begonnen zonder echt een ontwerp in mn hoofd te hebben, maar met het idee om het ontwerp van de guy in de video gewoon te volgen zoals hij het voor doet. Gaandeweg heb ik een aantal dingen veranderd en mijn eigen assets er in gezet ipv zijne, en er toch een beetje mn eigen ding van gemaakt.

## Bouwen

### folders structuur 

De folders lijken vet rommelig, maar ik doe wat die guy ook doet dus zal wel goed zijn. Ik vind dit erg onoverzichtelijk nog, maar moet misschien ook gewoon nog wennen er aan.

<img width="311" alt="Screenshot 2024-08-14 at 21 28 45" src="https://github.com/user-attachments/assets/df1c0ec4-8a1e-4935-958f-79ab59ebf95c">

Dit is hoe het er nu uit ziet! Alleen een header en footer

<img width="311" alt="Screenshot 2024-08-14 at 21 28 45" src="https://github.com/user-attachments/assets/cfa1903a-732d-4db6-8015-6050fdb07e5e">

### Slices

```js
<SliceZone slices={data.page.data.slices} {components} />
```
Slicezone matcht de data van prismic met de componenten die we hebben in ons project.



## Testen

Accessibility en Performance zijn 100%

Bij SEO en best practices kan ik nog het een ander fixen, maar weet nu niet hoe.

Het gaat om third party cookies, issues van svelte in de console, links are not crawlable & robots.txt is not valid.



<img width="733" alt="Screenshot 2024-08-14 at 21 37 42" src="https://github.com/user-attachments/assets/e0f635bd-6610-4cb4-87b7-289a6503a22e">

## Bouwen
#### 15 augustus

Ik ben verder gegaan met de course, ben nu bij [dit stuk](https://youtu.be/v5Ncz5AcXjI?t=5879), maar loop een beetje vast met de slices en de slicemachine en weet ik veel wat. De simulator krijg ik niet werkend, dus wil de hero header ding gewoon als component maken zoals ik de nav en de footer heb gemaakt. 


#### Bronnen

1. [prismic's tutorial](https://youtu.be/v5Ncz5AcXjI?si=TGp6XuHl2TNcJcql)