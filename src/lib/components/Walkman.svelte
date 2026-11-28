<script lang="ts">
    import WalkmanBtn from '$lib/components/WalkmanBtn.svelte'
    type soundMeta = {
        title: string
        loc: Array<number>
        desc: string
        time: string
    }
	let { items, OnSelect, currentLoc }: { items: soundMeta[], OnSelect: (idx: number, icon: string) => void, currentLoc: number } = $props();


</script>
<div class="walkman relative w-full h-60 -top-20 rounded-[5px] bg-[linear-gradient(#497496,#44607b)] pointer-events-auto">
  <div class="absolute left-88 top-25 z-99 flex flex-col gap-1">
    <WalkmanBtn icon="up" {OnSelect} {currentLoc}/>
    <!-- <WalkmanBtn icon="play" /> -->
    <WalkmanBtn icon="down" {OnSelect} {currentLoc}/>
  </div>
  <div class="walkman-right-side"></div>
  <div class="walkman-shadow-line"></div>
  <div class="sony">SONY</div>
  <div class="walkman-window">
    <div class="walkman-window-dots"></div>
    <div class="walkman-window-inner-window">
        <ul class="list-none pl-0 font-disp font-semibold text-xs [font-variation-settings:'ROND'_0]">
        {#each items as item, idx}
                <li class={["relative pl-5", idx == currentLoc && "text-white" ]}>
                    <div class={["absolute h-4 inset-x-0 top-px -z-50", idx == currentLoc && "bg-[#5086a6]"]}></div>
                    <p class="mt-0.5">{item.title}</p>
                </li>
        {/each}
        </ul>
    </div>
    <div class="walkman-window-frame"> </div>
  </div>
</div> 
<style>
@import url("https://fonts.googleapis.com/css2?family=Eczar:wght@600&display=swap");
 .walkman {
	 box-shadow: 0 -3px 2px -0.5px #6d90b6 inset, 3px 0 5px 2px #6a88ac inset, 0 4.5px 3px #a6d3f9 inset, 0 30px 20px -5px rgba(0,0,0,0.1), 0 65px 50px -10px rgba(0,0,0,0.05);
}
 .walkman-right-side {
	 display: block;
	 position: absolute;
	 width: 100%;
	 height: 60px;
	 -webkit-border-radius: 0 5px 5px 0;
	 -moz-border-radius: 0 5px 5px 0;
	 border-radius: 0 5px 5px 0;
	 opacity: 0.75;
	 background: linear-gradient(#bed2dd, #a8b3be);
	 box-shadow: -2.5px -3px 4px 2px #a4bad8 inset, 0 3px 1px #d9dcf1 inset;
}
 .sony {
	 font-family: 'Eczar', serif;
	 font-size: 30px;
	 letter-spacing: 3px;
	 transform: scale(1.2, 0.8);
	 transform-origin: top;
	 display: block;
	 position: absolute;
	 height: 80%;
	 left: 50px;
	 top: 65px;
	 background: -webkit-linear-gradient(-10deg, #bacdd7 20%, #fffff9 50%, #bacdd7 60%);
	 -webkit-background-clip: text;
	 -webkit-text-fill-color: transparent;
	 filter: drop-shadow(2px 2px #49647b);
}
 .walkman-shadow-line {
	 display: block;
	 position: absolute;
	 opacity: 1;
	 left: 0;
	 top: 62px;
	 width: 100%;
	 height: 6px;
	 background: linear-gradient(#4f6c88, #0e1b33, #6d90b6 80%);
}
 .walkman-window {
	 display: block;
	 position: absolute;
	 opacity: 0.8;
	 left: 40px;
	 top: 100px;
	 width: 75%;
	 height: 100px;
	 -webkit-border-radius: 5px;
	 -moz-border-radius: 5px;
	 border-radius: 5px;
	 border: 1px solid #2a4b64;
	 background: #0f1210;
}
 .walkman-window-frame {
	 position: absolute;
	 width: 95%;
	 height: 90%;
	 left: 7px;
	 top: 5px;
	 opacity: 0.8;
	 -webkit-border-radius: 5px;
	 -moz-border-radius: 5px;
	 border-radius: 5px;
	 background-color: transparent;
	 box-shadow: 1px -2px 4px 2px #1d201e inset, 3px 0 6px 2px #262c2d inset, 0 3px 1px #6c7d85 inset;
}
 .walkman-window-dots {
	 position: absolute;
	 width: 92%;
	 height: 90%;
	 left: 12px;
	 top: 5px;
	 opacity: 0.5;
	 -webkit-border-radius: 5px;
	 -moz-border-radius: 5px;
	 border-radius: 5px;
	 background-image: radial-gradient(#232625 40%, transparent 60%);
	 background-size: 5px 5px;
}
 .walkman-window-inner-window {
	 position: absolute;
	 width: 86%;
	 height: 60px;
	 left: 20px;
	 top: 20px;
	 opacity: 0.9;
	 -webkit-border-radius: 5px;
	 -moz-border-radius: 5px;
	 border-radius: 5px;
	 background-color: #c7d6d8;
	 box-shadow: 1px -2px 5px 2px #6c7d85 inset;
     overflow: hidden;
}

li::before {
  content: "";
  position: absolute;
  left: 0;
  top: 0.25em; /* Adjust vertical alignment */
  width: 1em;
  height: 1em;
  background-color: currentColor;
  mask: url("/cd.svg") no-repeat center / contain;
  -webkit-mask: url("/cd.svg") no-repeat center / contain;
}
</style>
