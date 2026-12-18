<script lang="ts">
	import Icon from "svelte-fa";
	import { faChevronUp, faChevronDown } from "@fortawesome/free-solid-svg-icons";

	export let value: number = 0;
	export let min: number | undefined = undefined;
	export let max: number | undefined = undefined;
	export let step = 1;
	export let id: string | undefined = undefined;

	$: atMin = min != null && Number(value) <= min;
	$: atMax = max != null && Number(value) >= max;

	function bump(direction: 1 | -1) {
		let next = (Number(value) || 0) + direction * step;
		if (min != null && next < min) next = min;
		if (max != null && next > max) next = max;
		value = next;
	}
</script>

<div class="relative">
	<input
		{id}
		type="number"
		{min}
		{max}
		{step}
		bind:value
		class="w-full h-10 pl-3 pr-8 bg-background border-0 rounded text-text-400 focus:outline-none focus:ring-2 focus:ring-variable"
	/>
	<div class="absolute right-2 inset-y-0 flex flex-col justify-center">
		<button
			type="button"
			tabindex="-1"
			aria-label="Increase"
			disabled={atMax}
			class="px-1 text-[9px] leading-none text-text-300 hover:text-variable transition-colors disabled:opacity-30 disabled:hover:text-text-300"
			on:click={() => bump(1)}
		>
			<Icon icon={faChevronUp} />
		</button>
		<button
			type="button"
			tabindex="-1"
			aria-label="Decrease"
			disabled={atMin}
			class="px-1 mt-1 text-[9px] leading-none text-text-300 hover:text-variable transition-colors disabled:opacity-30 disabled:hover:text-text-300"
			on:click={() => bump(-1)}
		>
			<Icon icon={faChevronDown} />
		</button>
	</div>
</div>