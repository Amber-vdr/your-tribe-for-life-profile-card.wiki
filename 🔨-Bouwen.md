## 🤯 Het project beginnen
Voor het eerst beginnen met Prismic.io en Sveltekit gaf me veel verwarring. Ik heb natuurlijk eerst de documentatie gelezen van Prismic.io om weer te weten te komen over page types, custom types en in het algemeen hoe Prismic.io werkt. Ik kwam hier niet heel veel verder mee omdat ik juist meer leer door het te doen. Maar zelfs daar kwam ik niet heel ver mee omdat ik gewoon niet wist wat ik aan het doen was en of het überhaupt wel goed is.

Ik heb daarna een YouTube video gevonden die me iets meer had geholpen met het opzetten van mijn Sveltekit project met Prismic.io: [SvelteKit 1.0 Crash Course - Full Tutorial with Prismic](https://www.youtube.com/watch?v=mDQy0NsBrwg). Na gekeken te hebben en veel errors en hulp van klasgenoten, was het me uiteindelijk gelukt om een goed project op te starten. Ik heb de slicemachine kunnen installeren waardoor ik de database had kunnen opzetten zodat ik uiteindelijk data kan gaan fetchen en posten op mijn profielkaartje.

### Custom type
Ik heb een custom type aangemaakt in Prismic.io genaamd 'home'. Hierin heb ik een paar fields toegevoegd wat te maken had met de content van mijn visitekaartje. Bekijk hieronder de screenshot: 

![image](https://github.com/Amberhva/your-tribe-for-life-profile-card/assets/112861033/56dd88a3-40bb-4948-bb4b-7ee40d41ae60)

Elke field heeft een uniek ID waardoor ik die makkelijk kan ophalen binnen mijn project. Nadat ik alle changes had opgeslagen en gepushed, ben ik door gegaan om alle content in te vullen in de fields. Zie hieronder: 

![image](https://github.com/Amberhva/your-tribe-for-life-profile-card/assets/112861033/2fb8fc8d-fd8f-4e4a-867d-ba50fe67dce5)

### Code

De code hieronder vraagt een speciale pagina genaamd home op bij het Prismic.io systeem (dat website-inhoud beheert) en haalt de gegevens van die pagina op. Die gegevens worden vervolgens gebruikt om de inhoud van de website te tonen.
```svelte
import { createClient } from "$lib/prismicio";

export async function load({ fetch, request }) {
    const client = createClient({ fetch, request });

    const document = await client.getByUID("home", "page", { fetchLinks: ["homepage.content", "homepage.title", "homepage.image", "homepage.slices"] });

    return document.data;
}
```

Deze code is bedoeld voor een Svelte-component en wordt gebruikt om dynamische inhoud op een webpagina te tonen. Het haalt gegevens op uit data en gebruikt de SliceZone om verschillende secties of "slices" van inhoud weer te geven op basis van de data.slices en de beschikbare components.
```svelte
<script>
    export let data;
    import { SliceZone } from "@prismicio/svelte";
    import { components } from "$lib/slices";
</script>

<SliceZone slices={data.slices} {components} />
```

Deze code haalt informatie op uit het Prismic-database. Het zoekt specifiek naar de afbeelding genaamd 'amber_pic' en haalt de URL (webadres) van die afbeelding op. Daarnaast worden ook de titel en beschrijving opgehaald om op de webpagina te tonen. Hierdoor wordt een profielpagina gemaakt met een afbeelding, titel en beschrijving.
```svelte
<!-- Kijkt naar de ingevulde data in het Prismic database en pakt de url van de foto genaamd 'amber_pic' -->
            <img class="profile-pic" src={data.amber_pic.url} alt="Amber's picture" width="200" height="200" />
            <h1>{data.title[0].text}</h1>
            <p>{data.description}</p>
```