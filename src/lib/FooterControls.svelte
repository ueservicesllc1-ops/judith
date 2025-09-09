
<script lang="ts">
  const keys = ["C", "Db", "D", "Eb", "E", "F", "Gb", "G", "Ab", "A", "Bb", "B"];
  let selectedKey = "D";
</script>

<div class="footer-controls-container">
  <div class="tonic-pad">
    <div class="tonic-pad-header">
      <button class="power-button">POWER</button>
      <div class="tonic-pad-title">
        <div>Tonic Pad</div>
        <div>Classic Foundation</div>
      </div>
    </div>
    <div class="tonic-pad-keys">
      {#each keys as key}
        <button class:selected={key === selectedKey} on:click={() => selectedKey = key}>{key}</button>
      {/each}
    </div>
  </div>
  <div class="preset-controls">
      <button>Preset Lock</button>
      <div class="master-volume"></div>
      <div class="master-buttons">
          <button>M</button>
          <button>S</button>
      </div>
  </div>
</div>

<style>
  .footer-controls-container {
      display: flex;
      justify-content: space-between;
      align-items: stretch;
      height: 100%;
      gap: 1rem;
  }

  .tonic-pad {
      background-color: #0d1117;
      border-radius: 0.25rem;
      border: 1px solid #30363d;
      padding: 0.5rem;
      display: flex;
      flex-direction: column;
      gap: 0.5rem;
      min-width: 400px;
  }

  .tonic-pad-header {
      display: flex;
      align-items: center;
      gap: 0.5rem;
  }

  .power-button {
      /* Style the power button */
  }

  .tonic-pad-title {
      font-size: 0.8rem;
  }

  .tonic-pad-keys {
      display: grid;
      grid-template-columns: repeat(6, 1fr);
      gap: 0.25rem;
  }

  .tonic-pad-keys button {
      background-color: #30363d;
      color: #c9d1d9;
      border: 1px solid #484f58;
      border-radius: 0.25rem;
      cursor: pointer;
      padding: 0.5rem;
      transition: background-color 0.2s;
  }

  .tonic-pad-keys button:hover {
      background-color: #484f58;
  }

  .tonic-pad-keys button.selected {
      background-color: #2D9CDB;
      color: white;
  }

  .preset-controls {
      display: flex;
      align-items: center;
      gap: 1rem;
      background-color: #0d1117;
      border-radius: 0.25rem;
      border: 1px solid #30363d;
      padding: 0.5rem 1rem;

  }

  .master-volume {
      width: 20px;
      height: 100%;
      background-color: #2D9CDB;
      border-radius: 0.25rem;
  }

  .master-buttons {
      display: flex;
      flex-direction: column;
      gap: 0.25rem;
  }

  .master-buttons button {
    background-color: #30363d;
    color: #c9d1d9;
    border: 1px solid #484f58;
    border-radius: 0.25rem;
    cursor: pointer;
    width: 30px;
    height: 30px;
  }

</style>
