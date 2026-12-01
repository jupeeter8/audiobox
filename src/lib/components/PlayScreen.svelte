<script lang="ts">
	import RcdList from './RcdList.svelte';
	let { items, currentLoc, currTime, duration }: { items: soundMeta[]; currentLoc: number; currTime: number; duration: number } = $props();

	const fmt = (s: number) => {
		if (!Number.isFinite(s)) return '0:00';
		return `${Math.floor(s / 60)}:${String(Math.floor(s % 60)).padStart(2, '0')}`;
	};
	let idx = currentLoc;
	const path = `/records/${items[currentLoc].fileName}`;

	function getAudioDuration(url) {
		return new Promise((resolve, reject) => {
			const audio = new Audio();
			audio.src = url;

			audio.addEventListener('loadedmetadata', () => {
				resolve(audio.duration); // Returns length in seconds
			});

			audio.addEventListener('error', (err) => {
				reject(err);
			});
		});
	}

	// Usage
	getAudioDuration(path).then((duration) => {
		console.log(`Duration: ${duration} seconds`);
	});
</script>

<RcdList
	{idx}
	{currentLoc}
	OnSelect={(idx, icon) => {}}
	spinning={true}
	title={items[currentLoc].title}
/>

<div>
<p>{fmt(currTime)} / {fmt(duration)}</p>
</div>