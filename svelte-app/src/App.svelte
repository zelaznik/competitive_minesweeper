<script>
  import { onMount } from 'svelte';

  onMount(() => {
    // Inject legacy initializers after mount
    const inject = (src) => {
      const s = document.createElement('script');
      s.src = src;
      document.head.appendChild(s);
    };
    inject('/js/prepare_menu.js');
    inject('/js/prepare.js');
    inject('/js/document_ready.js');
  });
</script>

<div id="contents">
  <div id='cssmenu'>
    <ul class="menu-group">
      <li class="choice level-choice" name="beginner"><a href="javascript:void(0)"><span>Beginner</span></a></li>
      <li class="choice level-choice" name="intermediate"><a href="javascript:void(0)"><span>Intermediate</span></a></li>
      <li class="choice level-choice" name="expert"><a href="javascript:void(0)"><span>Expert</span></a></li>
      <li class="choice level-choice active" name="demo"><a href="javascript:void(0)"><span>Demo</span></a></li>
    </ul>
    <ul class="menu-group align-right">
      <li class="choice game-type-choice" name="solo"><a href="javascript:void(0)"><span>Single Player</span></a></li>
      <li class="choice game-type-choice active" name="robot"><a href="javascript:void(0)"><span>Fight The Robot</span></a></li>
    </ul>
  </div>

  <div id="split-screen" class="split-screen">
    <div class="game-container game-container-left">
      <div id="main" class="game border-convex">
        <div id="aux" class="aux border-concave">
          <canvas class='aux-item score-canvas' id="main-score-canvas"></canvas>
          <canvas class="aux-item faces" id="main-faces-button"></canvas>
          <canvas class='aux-item timer-canvas' id="main-timer-canvas"></canvas>
        </div>
        <canvas class="board border-concave" id="main-board-canvas"></canvas>
      </div>
    </div>

    <div class="game-container game-container-right">
      <div id="opponent" class="game border-convex">
        <div id="aux" class="aux border-concave">
          <canvas class='aux-item score-canvas' id="opponent-score-canvas"></canvas>
          <canvas class="aux-item faces" id="opponent-faces-button"></canvas>
          <canvas class='aux-item timer-canvas' id="opponent-timer-canvas"></canvas>
        </div>
        <canvas class="board border-concave" id="opponent-board-canvas"></canvas>
      </div>
    </div>
  </div>

  <div class="statistics">
    <div class="statistics-main">
      <div class="meter blue">
        <span class="label">Your Squares Cleared</span>
        <span class="statusbar" id="main-pct-cells-cleared" style="width: 0%">
          Your Squares Cleared
        </span>
      </div>
      <div class="meter orange">
        <span class="label">Your Mines Flagged</span>
        <span class="statusbar" id="main-pct-mines-flagged" style="width: 0%">
          Your Mines Flagged
        </span>
      </div>
    </div>
    <div class="statistics-opponent">
      <div class="meter red">
        <span class="label">Opponent's Squares Cleared</span>
        <span class="statusbar" id="opponent-pct-cells-cleared" style="width: 0%">
          Opponent's Squares Cleared
        </span>
      </div>
      <div class="meter green">
        <span class="label">Opponent's Mines Flagged</span>
        <span class="statusbar" id="opponent-pct-mines-flagged" style="width: 0%">
          Opponent's Mines Flagged
        </span>
      </div>
    </div>
  </div>
</div>
