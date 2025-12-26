# Sukoon-e-qalb-<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For Sana Only ✨</title>
    <style>
        :root { --pink: #ff4d6d; --light-pink: #ffccd5; --dark: #590d22; }
        body { margin: 0; font-family: 'Poppins', sans-serif; background: #fff0f3; color: var(--dark); overflow-x: hidden; }
        
        /* Navigation */
        nav { background: white; padding: 15px; position: fixed; width: 100%; top: 0; display: flex; justify-content: center; gap: 20px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); z-index: 1000; }
        nav a { text-decoration: none; color: var(--pink); font-weight: bold; cursor: pointer; transition: 0.3s; }
        nav a:hover { color: var(--dark); }

        section { height: 100vh; display: flex; flex-direction: column; align-items: center; justify-content: center; padding: 20px; text-align: center; border-bottom: 1px solid var(--light-pink); }
        
        h1 { font-size: 3rem; margin-bottom: 10px; }
        p { max-width: 600px; font-size: 1.2rem; line-height: 1.6; }
        .btn { background: var(--pink); color: white; border: none; padding: 12px 25px; border-radius: 25px; cursor: pointer; margin-top: 20px; font-size: 1.1rem; }
        
        /* Specific Page Styles */
        #home { background: linear-gradient(to bottom, #ffccd5, #fff0f3); }
        #memories { background: #fff; }
        .card-container { display: flex; gap: 20px; flex-wrap: wrap; justify-content: center; }
        .card { background: var(--light-pink); padding: 20px; border-radius: 15px; width: 200px; box-shadow: 5px 5px 15px rgba(0,0,0,0.05); }

        /* Secret Page Surprise */
        #no-btn { position: relative; transition: 0.2s; }
    </style>
</head>
<body>

    <nav>
        <a onclick="scrollToSection('home')">Home</a>
        <a onclick="scrollToSection('about')">About You</a>
        <a onclick="scrollToSection('memories')">Memories</a>
        <a onclick="scrollToSection('confession')">Dil Ki Baat</a>
        <a onclick="scrollToSection('question')">Surprise</a>
    </nav>

    <section id="home">
        <h1>Hi Sana! ✨</h1>
        <p>Yeh website sirf tumhare liye banayi hai. Ise dhyan se dekhna...</p>
        <button class="btn" onclick="scrollToSection('about')">Aage Badho 👇</button>
    </section>

    <section id="about">
        <h1>Why You Are Special? 🌟</h1>
        <div class="card-container">
            <div class="card"><h3>Tumhari Hasi</h3><p>Jo poore kamre ko roshan kar deti hai.</p></div>
            <div class="card"><h3>Tumhara Swag</h3><p>Flirt toh tum sabse karti ho, par baat alag hai.</p></div>
            <div class="card"><h3>Tumhara Dil</h3><p>Jo sabka khayal rakhta hai.</p></div>
        </div>
    </section>

    <section id="memories">
        <h1>Sukoon-e-qalb ❤️‍🩹</h1>
        <p>Tum Ishg To Kro
Main Nibha Na Pau To Kehna, 
Manzil Tak Chalunga
Bich Me Chhor Jau To Kehna, 
Khud Se Jyada
Tum Pe Vishwas Karta Hu
Dhoka de Jau To Kehna, 
.</p>
        <p><i>(Badle Me Bas
Itna Tumse Chahta Hu Main 
Tumhare Liye Wafadar Hu
Tum Mere Liye Wafadar Rehna.)</i></p>
    </section>

    <section id="confession">
        <h1>Kuch Sach... ❤️</h1>
        <p>Sana, jab tum sabke saath flirt karti ho, main mazaak mein leta hoon, par sach kahun toh dil thoda jalta hai. Main tumhe sirf ek dost ki tarah nahi dekh pata.</p>
        <p><b>kaash tum abhi bhi samjh paao kaash🙂chalo chodo yrr🫠.</b></p>
    </section>

    <section id="question">
        <h1>Kya Tum Ek Coffee Pe Chalogi? ☕</h1>
        <div>
            <button class="btn" onclick="alert('Sana, You made my day! ❤️ Call me now!')">Haan Bilkul!</button>
            <button class="btn" id="no-btn" onmouseover="moveButton()">Nahi Re!</button>
        </div>
    </section>

    <script>
        // Smooth Scroll Function
        function scrollToSection(id) {
            document.getElementById(id).scrollIntoView({ behavior: 'smooth' });
        }

        // Funny No Button Logic
        function moveButton() {
            const btn = document.getElementById('no-btn');
            const x = Math.random() * (window.innerWidth - btn.offsetWidth);
            const y = Math.random() * (window.innerHeight - btn.offsetHeight);
            btn.style.position = 'absolute';
            btn.style.left = x + 'px';
            btn.style.top = y + 'px';
        }
    </script>

</body>
</html>
