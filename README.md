<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Be My Valentine ❤️</title>
<style>
body {
  margin: 0;
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(135deg, #ff9a9e, #fad0c4);
  font-family: Arial, sans-serif;
}

.container {
  text-align: center;
}

h1 {
  color: #fff;
  margin-bottom: 30px;
}

button {
  padding: 12px 30px;
  font-size: 18px;
  border: none;
  border-radius: 25px;
  cursor: pointer;
}

#yesBtn {
  background: #ff4d6d;
  color: white;
  margin-right: 20px;
}

#noBtn {
  background: white;
  color: #ff4d6d;
  position: absolute;
}

#message {
  margin-top: 30px;
  font-size: 24px;
  color: white;
}
</style>
</head>

<body>
<div class="container">
  <h1>Will you be my Valentine? ❤️</h1>

  <button id="yesBtn">Yes</button>
  <button id="noBtn">No</button>

  <div id="message"></div>
</div>

<script>
const noBtn = document.getElementById("noBtn");
const yesBtn = document.getElementById("yesBtn");
const message = document.getElementById("message");

// Move NO button randomly
function moveNo() {
  const x = Math.random() * (window.innerWidth - 100);
  const y = Math.random() * (window.innerHeight - 50);

  noBtn.style.left = x + "px";
  noBtn.style.top = y + "px";
}

// Float away on hover or click
noBtn.addEventListener("mouseover", moveNo);
noBtn.addEventListener("click", moveNo);

// Yes button action
yesBtn.addEventListener("click", () => {
  message.innerHTML = "Yayyy! 💕 I knew you’d say YES 😍";
});
</script>

</body>
</html>
