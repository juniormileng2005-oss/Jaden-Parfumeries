<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Jaden Parfumeries | Plus qu'un parfum, une aura</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

html{
    scroll-behavior:smooth;
}

body{
    font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;
    background:#070707;
    color:#fff;
    line-height:1.6;
}

header{
    position:fixed;
    top:0;
    left:0;
    width:100%;
    z-index:1000;
    background:rgba(7,7,7,.94);
    backdrop-filter:blur(15px);
    border-bottom:1px solid rgba(212,175,55,.25);
}

.nav{
    max-width:1150px;
    margin:auto;
    padding:17px 22px;
    display:flex;
    justify-content:space-between;
    align-items:center;
}

.logo{
    color:#d4af37;
    font-size:20px;
    font-weight:900;
    letter-spacing:3px;
}

.menu{
    display:flex;
    gap:20px;
}

.menu a{
    color:#ddd;
    text-decoration:none;
    font-size:14px;
}

.menu a:hover{
    color:#d4af37;
}

.hero{
    min-height:100vh;
    padding:130px 22px 70px;
    display:flex;
    align-items:center;
    justify-content:center;
    text-align:center;

    background:
    radial-gradient(circle at center,rgba(212,175,55,.20),transparent 32%),
    radial-gradient(circle at 20% 80%,rgba(255,255,255,.05),transparent 25%),
    linear-gradient(145deg,#050505,#151515,#050505);
}

.hero-content{
    max-width:800px;
}

.tag{
    display:inline-block;
    color:#d4af37;
    border:1px solid #d4af37;
    padding:7px 16px;
    border-radius:30px;
    font-size:11px;
    letter-spacing:2px;
    margin-bottom:25px;
}

.hero h1{
    font-size:clamp(40px,12vw,82px);
    line-height:1.05;
    letter-spacing:5px;
    margin-bottom:22px;
}

.gold{
    color:#d4af37;
}

.hero p{
    color:#bbb;
    font-size:18px;
    max-width:650px;
    margin:0 auto 15px;
}

.slogan{
    color:#d4af37!important;
    font-style:italic;
    font-size:20px!important;
    margin-bottom:30px!important;
}

.btn{
    display:inline-block;
    background:#d4af37;
    color:#080808;
    padding:14px 24px;
    border-radius:30px;
    text-decoration:none;
    font-weight:800;
    transition:.3s;
}

.btn:hover{
    transform:translateY(-4px);
    background:#f0d56a;
}

section{
    padding:90px 20px;
}

.container{
    max-width:1100px;
    margin:auto;
}

.title{
    text-align:center;
    margin-bottom:45px;
}

.title h2{
    font-size:35px;
    margin-bottom:8px;
}

.title p{
    color:#888;
}

.categories{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:20px;
}

.category{
    min-height:270px;
    border:1px solid rgba(212,175,55,.2);
    border-radius:22px;
    padding:35px 20px;
    text-align:center;
    background:linear-gradient(145deg,#171717,#0b0b0b);
    transition:.35s;
}

.category:hover{
    transform:translateY(-8px);
    border-color:#d4af37;
}

.icon{
    font-size:52px;
    margin-bottom:18px;
}

.category h3{
    color:#d4af37;
    font-size:22px;
    margin-bottom:10px;
}

.category p{
    color:#aaa;
    margin-bottom:20px;
}

.dark{
    background:#101010;
}

.feature{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:25px;
}

.feature-box{
    padding:40px 25px;
    border-radius:22px;
    background:linear-gradient(145deg,#171717,#090909);
    border:1px solid rgba(212,175,55,.2);
}

.feature-box h3{
    color:#d4af37;
    font-size:25px;
    margin-bottom:15px;
}

.feature-box p{
    color:#aaa;
}

.benefits{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:20px;
}

.benefit{
    text-align:center;
    padding:30px 15px;
}

.benefit span{
    font-size:38px;
}

.benefit h3{
    margin:12px 0 7px;
    color:#d4af37;
}

.benefit p{
    color:#888;
    font-size:14px;
}

.contact{
    text-align:center;
    background:
    radial-gradient(circle,rgba(212,175,55,.14),transparent 55%),
    #070707;
}

.location{
    color:#aaa;
    margin:15px 0 30px;
}

footer{
    text-align:center;
    padding:35px 20px;
    border-top:1px solid rgba(212,175,55,.2);
    background:#040404;
}

footer .slogan{
    color:#d4af37;
    margin-bottom:8px;
}

footer p{
    color:#666;
    font-size:13px;
}

@media(max-width:700px){

    .menu{
        gap:10px;
    }

    .menu a{
        font-size:11px;
    }

    .logo{
        font-size:16px;
    }

    .categories,
    .benefits,
    .feature{
        grid-template-columns:1fr;
    }

    .hero h1{
        letter-spacing:3px;
    }

    .hero p{
        font-size:16px;
    }
}
</style>
</head>

<body>

<header>
    <div class="nav">

        <div class="logo">JADEN</div>

        <nav class="menu">
            <a href="#parfums">Parfums</a>
            <a href="#bijoux">Bijoux</a>
            <a href="#contact">Contact</a>
        </nav>

    </div>
</header>


<!-- ACCUEIL -->

<section class="hero">

    <div class="hero-content">

        <div class="tag">
            PARFUMS • BIJOUX • ÉLÉGANCE
        </div>

        <h1>
            JADEN<br>
            <span class="gold">PARFUMERIES</span>
        </h1>

        <p>
            Entrez dans un univers où le parfum devient
            une signature et où chaque détail révèle votre élégance.
        </p>

        <p class="slogan">
            « Plus qu’un parfum, une aura. »
        </p>

        <a class="btn"
        href="https://wa.me/237681455107?text=Bonjour%20Jaden%20Parfumeries%20%F0%9F%96%A4%2C%20je%20souhaite%20passer%20une%20commande."
        target="_blank">

            💬 Commander sur WhatsApp

        </a>

    </div>

</section>


<!-- PARFUMS -->

<section id="parfums">

<div class="container">

    <div class="title">

        <h2>
            Nos <span class="gold">Parfums</span>
        </h2>

        <p>
            Trouvez la fragrance qui correspond à votre personnalité.
        </p>

    </div>


    <div class="categories">

        <div class="category">

            <div class="icon">🌹</div>

            <h3>Femme</h3>

            <p>
                Des fragrances élégantes, délicates
                et séduisantes.
            </p>

            <a class="btn"
            href="https://wa.me/237681455107?text=Bonjour%20Jaden%20Parfumeries%20%F0%9F%8C%B9%2C%20je%20cherche%20un%20parfum%20pour%20femme."
            target="_blank">
                Découvrir
            </a>

        </div>


        <div class="category">

            <div class="icon">🖤</div>

            <h3>Homme</h3>

            <p>
                Des senteurs puissantes, élégantes
                et affirmées.
            </p>

            <a class="btn"
            href="https://wa.me/237681455107?text=Bonjour%20Jaden%20Parfumeries%20%F0%9F%96%A4%2C%20je%20cherche%20un%20parfum%20pour%20homme."
            target="_blank">
                Découvrir
            </a>

        </div>


        <div class="category">

            <div class="icon">✨</div>

            <h3>Mixte</h3>

            <p>
                Des fragrances intemporelles
                pour tous les styles.
            </p>

            <a class="btn"
            href="https://wa.me/237681455107?text=Bonjour%20Jaden%20Parfumeries%20%E2%9C%A8%2C%20je%20cherche%20un%20parfum%20mixte."
            target="_blank">
                Découvrir
            </a>

        </div>

    </div>

</div>

</section>


<!-- BIJOUX -->

<section id="bijoux" class="dark">

<div class="container">

    <div class="title">

        <h2>
            L'univers <span class="gold">Bijoux</span>
        </h2>

        <p>
            La touche finale qui complète votre aura.
        </p>

    </div>


    <div class="feature">

        <div class="feature-box">

            <h3>💎 Bijoux élégants</h3>

            <p>
                Découvrez une sélection de bijoux
                pensés pour accompagner votre style
                et sublimer chaque occasion.
            </p>

            <br>

            <a class="btn"
            href="https://wa.me/237681455107?text=Bonjour%20Jaden%20Parfumeries%20%F0%9F%92%8E%2C%20je%20souhaite%20d%C3%A9couvrir%20vos%20bijoux."
            target="_blank">
                Voir les bijoux
            </a>

        </div>


        <div class="feature-box">

            <h3>🎁 Packs Parfum + Bijoux</h3>

            <p>
                Une fragrance accompagnée d'un bijou :
                le cadeau parfait pour marquer
                une occasion spéciale.
            </p>

            <br>

            <a class="btn"
            href="https://wa.me/237681455107?text=Bonjour%20Jaden%20Parfumeries%20%F0%9F%8E%81%2C%20je%20suis%20int%C3%A9ress%C3%A9(e)%20par%20un%20pack%20parfum%20%2B%20bijou."
            target="_blank">
                Découvrir les packs
            </a>

        </div>

    </div>

</div>

</section>


<!-- POURQUOI JADEN -->

<section>

<div class="container">

    <div class="title">

        <h2>
            Pourquoi <span class="gold">Jaden ?</span>
        </h2>

        <p>
            Une expérience pensée autour de votre aura.
        </p>

    </div>


    <div class="benefits">

        <div class="benefit">

            <span>✨</span>

            <h3>Élégance</h3>

            <p>
                Des produits sélectionnés
                avec soin.
            </p>

        </div>


        <div class="benefit">

            <span>💎</span>

            <h3>Qualité</h3>

            <p>
                Nous accordons une attention
                particulière à chaque détail.
            </p>

        </div>


        <div class="benefit">

            <span>💬</span>

            <h3>Conseils</h3>

            <p>
                Contactez-nous directement
                sur WhatsApp.
            </p>

        </div>

    </div>

</div>

</section>


<!-- À PROPOS -->

<section class="dark">

<div class="container">

    <div class="title">

        <h2>
            L'histoire <span class="gold">Jaden</span>
        </h2>

    </div>


    <div class="feature-box">

        <p>
            Jaden Parfumeries est un univers dédié
            aux personnes qui souhaitent exprimer
            leur personnalité à travers leurs fragrances
            et leurs accessoires.
        </p>

        <br>

        <p>
            Parce qu'un parfum ne se contente pas
            de sentir bon : il laisse une impression,
            raconte une histoire et devient une signature.
        </p>

        <br>

        <p class="gold">
            Plus qu’un parfum, une aura.
        </p>

    </div>

</div>

</section>


<!-- CONTACT -->

<section id="contact" class="contact">

<div class="container">

    <div class="title">

        <h2>
            Parlons de <span class="gold">votre aura</span>
        </h2>

        <p>
            Pour commander ou demander conseil,
            contactez directement Jaden Parfumeries.
        </p>

    </div>


    <div class="location">
        📍 Bertoua, Cameroun
    </div>


    <a class="btn"
    href="https://wa.me/237681455107?text=Bonjour%20Jaden%20Parfumeries%20%F0%9F%96%A4%2C%20je%20souhaite%20avoir%20plus%20d'informations."
    target="_blank">

        💬 Nous contacter sur WhatsApp

    </a>

</div>

</section>


<footer>

    <p class="slogan">
        « Plus qu’un parfum, une aura. »
    </p>

    <p>
        Jaden Parfumeries • Bertoua, Cameroun
    </p>

    <p>
        © 2026 Jaden Parfumeries
    </p>

</footer>

</body>
</html>
