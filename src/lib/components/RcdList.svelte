<script lang="ts">
    let {idx, currentLoc, OnSelect, title, spinning = false}: { idx: number, currentLoc: number, OnSelect: (idx: number, icon: string) => void, title: string, spinning?: boolean} = $props()
</script>
<li onclick={() => OnSelect(idx, 'select')} class={["relative pl-5 h-5 snap-start cursor-pointer", idx == currentLoc && "text-white", spinning && "spin" ]}>
    <div class={["absolute h-4 inset-x-0 top-px -z-50", idx == currentLoc && "bg-[#5086a6]"]}></div>
    <p class="mt-0.5">{title}</p>
</li>
<style>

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
li.spin::before {
  animation: spin 2s linear infinite;
}
@keyframes spin {
  to { transform: rotate(360deg); }
}



.spin li {
  /* Runs the 'spin' keyframes over 2 seconds, at a constant speed, forever */
  animation: spin 2s linear infinite;
}

@keyframes spin {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}
</style>