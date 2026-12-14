<script>
// @ts-ignore
const thisThing = new Intl.DateTimeFormat('en-US', {timeZone: "America/Vancouver", hour: "numeric", hour12: false}).format()

let isOpen = !(Number(thisThing) >= 22 || Number(thisThing) < 7);

let time = $state(new Date(new Date().toLocaleString("en-US", {timeZone: "America/Vancouver"})).toLocaleString())


setInterval(() => {
  if (!isOpen) {
    time = new Date(new Date().toLocaleString("en-US", {timeZone: "America/Vancouver"})).toLocaleString()
  }
}, 1000)
</script>



{#if (isOpen)}
  <div>
    Welcome to my website! What would you like to look into?
  </div>
{:else}
  <div class="text-center mx-auto">
    Sorry, this website is currently closed, as it is night time in Vancouver. Go to sleep!
    <br>
    Current time in Vancouver: {time}
  </div>
{/if}
