Wij gaan onze website bouwen in Hygraph. Voordat wij hiermee zijn begonnen heb ik het design voor de nieuwe pagina nog statisch gemaakt. Zodat we de styling al weten voor als we alle data gaan toevoegen met Hygraph.

## Wat is Hygraph?

Hygraph is een CMS, het levert de content aan als data via een API. De data kun je als componenten aanmaken. In de componenten kan je weer fields toevoegen. Nadat je deze componenten compleet hebt gemaakt kun je deze toevoegen aan je MODELS via een 
<img width="200" alt="Scherm­afbeelding 2023-10-06 om 14 38 57" src="https://github.com/anoukbruinn/INK-client-case/assets/112856687/dee86234-2150-4d5f-be4a-003872b5792f"> Dit doe je dan bij al je componenten. Zo creëer je content in de MODEL.


## Hoe heb ik gebouwd en gecodeerd?

 ### Maak een model aan 
Ik heb voor mijn pagina (de about pagina die ik moest bouwen) een model.  
<img width="700" alt="Scherm­afbeelding 2023-10-11 om 16 56 45" src="https://github.com/anoukbruinn/INK-client-case/assets/112856687/374b496f-98ec-4e5c-b8f5-9a75c9a7076e">

### Maak componenten aan 

In deze model staan een aantal componenten die zijn toegevoegd in hygraph. 

<img width="700" alt="Scherm­afbeelding 2023-10-11 om 16 58 53" src="https://github.com/anoukbruinn/INK-client-case/assets/112856687/01295c3e-88c7-4058-8f1a-5a2d0d29f8c1">

### Plaats content in je componenten

In deze componenten kun je fields plaatsen. Met deze fields kun je bepalen wat voor soort content er komt te staan de component. 

 
<img width="1027" alt="Scherm­afbeelding 2023-10-11 om 17 06 39" src="https://github.com/anoukbruinn/INK-client-case/assets/112856687/cab98b3a-139a-4360-8720-c897fec8ed2c">

### Plaats je component in je Model 

Als dit is bepaald dan kun je dit component toevoegen aan je model door een Component Basic field toe te voegen aan je model.

Hieronder is aangegeven welk field je moet toevoegen om dit te doen. 
<img width="900" alt="Scherm­afbeelding 2023-10-11 om 17 04 59" src="https://github.com/anoukbruinn/INK-client-case/assets/112856687/1b5fb3fc-c959-4971-ac62-6df9df07f7de">

<img width="700" alt="Scherm­afbeelding 2023-10-11 om 17 01 35" src="https://github.com/anoukbruinn/INK-client-case/assets/112856687/b1f91e31-b000-40c0-a29b-b1aece33975e">

### Bewerken van de content

Nadat je de fields heb toegevoegd moet je de content zelf nog toevoegen in de fields. Dit doe je door bij content je pagina te selecteren en te bewerken.

<img width="700" alt="Scherm­afbeelding 2023-10-11 om 17 12 28" src="https://github.com/anoukbruinn/INK-client-case/assets/112856687/c5db2651-8b03-48bf-a87a-1dd8405a19c5">

Je kunt het bewerken door op het potlood te klikken

<img width="1032" alt="Scherm­afbeelding 2023-10-11 om 17 15 38" src="https://github.com/anoukbruinn/INK-client-case/assets/112856687/15b4b761-29f2-445f-a013-a2b90c5cefa5">

### Editen en publishen

Hier kun je zien hoe je content kunt toevoegen en dit vervolgens te publiceren. 

<img width="700" alt="Scherm­afbeelding 2023-10-11 om 17 16 23" src="https://github.com/anoukbruinn/INK-client-case/assets/112856687/3ed97d11-134d-4fba-ac62-212aaec1c8c2">

In mijn code heb ik de data opgeroepen via deze code: 

```html

{aboutpage.aboutIntro.title}

```

Dit kon ik daarna gewoon bewerken met styling 

