<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>7000 Times, My Love ❤️</title>
<style>
  * { box-sizing: border-box; }
  body {
    margin: 0; min-height: 100vh; overflow-x: hidden;
    background: #050505; color: #fff;
    font-family: Georgia, "Times New Roman", serif;
  }
  .intro {
    position: fixed; inset: 0; z-index: 5; display: grid;
    place-items: center; text-align: center; padding: 24px;
    background: radial-gradient(ellipse, #382039 0%, #090609 68%);
    animation: introOut 1.2s ease 3.2s forwards;
  }
  .words {
    font-size: clamp(32px, 8vw, 76px); line-height: 1.35;
    font-weight: bold; color: #ffb7d5;
    text-shadow: 0 0 18px #ff4e9b;
    animation: pulse 1.5s ease-in-out infinite alternate;
  }
  .words small { display: block; font-size: .32em; color: #fff; }
  @keyframes pulse { to { transform: scale(1.08); opacity: .75; } }
  @keyframes introOut { to { opacity: 0; visibility: hidden; } }
  main { width: 100%; max-width: 850px; margin: auto; padding: 18px 12px 35px; text-align: center; }
  h1 { color: #ff9fc8; font-size: clamp(24px, 5vw, 38px); margin: 14px 0 5px; }
  .sub { color: #e7c5d5; font: 14px Arial, sans-serif; margin: 0 0 15px; }
  .portrait-wrap { overflow: hidden; width: 100%; }
  canvas {
    display: block; width: min(100%, 560px); height: auto; margin: 12px auto;
    transform-origin: center; animation: gentleZoom 12s ease-in-out infinite alternate;
    box-shadow: 0 0 28px #a52d69;
  }
  @keyframes gentleZoom { from { transform: scale(1); } to { transform: scale(1.045); } }
  #status { min-height: 22px; color: #ffc0dc; font: 13px Arial, sans-serif; }
  button {
    border: 0; border-radius: 24px; padding: 12px 22px; margin: 8px;
    background: #ed4d91; color: white; font-weight: bold; font-size: 15px;
  }
  .note { color: #bcaab4; font: 12px Arial, sans-serif; }
</style>
</head>
<body>
<div class="intro">
  <div class="words">
    I LOVE YOU
    <small>મને તારા પર પ્રેમ છે · मैं तुमसे प्यार करता हूँ</small>
    <small>愛してる · 사랑해 · Te amo · Je t'aime</small>
    <small>7000 times, and still counting... ❤️</small>
  </div>
</div>

<main>
  <h1>For My Mela Bacchaaaa ❤️</h1>
  <p class="sub">Every little word makes a picture of you.</p>
  <div class="portrait-wrap">
    <canvas id="portrait"></canvas>
  </div>
  <p id="status">Creating your 7000-times love portrait...</p>
  <button id="download" disabled>Download Love Portrait ❤️</button>
  <p class="note">Made with 7000 repetitions of “I love you so much mela bacchaaaa”.</p>
</main>

<script>
/*
  IMPORTANT:
  Put your wife's photo in the SAME GitHub repository as this file.
  Name the photo exactly: wife.jpg
*/
const PHOTO_URL = "./wife.jpg";
const MESSAGE = "I love you so much mela bacchaaaa ";
const REPEAT_COUNT = 7000;

const canvas = document.getElementById("portrait");
const ctx = canvas.getContext("2d");
const statusText = document.getElementById("status");
const downloadButton = document.getElementById("download");

function makePortrait(image) {
  const totalChars = MESSAGE.length * REPEAT_COUNT;
  const photoRatio = image.width / image.height;

  // Grid is calculated to use every character from all 7000 repetitions.
  const cols = Math.max(180, Math.round(Math.sqrt(totalChars * photoRatio)));
  const rows = Math.ceil(totalChars / cols);

  const cell = 3;
  canvas.width = cols * cell;
  canvas.height = rows * cell;

  const sample = document.createElement("canvas");
  sample.width = cols;
  sample.height = rows;
  const sampleCtx = sample.getContext("2d", { willReadFrequently: true });

  // Crop photo to the same portrait ratio as the text canvas.
  const sourceRatio = image.width / image.height;
  let sx = 0, sy = 0, sw = image.width, sh = image.height;
  if (sourceRatio > photoRatio) {
    sw = image.height * photoRatio;
    sx = (image.width - sw) / 2;
  } else {
    sh = image.width / photoRatio;
    sy = (image.height - sh) / 2;
  }
  sampleCtx.drawImage(image, sx, sy, sw, sh, 0, 0, cols, rows);
  const pixels = sampleCtx.getImageData(0, 0, cols, rows).data;

  ctx.fillStyle = "#080608";
  ctx.fillRect(0, 0, canvas.width, canvas.height);
  ctx.font = `${cell}px Arial`;
  ctx.textBaseline = "top";

  const fullText = MESSAGE.repeat(REPEAT_COUNT);
  for (let i = 0; i < fullText.length; i++) {
    const x = i % cols;
    const y = Math.floor(i / cols);
    const p = (y * cols + x) * 4;
    const brightness = (pixels[p] * 0.299 + pixels[p + 1] * 0.587 + pixels[p + 2] * 0.114) / 255;

    // Dark photo areas get dimmer letters; bright areas get brighter letters.
    const light = Math.round(45 + brightness * 205);
    ctx.fillStyle = `rgb(${light},${Math.round(light * 0.70)},${Math.round(light * 0.83)})`;
    ctx.fillText(fullText[i], x * cell, y * cell);
  }

  statusText.textContent = "Your portrait is ready — 7000 love messages ❤️";
  downloadButton.disabled = false;
}

const photo = new Image();
photo.onload = () => makePortrait(photo);
photo.onerror = () => {
  statusText.textContent = "Photo not found. https://github.com/amansonwani943/Love.html/blob/main/wife.jpg;
};
photo.src =https://github.com/amansonwani943/Love.html/blob/main/wife.jpg ;

downloadButton.addEventListener("click", () => {
  const link = document.createElement("a");
  link.download = "7000-times-my-love.png";
  link.href = canvas.toDataURL("image/png");
  link.click();
});
</script>
</body>
</html>
