# aarzoo-newyear
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Happy New Year Arzoo ❤️</title>
<style>
body {
  margin: 0;
  height: 100vh;
  background: linear-gradient(135deg, #8b0000, #ff1a1a);
  overflow: hidden;
  font-family: 'Segoe UI', sans-serif;
  color: white;
  text-align: center;
}

.container {
  position: relative;
  top: 50%;
  transform: translateY(-50%);
  padding: 20px;
}

h1 {
  font-size: 42px;
  margin-bottom: 10px;
}

h2 {
  font-size: 28px;
  margin-bottom: 30px;
  color: #ffd1d1;
}

p {
  font-size: 20px;
  max-width: 700px;
  margin: auto;
  line-height: 1.8;
}

/* Heart animation */
.heart {
  position: absolute;
  color: rgba(255, 255, 255, 0.7);
  font-size: 20px;
  animation: float 6s linear infinite;
}

@keyframes float {
  0% {
    transform: translateY(100vh) scale(0.5);
    opacity: 1;
  }
  100% {
    transform: translateY(-10vh) scale(1.2);
    opacity: 0;
  }
}
</style>
</head>

<body>

<div class="container">
  <h1>🎆 Happy New Year Arzoo ❤️</h1>
  <h2>From Adnan Khan</h2>

  <p>
    Arzoo…  
    Is naye saal ki shuruat main tumhara naam lena chahta hoon 💖  
    Kyun ke jab bhi future ka sochta hoon,  
    har tasveer mein sirf tum nazar aati ho.
    <br><br>
    Main perfect nahi hoon,  
    lekin meri niyyat, meri dua aur meri koshish  
    hamesha tumhare liye hogi 🌙
    <br><br>
    Agar kabhi meri baatein kam par jaayein,  
    to samajh lena meri feelings zyada hain.  
    Tum meri aadat nahi, meri zarurat ho.
    <br><br>
    Is saal main sirf waaday nahi,  
    tumhara saath, tumhari izzat  
    aur tumhari muskurahat sambhalna chahta hoon ❤️
    <br><br>
    Naya saal mubarak ho meri Arzoo…  
    Mera dil, meri dua — sab tumhare naam 🤍
  </p>
</div>

<script>
function createHeart() {
  const heart = document.createElement("div");
  heart.className = "heart";
  heart.innerHTML = "❤️";
  heart.style.left = Math.random() * 100 + "vw";
  heart.style.fontSize = Math.random() * 20 + 15 + "px";
  heart.style.animationDuration = Math.random() * 3 + 4 + "s";
  document.body.appendChild(heart);

  setTimeout(() => {
    heart.remove();
  }, 7000);
}

setInterval(createHeart, 300);
</script>

</body>
</html>
