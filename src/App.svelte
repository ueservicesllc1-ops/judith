
<script lang="ts">
  import MixerChannel from "./lib/MixerChannel.svelte";
  import Playlist from "./lib/Playlist.svelte";
  import FooterControls from "./lib/FooterControls.svelte";

  const channels = [
    { name: "CLICK", color: "#f85149" },
    { name: "CUES", color: "#f85149" },
    { name: "AG" },
    { name: "BASS" },
    { name: "BGVS", muted: true },
    { name: "DRUMS", muted: true },
    { name: "EG 1" },
    { name: "EG 2" },
    { name: "EG 3" },
    { name: "EG 4" },
    { name: "KEYS1" },
    { name: "KEYS2" },
    { name: "KEYS3" },
    { name: "KEYS4" },
    { name: "ORGAN" },
    { name: "PERC" },
    { name: "PIANO" },
    { name: "SYNTH B..." },
  ];
</script>

<main>
  <header>
    <button class="master-button">MASTER</button>
    <div class="transport-controls">
      <button>⏪</button>
      <button>▶️</button>
      <button>⏹️</button>
      <button>⏩</button>
    </div>
    <div class="time-display">00:00 / 05:29</div>
    <div class="spacer"></div>
    <div class="midi-controls">
      <button>MIDI IN</button>
      <button>OUTS</button>
    </div>
  </header>

  <div class="waveform-container">
    <p>Waveform will go here</p>
  </div>

  <div class="mixer-and-playlist">
    <div class="mixer-container">
      {#each channels as channel}
        <MixerChannel name={channel.name} color={channel.color} muted={channel.muted} />
      {/each}
    </div>

    <div class="playlist-container">
      <Playlist />
    </div>
  </div>

  <footer>
    <FooterControls />
  </footer>
</main>

<style>
  main {
    display: flex;
    flex-direction: column;
    height: 100vh;
    background-color: #0d1117;
    color: white;
  }

  header {
    display: flex;
    align-items: center;
    padding: 1rem;
    background-color: #161b22;
    border-bottom: 1px solid #30363d;
  }

  .master-button {
    background-color: white;
    color: black;
    border: none;
    padding: 0.5rem 1rem;
    border-radius: 0.25rem;
    cursor: pointer;
    font-weight: bold;
  }

  .transport-controls,
  .midi-controls {
    display: flex;
    gap: 0.5rem;
    margin: 0 1rem;
  }

  .transport-controls button,
  .midi-controls button {
    background: none;
    border: 1px solid #30363d;
    color: white;
    padding: 0.5rem;
    border-radius: 0.25rem;
    cursor: pointer;
  }

  .time-display {
    margin: 0 1rem;
  }

  .spacer {
    flex-grow: 1;
  }

  .waveform-container {
    height: 150px; /* Gave the waveform a fixed height */
    background-color: #0d1117;
    border-bottom: 1px solid #30363d;
    display: flex;
    align-items: center;
    justify-content: center;
    color: #484f58;
  }

  .mixer-and-playlist {
    display: flex;
    flex-grow: 1;
    overflow: hidden; /* Prevent vertical scrolling */
  }

  .mixer-container {
    flex-grow: 3;
    background-color: #010409;
    padding: 1rem;
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(80px, 1fr));
    gap: 1rem;
    overflow-y: auto; /* Allow scrolling within the mixer */
  }

  .playlist-container {
    flex-basis: 350px; /* Give the playlist a fixed width */
    flex-grow: 0;
    flex-shrink: 0;
    background-color: #0d1117;
    padding: 0;
    border-left: 1px solid #30363d;
    color: #484f58;
  }

  footer {
    background-color: #161b22;
    border-top: 1px solid #30363d;
    padding: 1rem;
    height: 180px; /* Gave the footer a fixed height */
  }
</style>
