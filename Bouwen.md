In de bouwfase hebben we taken verdeeld en iedereen heeft aangegeven wat ze graag willen bouwen. Ik ben begonnen met het ontwerpen van de overzichtspagina voor de zaden en stekjes, evenals de detailpagina's voor de individuele producten. Mijn eerste stap was het toevoegen van headers, afbeeldingen, titels en beschrijvingen in de hiërarchie, zodat de opdrachtgever deze gemakkelijk kan aanpassen. Vervolgens heb ik een 'molecule' gemaakt, waarmee de header op alle andere pagina's kan worden toegepast.
```html
<script>
    export let data;
    import { HeroHeaders} from '$lib/index.js';

</script>

<HeroHeaders 
    heroInfo="{data.heroHeaders[1]}"
/>
```
```html
<script>
    export let heroInfo;
</script>

<header>
    <div class="overlay"></div>
    <h1>{heroInfo.heading1}</h1>   
    <img src="{heroInfo.image.url}" alt="{heroInfo.heading1}</">
</header>

<section>
<p>{heroInfo.description}</p>
</section>
```