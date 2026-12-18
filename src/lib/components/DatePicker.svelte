<script lang="ts">
	import { fly } from "svelte/transition";
	import Icon from "svelte-fa";
	import {
		faCalendarDays,
		faChevronLeft,
		faChevronRight,
	} from "@fortawesome/free-solid-svg-icons";
	import { flip, shift, offset } from "@floating-ui/dom";
	import { clickaway, createFloatingActions } from "$lib/actions";

	/** "YYYY-MM-DD", or "" when no date is set (same format as <input type="date">). */
	export let value = "";
	export let id: string | undefined = undefined;
	export let placeholder = "mm/dd/yyyy";

	const WEEKDAYS = ["Su", "Mo", "Tu", "We", "Th", "Fr", "Sa"];
	const MONTHS = [
		"January", "February", "March", "April", "May", "June",
		"July", "August", "September", "October", "November", "December",
	];

	// Fixed positioning lets the calendar escape the editor card's overflow-hidden.
	const [floatingRef, floatingContent] = createFloatingActions({
		strategy: "fixed",
		placement: "bottom-start",
		middleware: [offset(4), flip(), shift({ padding: 8 })],
	});

	let open = false;
	let viewYear = 0;
	let viewMonth = 0;

	const pad = (n: number) => `${n}`.padStart(2, "0");
	const toValue = (y: number, m: number, d: number) => `${y}-${pad(m + 1)}-${pad(d)}`;

	// Split the string by hand: new Date("YYYY-MM-DD") is read as UTC and can land on the wrong day.
	function parse(v: string) {
		const match = /^(\d{4})-(\d{2})-(\d{2})$/.exec(v ?? "");
		return match ? { y: +match[1], m: +match[2] - 1, d: +match[3] } : null;
	}

	$: selected = parse(value);
	$: display = selected ? `${pad(selected.m + 1)}/${pad(selected.d)}/${selected.y}` : "";

	const now = new Date();
	const today = { y: now.getFullYear(), m: now.getMonth(), d: now.getDate() };

	$: leadingBlanks = new Date(viewYear, viewMonth, 1).getDay();
	$: daysInMonth = new Date(viewYear, viewMonth + 1, 0).getDate();
	$: cells = [
		...Array(leadingBlanks).fill(null),
		...Array.from({ length: daysInMonth }, (_, i) => i + 1),
	] as (number | null)[];

	function toggle() {
		if (!open) {
			const start = selected ?? today;
			viewYear = start.y;
			viewMonth = start.m;
		}
		open = !open;
	}

	function shiftMonth(delta: number) {
		const next = new Date(viewYear, viewMonth + delta, 1);
		viewYear = next.getFullYear();
		viewMonth = next.getMonth();
	}

	function pick(day: number) {
		value = toValue(viewYear, viewMonth, day);
		open = false;
	}

	function pickToday() {
		value = toValue(today.y, today.m, today.d);
		open = false;
	}

	function clear() {
		value = "";
		open = false;
	}

	const isSelected = (day: number) =>
		!!selected && selected.y === viewYear && selected.m === viewMonth && selected.d === day;
	const isToday = (day: number) =>
		today.y === viewYear && today.m === viewMonth && today.d === day;
</script>

<svelte:window on:keydown={e => open && e.key === "Escape" && (open = false)} />

<div class="relative" use:clickaway={() => (open = false)}>
	<button
		{id}
		type="button"
		use:floatingRef
		on:click={toggle}
		aria-haspopup="dialog"
		aria-expanded={open}
		class="w-full h-10 px-3 flex items-center gap-2 bg-background rounded text-sm text-left focus:outline-none focus:ring-2 focus:ring-variable"
	>
		<Icon icon={faCalendarDays} class="text-text-300" />
		{#if display}
			<span class="text-text-400">{display}</span>
		{:else}
			<span class="text-text-200">{placeholder}</span>
		{/if}
	</button>

	{#if open}
		<div
			use:floatingContent
			role="dialog"
			aria-label="Choose date"
			class="z-50 w-64 p-3 bg-foreground rounded-md shadow-2xl text-sm text-text-400"
			transition:fly={{ y: -4, duration: 150 }}
		>
			<div class="flex items-center justify-between mb-2">
				<button
					type="button"
					aria-label="Previous month"
					class="p-1 text-text-300 hover:text-variable transition-colors"
					on:click={() => shiftMonth(-1)}
				>
					<Icon icon={faChevronLeft} />
				</button>
				<span class="font-semibold">{MONTHS[viewMonth]} {viewYear}</span>
				<button
					type="button"
					aria-label="Next month"
					class="p-1 text-text-300 hover:text-variable transition-colors"
					on:click={() => shiftMonth(1)}
				>
					<Icon icon={faChevronRight} />
				</button>
			</div>

			<div class="grid grid-cols-7 gap-1 text-center">
				{#each WEEKDAYS as weekday}
					<span class="text-xs font-medium text-text-300">{weekday}</span>
				{/each}

				{#each cells as day}
					{#if day === null}
						<span />
					{:else}
						<button
							type="button"
							class="h-8 rounded transition-colors
								{isSelected(day)
									? 'bg-variable text-white font-semibold'
									: isToday(day)
										? 'text-variable font-semibold hover:bg-background'
										: 'hover:bg-background'}"
							on:click={() => pick(day)}
						>
							{day}
						</button>
					{/if}
				{/each}
			</div>

			<div class="flex justify-between mt-2 pt-2 border-t border-background">
				<button
					type="button"
					class="text-xs font-medium text-text-300 hover:text-variable transition-colors"
					on:click={clear}
				>
					Clear
				</button>
				<button
					type="button"
					class="text-xs font-medium text-variable hover:opacity-80 transition-opacity"
					on:click={pickToday}
				>
					Today
				</button>
			</div>
		</div>
	{/if}
</div>