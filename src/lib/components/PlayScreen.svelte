<script lang="ts">
	import RcdList from './RcdList.svelte';
	let { items, currentLoc, currTime, duration }: { items: soundMeta[]; currentLoc: number; currTime: number; duration: number } = $props();

	const progress = $derived(duration > 0 ? Math.min(currTime / duration, 1) : 0);

	const fmt =(s: number) => {
		if (!Number.isFinite(s)) return '0:00';
		return `${Math.floor(s / 60)}:${String(Math.floor(s % 60)).padStart(2, '0')}`;
	};
</script>

<RcdList
	idx={currentLoc}
	{currentLoc}
	OnSelect={() => {}}
	spinning={true}
	title={items[currentLoc].title}
/>

<div class="flex h-10 items-center gap-2 px-5">
	<div class="bar" role="progressbar" aria-valuemin="0" aria-valuemax={duration || 0} aria-valuenow={currTime}>
		<div class="fill" style:width="{progress * 100}%"></div>
	</div>
	<span class="text-[10px] leading-none tabular-nums">{fmt(currTime)}</span>
</div>

<style>
	.bar {
		flex: 1;
		height: 3px;
		/* faint pixel track */
		background: repeating-linear-gradient(90deg, #8fa3a8 0 3px, transparent 3px 4px);
	}
	.fill {
		height: 100%;
		/* solid pixel blocks */
		background: repeating-linear-gradient(90deg, #2a4b64 0 3px, transparent 3px 4px);
	}
</style>
