# Lighthouse test

Link website: https://stempelaar.nl/

Voor de WCAG opdracht heb ik een website gekozen voor een klein bedrijf dat stempels/lakzegels verkoopt voor briefen of andere dingen zoals dat. Deze website heb ik gekozen omdat er zelf in geinteresseerd ben en ik bij lakzegels de connectie leg aan oudere mensen waardoor de website misschien meer accessible zou moeten zijn voor hun.

## Lighthouse score
![lighthouse score](https://cdn.discordapp.com/attachments/793090681010257933/1034024312056856596/Screenshot_2022-10-24_100559.jpg) 

Zoals ik had verwacht heeft deze website een redelijk hoge score (heb bij geen andere website een hogere score kunnen vinden). Hij heeft wel een paar duidelijk errors die erg makkelijk zijn om te fixen.

## Fouten uitkomsten

* Document doesn't have a **title** element
* Links do not have a discernible name
* Heading elements are not in a sequentially-descending order

## Goede uitkomsten

* **aria** attributes match their roles & **aria** attributes are valid and not misspelled.
* Image elements have **alt** attributes.
* The page contains a heading, skip link, or landmark region.
* Background and foreground colors have a sufficient contrast ratio.
* **id** attributes on active, focusable elements are unique.
* **html** element has a **lang** attribute & **html** element has a valid value for its **lang** attribute.
* Lists contain only **li** elements and script supporting **elements script and template**.
* List items **li** are contained within **ul or ol** parent elements.

## Hoe zou ik de fouten fixen?

1. Document doesn't have a **<title>** element: Dit is een enorm makkelijke fix, ik zou in de html een **title** element toe te voegen met de naam van de website erin.
2. Links do not have a discernible name: Dit zou ik fixen door bijvoorbeeld **aria-label="Twitter"** toe te voegen bij het **a** element in de HTML.
3. Heading elements are not in a sequentially-descending order: Dit zou je kunnen fixen door in de HTML de **H1, H2, H3** etc in een volgorde te zetten dat **H1** boven aan staat en volgt met **H2 H3** etc.

## Uitleg goede punten.

1. **aria** attributes match their roles & **aria** attributes are valid and not misspelled: Dit betekent dat alles wat met **aria** te maken heeft goed benoemd/gespeld is en matchen wat ervoor zou zorgen dat een screenreader bijvoorbeeld ook nutteloze stukken zou kunnen skippen.
2. Image elements have **alt** attributes: dit betekent dat alle images een naam hebben in de **alt** wat de screenreader weer zou kunnen oplezen.
3. The page contains a heading, skip link, or landmark region: Dit zorgt ervoor dat mensen die alleen een toetsenbord kunnen gebruiken makkelijk door de website kunnen springen.
4. Background and foreground colors have a sufficient contrast ratio: Dit betekent dat de achtergrond en de voorgrond een duidelijke kleur hebben waardoor alles leesbaar is.  
5. **id** attributes on active, focusable elements are unique: Betekent dat de **ID** attributes een goede duidelijke naam naam hebben die niet word herhaald.
6. **html** element has a **lang** attribute & **html** element has a valid value for its **lang** attribute: Als er geen Lang element was dan had er een probleem kunnen ontstaan waar dat de screen reader aanneemt dat hij in de default language staat.
7. Lists contain only **li** elements and script supporting **elements script and template**: Dit zorgt ervoor dat de screen reader Lists goed kan uit lezen.
8. List items **li** are contained within **ul or ol** parent elements: Screen readers hebben dit nodig om ze uit elkaar te kunnen houden en vervolgens goed uit te spreken.





