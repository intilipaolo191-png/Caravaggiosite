<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Caravaggio - Il Maestro del Barocco</title>
  <style>
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background-color: #fdf6e3;
      color: #333;
      margin: 0;
      padding: 0;
    }
    header {
      background-color: #3a3a3a;
      color: white;
      padding: 20px;
      text-align: center;
    }
    nav {
      display: flex;
      justify-content: center;
      background-color: #555;
    }
    nav button {
      background: none;
      border: none;
      color: white;
      padding: 15px 25px;
      cursor: pointer;
      font-size: 1rem;
      transition: background-color 0.3s;
    }
    nav button:hover, nav button.active {
      background-color: #777;
    }
    main {
      max-width: 900px;
      margin: 20px auto;
      padding: 0 20px;
    }
    section {
      display: none;
      animation: fadeIn 0.5s ease-in forwards;
    }
    section.active {
      display: block;
    }
    h1, h2 {
      color: #b22222;
    }
    /* Galleria opere */
    .gallery {
      display: flex;
      flex-wrap: wrap;
      gap: 15px;
      justify-content: center;
    }
    .gallery img {
      max-width: 250px;
      cursor: pointer;
      border: 3px solid transparent;
      transition: border-color 0.3s;
      border-radius: 8px;
    }
    .gallery img:hover {
      border-color: #b22222;
    }
    /* Lightbox */
    #lightbox {
      position: fixed;
      top: 0; left: 0; right: 0; bottom: 0;
      background: rgba(0,0,0,0.8);
      display: none;
      justify-content: center;
      align-items: center;
      z-index: 10;
    }
    #lightbox img {
      max-width: 90%;
      max-height: 80%;
      border: 5px solid white;
      border-radius: 10px;
    }
    #lightbox:target {
      display: flex;
    }
    /* Quiz */
    .quiz {
      max-width: 600px;
      margin: 0 auto;
      background: #fff7f7;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 0 10px #ccc;
    }
    .quiz button {
      margin-top: 10px;
      padding: 10px 20px;
      font-size: 1rem;
      cursor: pointer;
      background-color: #b22222;
      color: white;
      border: none;
      border-radius: 5px;
    }
    .quiz button:hover {
      background-color: #8b0000;
    }
    @keyframes fadeIn {
      from {opacity: 0;}
      to {opacity: 1;}
    }
  </style>
</head>
<body>

<header>
  <h1>Caravaggio - Il Maestro del Barocco</h1>
</header>

<nav>
  <button class="nav-btn active" data-section="home">Home</button>
  <button class="nav-btn" data-section="vita">Vita</button>
  <button class="nav-btn" data-section="tecnica">Tecnica</button>
  <button class="nav-btn" data-section="opere">Opere</button>
  <button class="nav-btn" data-section="attivita">Attività</button>
</nav>

<main>
  <section id="home" class="active">
    <h2>Benvenuto</h2>
    <p>Scopri la vita, la tecnica e le opere di Michelangelo Merisi, detto Caravaggio, uno dei più grandi pittori del Barocco.</p>
    <p>Naviga tra le sezioni e divertiti con i nostri quiz e giochi!</p>
  </section>

  <section id="vita">
    <h2>La Vita di Caravaggio</h2>
    <p>Michelangelo Merisi nacque nel 1571 a Caravaggio, in Italia. È noto per il suo stile drammatico e realista, che ha rivoluzionato la pittura del suo tempo.</p>
    <p>La sua vita fu turbolenta, segnata da numerosi scontri e un carattere difficile.</p>
  </section>

  <section id="tecnica">
    <h2>La Tecnica</h2>
    <p>Caravaggio è famoso per il suo uso innovativo della luce e dell'ombra (chiaroscuro), che dona profondità e realismo alle sue opere.</p>
    <p>Ha influenzato molti artisti successivi grazie al suo modo di rappresentare le scene in modo intenso e drammatico.</p>
  </section>

  <section id="opere">
    <h2>Opere Famosi</h2>
    <div class="gallery">
      <img src="https://upload.wikimedia.org/wikipedia/commons/2/23/Michelangelo_Caravaggio_-_The_Calling_of_Saint_Matthew.jpg" alt="La Vocazione di San Matteo" data-title="La Vocazione di San Matteo" />
      <img src="https://upload.wikimedia.org/wikipedia/commons/6/62/Michelangelo_Caravaggio_-_David_with_the_Head_of_Goliath_-_WGA12823.jpg" alt="Davide con la testa di Golia" data-title="Davide con la testa di Golia" />
      <img src="https://upload.wikimedia.org/wikipedia/commons/f/f9/Michelangelo_Caravaggio_-_Basket_of_Fruit_-_WGA12818.jpg" alt="Cesto di frutta" data-title="Cesto di frutta" />
    </div>
  </section>

  <section id="attivita">
    <h2>Quiz su Caravaggio</h2>
    <div class="quiz">
      <p id="quiz-question">Chi era Caravaggio?</p>
      <button data-answer="wrong">Un musicista</button>
      <button data-answer="correct">Un pittore</button>
      <button data-answer="wrong">Uno scultore</button>
      <button data-answer="wrong">Un poeta</button>
      <p id="quiz-feedback"></p>
    </div>
  </section>
</main>

<!-- Lightbox per ingrandire le opere -->
<div id="lightbox" onclick="this.style.display='none'">
  <img src="" alt="Opera ingrandita" />
</div>

<script>
  // Navigazione tra sezioni
  const buttons = document.querySelectorAll('nav button');
  const sections = document.querySelectorAll('main section');

  buttons.forEach(btn => {
    btn.addEventListener('click', () => {
      buttons.forEach(b => b.classList.remove('active'));
      btn.classList.add('active');

      const target = btn.dataset.section;
      sections.forEach(section => {
        section.classList.toggle('active', section.id === target);
      });
    });
  });

  // Lightbox per galleria opere
  const galleryImages = document.querySelectorAll('.gallery img');
  const lightbox = document.getElementById('lightbox');
  const lightboxImg = lightbox.querySelector('img');

  galleryImages.forEach(img => {
    img.addEventListener('click', () => {
      lightbox.style.display = 'flex';
      lightboxImg.src = img.src;
      lightboxImg.alt = img.alt;
    });
  });

  // Quiz
  const quizButtons = document.querySelectorAll('.quiz button');
  const quizFeedback = document.getElementById('quiz-feedback');
  const quizQuestion = document.getElementById('quiz-question');

  quizButtons.forEach(button => {
    button.addEventListener('click', () => {
      if (button.dataset.answer === 'correct') {
        quizFeedback.textContent = 'Corretto! 🎉';
        quizFeedback.style.color = 'green';
      } else {
        quizFeedback.textContent = 'Sbagliato, riprova!';
        quizFeedback.style.color = 'red';
      }
    });
  });
</script>

</body>
</html>
