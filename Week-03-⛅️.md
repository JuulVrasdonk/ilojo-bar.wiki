## Maandag
(Tweede Pinksterdag)

## Dinsdag
Dinsdag heb ik de images die ik vorige Vrijdag had georganiseerd ingeladen met het ```<Image /> ```. Dit is meegeleverd component in het standaardpakket van Next. Dit component zorgt voor een aantal welkome optimalisatie's, waaronder het converten naar een ```.webp``` filetype (als het mogelijk is). Omdat onze website het natuurlijk goed moet doen in Nigeria waren dit soort optimalisatie vanuit Next erg welkom. Deze optimalisatie's tackelen al een van grote hordes. Namelijk, het inladen van afbeeldingen. 

In Next laad je Images zo in: 

```JSX
<Image
    alt="Ilojo bar top view"
    src={architectTop}
    layout="responsive"
/>
```

### Papierscheuren invoegen
Nadat ik alle images erin had gezet ben ik verder gegaan met het invoegen van de papierscheuren aan het einde van de verhalen. Eerst wilde ik aan het einde van ieder dezelfde papierscheur-svg inladen. En deze doormiddel van een gradiënt vloeiend laten overlopen in de achtergrondkleur van de verhalen. 