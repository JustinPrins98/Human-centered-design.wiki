# Week 4

## Wat heb ik deze week gedaan

Ik heb besloten om een extra functionaliteit aan mijn web app toe te voegen. Deze functionaliteit wordt de virtuele kledingkast. Ook heb ik besloten om nonsense toe te voegen en mijn verslagen af te maken.

### virtuel closet

De virtuele kleding kast is eigenlijk haar echte kledingkast maar dan digitaal. Hier kan ze kleding toevoegen, verwijderen en sorteren per kledingdeel.

![image](https://github.com/JustinPrins98/Human-centered-design/assets/118190801/f3650e17-0721-4f70-8397-1a9ac6b3e0a9)

Per kledingdeel staan kledingstukken denk aan bovenkleding, onderkleding en ondergoed.

![image](https://github.com/JustinPrins98/Human-centered-design/assets/118190801/02adc04f-1a07-4e9b-a448-8b80a74432d1)

Je kan ook nog kleding toevoegen aan de kledingkast, in dit voorbeeld heb ik de wollen oranje jas toegevoegd.

![image](https://github.com/JustinPrins98/Human-centered-design/assets/118190801/95aef174-069b-4a42-b5b3-46d375f0b4a5)

### Functies

![image](https://github.com/JustinPrins98/Human-centered-design/assets/118190801/6020419b-ab22-4e3f-a237-3ba46fbf9bcd)

Deze functie is gemaakt om een nieuwe item toe te voegen aan een lijst in de kledingkast. Het begint door een waarde te krijgen die is ingevoerd in de <input>, eventuele witruimte aan het begin en het einde van de waarde worden verwijderd. Er wordt een nieuw lijst element aangemaakt met hierin de ingevoerde waarde als tekst. Deze waarde wordt vervolgens ook gebruikt als aria-label. Het invoerveld wordt vervolgens weer leeggemaakt om weer nieuwe waardes toe te kunnen voegen.

### Nonsense
Om wat nonsense toe te voegen leek het mij leuk om wat AI gegeneerde audio files toe te voegen die ik over bepaalde elementen heen leg. De audio file laat ik afspelen wanneer de gebruiker op een button focust en stopt meteen met spelen wanneer de gebruiker niet meer op de button focust. De link hieronder betreft de site die ik heb gebruikt om deze .wav files te maken.

https://www.topmediai.com/app/text-to-speech/

![image](https://github.com/JustinPrins98/Human-centered-design/assets/118190801/39bea050-d15d-4bca-88e4-fd7de8639e99)

De functie 'playAudio' zoekt naar een audio-element met het opgegeven audioID en speelt deze af.

De functie 'stopAudio' controleert of er een actief audio-element is. Als dit klopt dan wordt het audio-element gepauzeerd een gereset naar het begin.

De functie 'playAudioAndStopOthersOnFocus(audioId)' wordt gebruikt als event listener voor het focussen. Het controleert eerst of er al een actief audio-element is en stopt het zo nodig. Vervolgens speelt het de audio af die overeenkomt met de opgegeven audioId.

## De test
De laatste test verliep veel soepeler dan mijn eerste test, dit kwam door wat verbeteringen in mijn code. Maar dit kwam ook omdat ik al van tevoren uitlegde aan Petra welke elementen niet goed werkte met Talkback/Voiceover op telefoon en hoe ze dit moest omzeilen. Ik heb ook tegen haar verteld dat in het eindproduct de elementen wel juist moeten werken met Talkback/Voiceover. Dit waren bijvoorbeeld de radio buttons waar je helemaal doorheen moest gaan met tab voordat je bij het volgende fieldset aankwam. Maar dit was ook de audio die niet goed afspeelde op mijn telefoon. Daarom heb ik uiteindelijk mijn tweede functionaliteit op desktop getest want daar werkte het ook. 

Ook heb ik getest wat er zou gebeuren als ik wat toegankelijkheid zou weghalen. Dit heb ik in mijn virtual closet gedaan, ik heb de lijst een aria-hidden gegeven waardoor de screen reader het aantal elementen in de lijst niet uitsprak. Dit wou ik doen om te kijken of Petra sneller door het pagina heen zou gaan, omdat er zo minder gesproken werd op de pagina. Hierdoor werd uiteindelijk alles onduidelijker wat voor mij bevestigd om toch maar overal aria-labels te gebruiken en ze niet uit te schakelen.

### bevindingen eigen test
- Andere stemmen maken het leuker en grappiger
- Het is handig om een optie te maken om andere stemmen uit of aan te zetten.
- Maak duidelijk op welke fieldset je staat en wat er daarvoor is geselecteerd.
- Matchen functie is handig.
- Navigatie bovenin om terug naar home te gaan is top.
- Zorg ervoor dat de navigatie altijd makkelijk de bereiken is.
- Andere benamingen ( bijvoorbeeld verzenden kan ook kleding uit de kledingkast halen zijn )
- Aria-hidden"true" op bepaalde elementen getest. Dit werkt niet want het maakt het gehele proces onduidelijker.

## Technische mankementen eigen test
- Op telefoon (samsung internet browser) gaat Talkback niet vloeiend door de fieldsets heen. Dit gaat beter op laptop want daar kan je op tab klikken om naar de volgende fieldset te gaan.
- Audio files reageerde helemaal niet op telefoon. Op laptop spelen de audio files wel af wanneer je op een knop focust.

### bevindingen test anderen
- Hoe beschrijf je kleding met meerdere kleuren of gekke symbolen.
- Makkelijk te begrijpen woorden gebruiken. Verzadigd is een moeilijk woord om iets bij voor te stellen voor Petra.

### Advies voor een volgende iteratie
Als er een volgende prototype wordt gemaakt zullen alle technische mankementen opgelost moeten worden, om de web pagina goed werkend te maken op mobiel met Talkback of Voiceover. De navigatie moet altijd makkelijk te vinden zijn ook als je onderaan web pagina staat, dus het lijkt mij handig om onderaan een knop neer te zetten die je terug leid naar de navigatie.

De functionaliteit van het kleren matchen vond Petra erg handig, alleen moet het in de volgende iteratie wel volledig uitgewerkt worden. Aangezien je op dit moment de melding krijgt dat er geen matches zijn gevonden. Ook moet er worden gekeken naar hoe je iets met elkaar laat matchen en hoe je dat bepaald doormiddel van een functie of API. 

In de volgende iteratie moeten sommige elementen een betere benaming krijgen. De verzenden knop kan beter de benaming kledingkeuze verzenden krijgen. Voor Petra is het ook handig dat ze na elke fieldset een overzicht krijgt, van wat ze in de vorige fieldsets heeft geselecteerd. 

De geluiden en AI voices die ik heb toegevoegd vond Petra leuk, in de volgende iteratie zou ik er meer willen toevoegen en Petra de keuze geven om alle AI voices uit te schakelen. Wat mij ook een leuk idee lijkt is als zij zelf de AI voice mag bepalen. 