<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#102c3c">
  <meta name="description" content="Eloro Connect offers companionship for hospital visits, lab appointments and visits to places of worship in Ernakulam, Kerala.">
  <title>Eloro Connect | Companion Service in Ernakulam</title>

  <link rel="icon" href="./logo.png">
  <link rel="stylesheet" href="./style.css">

  <style>
    .actions .whatsapp {
      background: #116649;
      border-color: #83d9b0;
      color: white;
    }

    .actions .whatsapp:hover {
      background: #0c513a;
    }

    @media (max-width: 500px) {
      .actions .whatsapp {
        grid-column: 1 / -1;
      }
    }
  </style>
</head>

<body>
  <header>
    <div class="wrap bar">
      <a class="brand" href="#home" aria-label="Eloro Connect home">
        <img src="./logo.png" alt="">
        <span>eloro<small>COMPANION SERVICE</small></span>
      </a>

      <nav aria-label="Main navigation">
        <a href="#services">Our services</a>
        <a href="tel:+919539394414">Contact us</a>
      </nav>
    </div>
  </header>

  <main id="home">
    <section class="hero" aria-labelledby="hero-title">
      <div class="wrap stage">
        <div class="copy">
          <p class="eyebrow"><i aria-hidden="true"></i> ERNAKULAM, KERALA</p>

          <h1 id="hero-title">Be there for<br><em>every journey.</em></h1>

          <p class="intro">
            Even when you’re miles away, an Eloro companion can be by
            your loved one’s side at a hospital appointment, on the
            journey home or during a visit to their place of worship.
          </p>

          <div class="actions">
            <a class="btn primary" href="https://eloroconnect.com/">
              <svg aria-hidden="true" width="20" height="20" viewBox="0 0 24 24"
                   fill="none" stroke="currentColor" stroke-width="1.7">
                <circle cx="12" cy="12" r="9"/>
                <ellipse cx="12" cy="12" rx="4" ry="9"/>
                <path d="M3 12h18"/>
              </svg>
              Visit our website
            </a>

            <button class="btn" type="button" id="open-app"
                    aria-haspopup="dialog" aria-controls="app-stores">
              <svg aria-hidden="true" width="20" height="20" viewBox="0 0 24 24"
                   fill="none" stroke="currentColor" stroke-width="1.7">
                <rect x="6" y="2" width="12" height="20" rx="3"/>
                <path d="M10 18h4"/>
              </svg>
              Get the app
            </button>

            <a class="btn" href="https://www.instagram.com/eloroconnect/">
              <svg aria-hidden="true" width="20" height="20" viewBox="0 0 24 24"
                   fill="none" stroke="currentColor" stroke-width="1.7">
                <rect x="3" y="3" width="18" height="18" rx="5"/>
                <circle cx="12" cy="12" r="4"/>
                <circle cx="17.5" cy="6.5" r=".7" fill="currentColor"/>
              </svg>
              Instagram
            </a>

            <a class="btn whatsapp" href="https://wa.me/919539394414">
              <svg aria-hidden="true" width="20" height="20" viewBox="0 0 24 24"
                   fill="none" stroke="currentColor" stroke-width="1.7"
                   stroke-linecap="round" stroke-linejoin="round">
                <path d="M21 11.5a9 9 0 0 1-13 8L3 21l1.4-5A9 9 0 1 1 21 11.5Z"/>
                <path d="M8 8c0 4 4 8 8 8l1-2-3-1-1 1-3-3 1-1-1-3Z"/>
              </svg>
              Chat on WhatsApp
            </a>
          </div>
        </div>

        <div class="portrait">
          <div class="ring" aria-hidden="true"></div>
          <img src="./companions.webp"
               alt="An Eloro companion and an older woman smiling at each other">
        </div>
      </div>
    </section>

    <section id="services" class="services wrap" aria-labelledby="services-title">
      <p class="eyebrow"><i aria-hidden="true"></i> OUR SERVICES</p>
      <h2 id="services-title">A companion for the visits that matter</h2>

      <div class="cards">
        <article>
          <img src="./hospital.webp" alt="" loading="lazy">
          <div>
            <h3>Hospital visits</h3>
            <p>A companion to help with registration, wait with your
               loved one and find the right consultation room.</p>
          </div>
        </article>

        <article>
          <img src="./lab.webp" alt="" loading="lazy">
          <div>
            <h3>Lab appointments</h3>
            <p>Someone to accompany your loved one for blood tests,
               scans and other scheduled investigations.</p>
          </div>
        </article>

        <article>
          <img src="./reports.webp" alt="" loading="lazy">
          <div>
            <h3>Report collection</h3>
            <p>Help collecting reports after a visit so your family
               can keep track of the paperwork.</p>
          </div>
        </article>

        <article>
          <span class="faith-art" aria-hidden="true">
            <svg width="64" height="64" viewBox="0 0 64 64"
                 fill="none" stroke="currentColor" stroke-width="1.8"
                 stroke-linecap="round">
              <path d="M6 42h52M13 49h38M23 55h18M17 42a15 15 0 0 1 30 0"/>
              <path d="M32 11v8M11 21l6 6M53 21l-6 6M5 33l6 2M59 33l-6 2"/>
            </svg>
          </span>
          <div>
            <h3>Faith Companion</h3>
            <p>Someone to accompany your loved one to their place of
               worship and stay by their side during the visit.</p>
          </div>
        </article>
      </div>
    </section>
  </main>

  <footer>
    <div class="wrap bar">
      <span>Eloro Companion Service</span>
      <a href="tel:+919539394414">Call +91 95393 94414</a>
    </div>
  </footer>

  <dialog id="app-stores" aria-labelledby="app-title">
    <form method="dialog">
      <button aria-label="Close app choices" autofocus>×</button>
    </form>

    <h2 id="app-title">Get the Eloro app</h2>
    <p>Choose your app store.</p>

    <a class="store" href="https://apps.apple.com/app/eloro/id6796661836">
      App Store · iPhone &amp; iPad
    </a>
    <a class="store"
       href="https://play.google.com/store/apps/details?id=com.eloro.mobileapp">
      Google Play · Android
    </a>
  </dialog>

  <script>
    const appButton = document.getElementById("open-app");
    const appStores = document.getElementById("app-stores");

    appButton.addEventListener("click", () => appStores.showModal());
  </script>
</body>
</html>
