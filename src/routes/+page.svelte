<script lang="ts">
    import Title from '$lib/components/Title.svelte';
    import data from '$lib/data/metadata.json';
    import Map from '$lib/components/Map.svelte';
    import Walkman from '$lib/components/Walkman.svelte'

    let currentLoc = $state(0)
    let audioPlayer: any;
    let path = $state(`/records/${data[0].fileName}`)
    let marker = $state(data[0].loc)
    let inMapAnimation = $state(false)
    let audioPlaying = $state(false)
    let currTime = $state(0)
    let duration = $state(0)

    function OnSelect(idx: number, icon: string) {
        if (icon == "play") {
            playAudio()
            return
        }

        if (audioPlaying) {
            return
        }
        if (icon == "down") {
            idx += 1
            if (idx >= data.length) {
                idx = 0
            }
        } else if (icon == "up") {
            idx -= 1
            if (idx < 0) {
                idx = data.length - 1
            }
        }
        if (currentLoc != idx) {
            currentLoc = idx
            path = `/records/${data[idx].fileName}`
            marker =  data[idx].loc
            inMapAnimation = true
            audioPlayer.load()
        }
    }

    function playAudio(): void {
        if (!audioPlaying) {
            audioPlayer.play()
        } else  {
            audioPlayer.pause()
        }
        audioPlaying = !audioPlaying
    }
</script>
<div class="fixed inset-x-0 top-0 z-50 flex min-h-full w-full flex-col items-center justify-between px-2 pointer-events-none">
    <Title inMapAnimation={inMapAnimation}></Title>
    <Walkman items={data} {OnSelect} {currentLoc} {audioPlaying} {currTime} {duration}></Walkman>
</div>
<Map marker={marker} bind:inMapAnimation={inMapAnimation}></Map>

<audio class="hidden" bind:this={audioPlayer} bind:currentTime={currTime} bind:duration src="{path}"></audio>
