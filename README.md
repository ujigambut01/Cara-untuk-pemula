# Cara-untuk-pemula
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <title>Multi Livestream YouTube</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
  <h1>🔴 Multi Livestream</h1>
  <p>Pilih channel live favoritmu</p>
</header>

<main>
  <div class="player">
    <iframe
      id="ytplayer"
      src="https://www.youtube.com/embed/VIDEO_ID_1?mute=1"
      allowfullscreen>
    </iframe>
  </div>

  <div class="channel-list">
    <button onclick="playLive('VIDEO_ID_1')">Channel 1</button>
    <button onclick="playLive('VIDEO_ID_2')">Channel 2</button>
    <button onclick="playLive('VIDEO_ID_3')">Channel 3</button>
    <button onclick="playLive('VIDEO_ID_4')">Channel 4</button>
  </div>
</main>

<footer>
  <p>Streaming resmi YouTube • GitHub Pages</p>
</footer>

<script src="script.js"></script>
</body>
</html>

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background-color: #0f0f0f;
  color: #ffffff;
  text-align: center;
}

header {
  background-color: #ff0000;
  padding: 15px;
}

header h1 {
  margin: 0;
  font-size: 22px;
}

header p {
  margin: 5px 0 0;
  font-size: 14px;
}

.player {
  position: relative;
  padding-bottom: 56.25%;
  height: 0;
  margin: 15px;
}

.player iframe {
  position: absolute;
  width: 100%;
  height: 100%;
  border: none;
  border-radius: 12px;
}

.channel-list {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 10px;
  padding: 10px;
}

.channel-list button {
  padding: 12px;
  background-color: #222;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 14px;
  cursor: pointer;
}

.channel-list button:hover {
  background-color: #ff0000;
}

footer {
  font-size: 12px;
  color: #aaa;
  padding: 10px;
}

function playLive(videoId) {
  const player = document.getElementById("ytplayer");
  player.src = "https://www.youtube.com/embed/" + videoId + "?mute=1";
}



