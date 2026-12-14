<script>
let isOpen = true;

let time = $state("")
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
  <div>
    Sorry, this website is currently closed, as it is night time in Vancouver. Go to sleep!
    <br>
    Current time in Vancouver: {time}
  </div>
{/if}
