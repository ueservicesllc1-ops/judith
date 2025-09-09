
<script lang="ts">
  export let name: string;
  export let color: string = '#2D9CDB'; // Default to blue
  export let muted: boolean = false;
  export let soloed: boolean = false;
</script>

<div class="channel">
  <div class="channel-name">{name}</div>
  <div class="volume-meter" style="background-color: {color};"></div>
  <div class="channel-buttons">
    <button class:active={muted} on:click={() => (muted = !muted)}>M</button>
    <button class:active={soloed} on:click={() => (soloed = !soloed)}>S</button>
  </div>
</div>

<style>
  .channel {
    display: flex;
    flex-direction: column;
    align-items: center;
    background-color: #161b22;
    padding: 0.5rem;
    border-radius: 0.25rem;
    width: 80px;
    gap: 0.5rem;
    border: 1px solid #30363d;
  }

  .channel-name {
    font-size: 0.75rem;
    font-weight: bold;
    color: #c9d1d9;
  }

  .volume-meter {
    width: 100%;
    height: 100px;
    border-radius: 0.25rem;
  }

  .channel-buttons {
    display: flex;
    gap: 0.25rem;
  }

  .channel-buttons button {
    background-color: #30363d;
    color: #c9d1d9;
    border: 1px solid #484f58;
    border-radius: 0.25rem;
    cursor: pointer;
    width: 30px;
    height: 30px;
    font-size: 0.8rem;
    font-weight: bold;
    transition: background-color 0.2s, color 0.2s;
  }

  .channel-buttons button:hover {
      background-color: #484f58;
  }

  .channel-buttons button.active {
    background-color: #f85149; /* Red for active mute/solo */
    color: white;
    border-color: #f85149;
  }
</style>
