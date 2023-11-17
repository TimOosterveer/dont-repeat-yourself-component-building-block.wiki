In deze schets heb ik het component gesplitst in delen, hierin heb ik meerdere versies gemaakt van de delen.

![IMG_0355](https://github.com/TimOosterveer/dont-repeat-yourself-component-building-block/assets/62908209/0662449a-deb1-49a9-bbeb-44a242ec4cba)

***

### Breakdown schets

Na de chart heb ik een breakdown schets gemaakt, dit gaat over een filter functie waarop je kan zien welke stekjes makkelijk/moeilijk zijn om te onderhouden.

![IMG_0352](https://github.com/TimOosterveer/dont-repeat-yourself-component-building-block/assets/62908209/a1142922-4ff7-49a2-a0c7-bfb089e8e148)

Deze breakdown schets is met meer detail waar ik op filter.

![IMG_0360 groot](https://github.com/TimOosterveer/dont-repeat-yourself-component-building-block/assets/62908209/bf1cb48d-4248-423d-a00a-4e4ddebfc045)



***

## Bouwen 

Ik ben begonnen met het bouwen met de filter, helaas ging dit soepel en is het moeilijk om werkend te krijgen. Toch heb ik een opzetje gemaakt waarin ik probeer te filteren.

### Component 

Dit is component waar ik probeer te filteren:

```js
	import { onMount } from 'svelte';

	export let data;

	// let alle = 'Alle';
	// let makkelijk = 'Makkelijk';
	// let uitdagend = 'Uitdagend';

  let selectedMaintenance = 'Alle'; // 'Alle' als default waarde
  
  // Functie om de stekjes te filteren op onderhoudsniveau
  function filterStekjes(stekje) {
    if (selectedMaintenance === 'Alle') {
      return true; // Toon alle stekjes als 'Alle' is geselecteerd
    } else {
      return stekje.onderhoud === selectedMaintenance;
    }
  }

```

```html
<section class="wrapper">
	{#each data.stekjes.filter(filterStekjes) as stekje}
		<a href={stekje.slug}>
			<article>
				<img src={stekje.fotos[0].url} alt="foto van {stekje.naam}" />
				<div>
					<h3>{stekje.naam}</h3>
					<p>{stekje.onderhoud}</p>
				</div>
			</article>
		</a>
	{/each}
</section>
```

Na aanpassingen aan de filter heb is de filter werkend met deze code:

```js
  export let data;
  import { onMount } from 'svelte';

  console.log(data);

  let selected = ['makkelijk', 'uitdagend'];
  const onderhouds = ['makkelijk', 'uitdagend'];
  let filteredWorkshops = data.stekjes;

  console.log(filteredWorkshops);

  function filterWorkshops() {
    if (selected.length > 0) {
      filteredWorkshops = data.stekjes.filter((ond) => {
        return selected.some((sel) => ond.onderhoud.toLowerCase().includes(sel.toLowerCase()));
      });
    } else {
      filteredWorkshops = data.stekjes;
    }
  }
``




