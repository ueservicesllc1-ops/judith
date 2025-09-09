
<script lang="ts">
  import PlaylistItem from "./PlaylistItem.svelte";

  const playlist = [
    { title: "ECO", original: "Original", keyNote: "D", bpm: 104 },
    { title: "YAWEH", original: "Original", keyNote: "C", bpm: 138 },
    { title: "ESTAR CONTIGO", original: "Original", keyNote: "G", bpm: 130 },
    { title: "ALABARE", original: "Original", keyNote: "G", bpm: 134 },
    { title: "SOCORRO", original: "Original", keyNote: "D", bpm: 100 },
    { title: "GRACIA SUBLIME", original: "Original", keyNote: "B", bpm: 101 },
    { title: "REY DE MI CORAZON", original: "Original", keyNote: "...", bpm: 68 },
  ];
</script>

<div class="playlist">
  <div class="playlist-header">
    <h3>Nuevas betel</h3>
    <a href="#">Setlists</a>
  </div>
  <div class="playlist-items">
    {#each playlist as item, i}
      <PlaylistItem index={i + 1} {...item} />
    {/each}
  </div>
  <div class="playlist-footer">
      <a href="#">+ Library</a>
      <a href="#">Edit setlist</a>
  </div>
</div>

<style>
  .playlist {
    color: #c9d1d9;
    height: 100%;
    display: flex;
    flex-direction: column;
  }

  .playlist-header, .playlist-footer {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0.5rem 1rem;
    background-color: #161b22;
    border-bottom: 1px solid #30363d;
  }

  .playlist-header h3 {
      margin: 0;
  }

  .playlist-header a, .playlist-footer a {
      color: #58a6ff;
      text-decoration: none;
  }

  .playlist-items {
      flex-grow: 1;
      overflow-y: auto;
  }

  .playlist-footer {
      border-top: 1px solid #30363d;
  }

</style>
