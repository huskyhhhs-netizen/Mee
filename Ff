<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Pousi ❤️ Forever</title>

<style>
body {
  margin: 0;
  height: 100vh;
  background: linear-gradient(135deg, #ff758c, #ff7eb3);
  display: flex;
  justify-content: center;
  align-items: center;
  font-family: Arial, sans-serif;
  overflow: hidden;
}

.container {
  text-align: center;
}

h1, h2 {
  color: white;
}

button {
  padding: 12px 30px;
  font-size: 18px;
  border: none;
  border-radius: 12px;
  cursor: pointer;
  margin: 10px;
}

.yes-button {
  background: #ff2e63;
  color: white;
}

.no-button {
  background: #444;
  color: white;
}

.celebrate {
  display: none;
}

.heart {
  position: fixed;
  top: -10px;
  font-size: 26px;
  animation: fall 4s linear infinite;
}

@keyframes fall {
  to {
    transform: translateY(110vh);
    opacity: 0;
  }
}
</style>
</head>

<body>

<div class="container" id="questionBox">
  <h1>Pousi 💖</h1>
  <h2>Will you be my Valentine?</h2>
  <button class="yes-button" onclick="handleYesClick()">Yes</button>
  <button class="no-button" onclick="handleNoClick()">No</button>
</div>

<div class="container celebrate" id="celebrationBox">
  <h1>Forever Together 💕</h1>
  <h2>Pousi ❤️ Me</h2>
  <h2>🎉🎈💖</h2>
</div>

<script>
let messageIndex = 0;

const messages = [
  "Are you sure? 😢",
  "Please Pousi 🥺",
  "Don't break my heart 💔",
  "Think again 😭",
  "Last chance 😳"
];

function handleNoClick() {
  const noButton = document.querySelector('.no-button');
  const yesButton = document.querySelector('.yes-button');

  noButton.textContent = messages[messageIndex];
  messageIndex = (messageIndex + 1) % messages.length;

  const currentSize = parseFloat(
    window.getComputedStyle(yesButton).fontSize
  );
  yesButton.style.fontSize = `${currentSize * 1.3}px`;
}

function handleYesClick() {
  document.getElementById('questionBox').style.display = "none";
  document.getElementById('celebrationBox').style.display = "block";
  startHearts();
}

function startHearts() {
  setInterval(() => {
    const heart = document.createElement("div");
    heart.className = "heart";
    heart.innerHTML = "❤️";
    heart.style.left = Math.random() * 100 + "vw";
    heart.style.animationDuration = (Math.random() * 2 + 3) + "s";
    document.body.appendChild(heart);

    setTimeout(() => {
      heart.remove();
    }, 5000);
  }, 250);
}
</script>

</body>
</html>
