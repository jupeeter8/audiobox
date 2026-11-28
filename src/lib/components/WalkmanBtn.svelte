<script lang="ts">
    let { icon,OnSelect,currentLoc }: { icon: 'up' | 'play' | 'down', OnSelect: (idx: number, icon: string) => void, currentLoc: number} = $props()
</script>
<button
    onclick={() => OnSelect(currentLoc, icon)}
    type="button"
    aria-label={icon}
    class="w-7 h-10 flex items-center justify-center bg-[linear-gradient(#bed2dd,#a8b3be)] shadow-[inset_2px_2px_#d9dcf1,inset_-2px_-2px_#8e9aa6] rounded-sm cursor-pointer active:shadow-[inset_2px_2px_#8e9aa6]"
>
    <span class={icon}></span>
</button>
<style>
    span {
        width: 0;
        height: 0;
        border-style: solid;
        border-color: transparent;
    }
    .up {
        border-width: 0 6px 8px 6px;
        border-bottom-color: #44607b;
    }
    .down {
        border-width: 8px 6px 0 6px;
        border-top-color: #44607b;
    }
    .play {
        border-width: 6px 0 6px 9px;
        border-left-color: #44607b;
        margin-left: 2px;
    }
</style>
