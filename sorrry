<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sorry Yaar 🥺</title>

<style>

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family: 'Poppins', sans-serif;
}

body{
    background: linear-gradient(135deg,#ff9a9e,#fad0c4,#fad0c4);
    min-height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    overflow-x:hidden;
    padding:20px;
}

.container{
    width:100%;
    max-width:850px;
    background:white;
    border-radius:25px;
    padding:35px;
    text-align:center;
    box-shadow:0 10px 35px rgba(0,0,0,0.2);
    animation: pop 1s ease;
}

@keyframes pop{
    from{
        transform:scale(0.8);
        opacity:0;
    }
    to{
        transform:scale(1);
        opacity:1;
    }
}

h1{
    color:#ff4d6d;
    font-size:42px;
    margin-bottom:15px;
}

p{
    font-size:20px;
    color:#444;
    line-height:1.7;
    margin-top:15px;
}

.hero-img{
    width:220px;
    border-radius:20px;
    margin:20px 0;
    box-shadow:0 8px 20px rgba(0,0,0,0.2);
}

.gallery{
    display:flex;
    flex-wrap:wrap;
    justify-content:center;
    gap:15px;
    margin-top:25px;
}

.gallery img{
    width:180px;
    height:180px;
    object-fit:cover;
    border-radius:20px;
    transition:0.4s;
    box-shadow:0 5px 15px rgba(0,0,0,0.2);
}

.gallery img:hover{
    transform:scale(1.08) rotate(2deg);
}

button{
    margin-top:30px;
    padding:15px 30px;
    border:none;
    background:#ff4d6d;
    color:white;
    font-size:20px;
    border-radius:50px;
    cursor:pointer;
    transition:0.3s;
}

button:hover{
    background:#ff1744;
    transform:scale(1.05);
}

#message{
    margin-top:25px;
    font-size:26px;
    color:#ff1744;
    font-weight:bold;
    display:none;
    animation: fade 1s ease;
}

@keyframes fade{
    from{
        opacity:0;
        transform:translateY(20px);
    }
    to{
        opacity:1;
        transform:translateY(0);
    }
}

.hearts{
    position:fixed;
    width:100%;
    height:100%;
    top:0;
    left:0;
    pointer-events:none;
    overflow:hidden;
}

.heart{
    position:absolute;
    color:red;
    font-size:25px;
    animation: float 6s linear infinite;
}

@keyframes float{
    from{
        transform:translateY(100vh) rotate(0deg);
        opacity:1;
    }
    to{
        transform:translateY(-10vh) rotate(360deg);
        opacity:0;
    }
}

</style>
</head>

<body>

<div class="hearts" id="hearts"></div>

<div class="container">

    <h1>मत गुस्सा हो ना 🥺💖</h1>

    <img 
    class="hero-img" 
    src="https://images.unsplash.com/photo-1517841905240-472988babdf9?q=80&w=800&auto=format&fit=crop" 
    alt="cute image">

    <p>
        देखो... गलती इंसानों से होती है 😭<br>
        और सबसे ज्यादा गलती मुझसे होती है 💀<br><br>

        लेकिन तुम गुस्सा होती हो ना...<br>
        तो ऐसा लगता है जैसे WiFi चला गया हो 😭📶
    </p>

    <div class="gallery">

        <img src="https://images.unsplash.com/photo-1518791841217-8f162f1e1131?q=80&w=800&auto=format&fit=crop">

        <img src="https://images.unsplash.com/photo-1525253086316-d0c936c814f8?q=80&w=800&auto=format&fit=crop">

        <img src="https://images.unsplash.com/photo-1519052537078-e6302a4968d4?q=80&w=800&auto=format&fit=crop">

    </div>

    <p>
        तुम हंसती हो तो अच्छा लगता है 😊<br>
        और जब reply late आता है तो heart attack 😭
    </p>

    <button onclick="showMessage()">
        यहाँ दबाओ 😭
    </button>

    <div id="message">
        अच्छा ठीक है...<br>
        मेरी तरफ से Dairy Milk 🍫 + Momos 🥟 + Unlimited Sorry 😭💖
    </div>

</div>

<script>

function showMessage(){
    document.getElementById("message").style.display = "block";
}

function createHeart(){
    const heart = document.createElement("div");
    heart.classList.add("heart");
    heart.innerHTML = "💖";

    heart.style.left = Math.random() * 100 + "vw";
    heart.style.animationDuration = (Math.random() * 3 + 3) + "s";
    heart.style.fontSize = (Math.random() * 20 + 20) + "px";

    document.getElementById("hearts").appendChild(heart);

    setTimeout(()=>{
        heart.remove();
    },6000);
}

setInterval(createHeart,300);

</script>

</body>
</html>
