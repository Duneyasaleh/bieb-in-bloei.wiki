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

Voor de overzichtspagina moest ik een nieuw profiel toevoegen in Hygraph voor de zaden, aangezien dit nog niet bestond. Voor de inhoud heb ik ook een testzaden toegevoegd. Daarnaast heb ik een molecule gemaakt die ik twee keer ga gebruiken, zowel voor de zaden als de stekjes, en ik heb de juiste stijlen toegepast volgens het mobile-first principe.

```html
<script>
	import { Button } from '$lib/index.js';
	export let viewPageData;
</script>

<h2>{viewPageData.titel}</h2>

<section>
	{#each viewPageData.product as item}
		<article>
			<a href=/{item.projectnaam}/{item.slug}>
				<h3>{item.naam}</h3>
				<img src={item.fotos[0].url} alt={item.naam} loading="lazy" height="60vh" width="24%" />
			</a>
		</article>
	{/each}
</section>
```

zaden.server.js data gql 

```js
export async function load() {
    let query = gql`
		query MyQuery {
            heroHeaders {
                heading1
                description
                image {
                  url
                }
              }
              overviewPages {
                titel
                product {
                  ... on Zaden {
                    id
                    aanmelddatum
                    beschrijving
                    categorie {
                      naam
                    }
                    fotos {
                      url
                    }
                    giftig
                    naam
                    landvanherkomst
                    onderhoud
                    slug
                    stage
                    stekken
                    projectnaam
                    temperatuur
                    voeding
                    watergeven
                    zonlicht
                  }
                }
              }
		}
	`;

    return await hygraph.request(query);
}
```

Het lukt me niet om de foto's van de stekjes en zaden op te halen. Het blijkt dat het stekjes-imageveld is ingesteld om meerdere foto's per stekje te uploaden, terwijl dat bij de zaden niet het geval is.

Het systeem verwacht dus een array bij de stekjes, maar niet bij de zaden. Dit maakte het lastig om in de component te weten hoe hiermee om te gaan. @MokhtarAkle heeft me hierbij geholpen en volgens hem moest dit in Hygraph aangepast worden. Nu werkt het wel, en inderdaad, het is nu gelukt.