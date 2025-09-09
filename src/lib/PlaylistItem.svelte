
<script lang="ts">
  export let index: number;
  export let title: string;
  export let original: string;
  export let keyNote: string;
  export let bpm: number;
</script>

<div class="item-container">
    <div class="item-index">{index}</div>
    <div class="item-icon">🎵</div>
    <div class="item-details">
        <div class="item-title">{title}</div>
        <div class="item-original">{original}</div>
    </div>
    <div class="item-key">{keyNote}</div>
    <div class="item-bpm">{bpm}</div>
    <div class="item-checkbox">☐</div>
</div>

<style>
  .item-container {
    display: flex;
    align-items: center;
    padding: 0.5rem;
    border-bottom: 1px solid #30363d;
    color: #c9d1d9;
    font-size: 0.9rem;
  }

  .item-container:hover {
      background-color: #161b22;
  }

  .item-index, .item-icon, .item-key, .item-bpm, .item-checkbox {
    margin-right: 1rem;
  }

  .item-details {
      flex-grow: 1;
  }

  .item-title {
      font-weight: bold;
  }

  .item-original {
      font-size: 0.8rem;
      color: #8b949e;
  }
</style>
