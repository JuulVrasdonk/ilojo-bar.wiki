# Maandag
Op Maandag hadden Daan en ik een gesprek met Joost, naar aanleiding van de code review op de woensdag ervoor. In dit gesprek legde Joost uit dat we 1 'verhaal' component aan moest maken waarin we vervolgens de content van ieder verhaal in laden.

Wat we tot nu hadden gedaan was ieder verhaal apart een component geven. 

In eerste instantie begrepen Daan en ik niet helemaal hoe we ieder verhaal dan uiteindelijk zijn eigen styling konden geven. Omdat we in sommige verhalen bijvoorbeeld images boven de heading hadden en in andere weer niet. We konden niet echt een template maken waarin de verhalen werden gestructureerd. Joost zei dat we dat met ```position: absolute;``` of ```display: grid``` op konden lossen. 

Uiteindelijk zou de html per verhaal er ongeveer zo uit komen te zien: 

```JSX
<article>
   <h4>Subheading</h4>
   <h2>Heading</h2>
   <p>Bodytext</p>
   {images.foreach(image => {
      <Image src="image.url "/> 
      {/*Laad alle images in uit CMS*/}
   }}
</article>
```


## Alle content in Graph zetten
Na het gesprek met Joost wisten we goed wat we nog moesten doen. Eerst was het tijd om alle content in Graph te zetten. Daarna hebben we nog even gekeken naar het fetchen van data in Next. Maar we besloten ons daar verder in te verdiepen op Dinsdag.

## Dinsdag
Op Dinsdagochtend heb ik me even bezig gehouden met de border van sommige afbeeldingen in ons design.
