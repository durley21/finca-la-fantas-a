<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />

  <!-- 👉 CAMBIAR AQUÍ: descripción real para tu negocio -->
  <meta name="description" content="Finca La Fantasía – Enlaces, contacto, ubicación, servicios y galería." />

  <!-- 👉 CAMBIAR AQUÍ: título que se verá en pestañas y previews -->
  <title>Finca La Fantasía - Enlaces y Contacto</title>

  <!-- ✅ SEO / Compartir en redes (Open Graph) -->
  <!-- 👉 CAMBIAR AQUÍ: URL final donde lo publicarás -->
  <link rel="canonical" href="meta property="og:type" content="website" />
  <!-- 👉 CAMBIAR AQUÍ: URL final -->
  <meta property="og:url" content="https://TU-DOMINIO.com/" />
  <!-- 👉 CAMBIAR AQUÍ: título para redes -->
  <meta property="og:title" content="🌿 Finca La Fantasía | Enlaces, contacto y servicios" />
  <!-- 👉 CAMBIAR AQUÍ: descripción para redes -->
  <meta property="og:description" content="Reserva, contacto, ubicación, servicios incluidos y galería en un solo link." />
  <!-- 👉 CAMBIAR AQUÍ: imagen de portada (ideal 1200x630) -->
  <meta property="og:image" content="https://TU-DOMINIO.com/og-cover.jpg" />
  <meta property="og:image:width" content="1200" />
  <meta property="og:image:height" content="630" />
  <meta property="og:locale" content="es_CO" />

  <!-- ✅ Twitter Card (X) -->
  <meta name="twitter:card" content="summary_large_image" />
  <!-- 👉 CAMBIAR AQUÍ: tu @ si tienes -->
  <meta name="twitter:site" content="@tu_usuario" />
  <meta name="twitter:title" content="🌿 Finca La Fantasía | Link en Bio" />
  <meta name="twitter:description" content="Contacto, ubicación, servicios incluidos y galería." />
  <!-- 👉 CAMBIAR AQUÍ: misma imagen OG -->
  <meta name="twitter:image" content="https://TU-DOMINIO.com/og-cover.jpg" />

  <!-- Extras útiles -->
  <meta name="theme-color" content="#2d5016" />

  <!-- 👉 Opcional: favicon -->
  <link rel="icon" hrefm/favicon.png

  <!-- ✅ Tu CSS original (sin cambios de diseño) -->
  <style>
    *{margin:0;padding:0;box-sizing:border-box;}
    body{
      font-family:'Segoe UI',Tahoma,Geneva,Verdana,sans-serif;
      background: linear-gradient(135deg,#2d5016 0%, #4a7c2c 100%);
      color:#111;
      padding:2rem;
      min-height:100vh;
    }
    .container{
      max-width:860px;
      margin:0 auto;
      background: rgba(255,255,255,.96);
      border-radius:20px;
      padding:3rem;
      box-shadow:0 20px 60px rgba(0,0,0,.30);
    }
    header{ text-align:center; margin-bottom:1.25rem; }
    h1{
      color:#2d5016;
      font-size:2.6rem;
      border-bottom:3px solid #d97831;
      padding-bottom:1rem;
      display:inline-block;
    }
    .subtitle{ margin-top:.75rem; color:#4a7c2c; font-weight:600; }
    section{ margin-top:1.75rem; }
    h2{
      color:#4a7c2c;
      font-size:1.75rem;
      margin-bottom:1rem;
      display:flex;
      align-items:center;
      gap:.5rem;
    }
    .card{ background:#f5efe6; border-radius:15px; padding:1.25rem; margin:1rem 0; }
    .contact-item{ margin:.65rem 0; font-size:1.05rem; color:#333; line-height:1.45; }
    .contact-item strong{ color:#2d5016; display:inline-block; min-width:150px; }
    a{ color:inherit; }
    .tel{ color:#d97831; text-decoration:none; font-weight:700; }
    .tel:hover{ text-decoration:underline; }
    .btn{
      display:block; width:100%; text-decoration:none; color:#fff;
      padding:1rem 1.25rem; border-radius:12px; margin:.9rem 0;
      text-align:center; font-weight:700; font-size:1.08rem;
      transition: transform .2s ease, box-shadow .2s ease, filter .2s ease;
      box-shadow:0 6px 18px rgba(0,0,0,.14);
    }
    .btn:hover{ transform: translateY(-2px); filter:brightness(.98); box-shadow:0 10px 26px rgba(0,0,0,.18); }
    .btn:active{ transform: translateY(0px); }
    .whatsapp{ background:#25D366; }
    .video{ background:#c4312b; }
    .instagram{ background:linear-gradient(45deg,#f09433 0%,#e6683c 25%,#dc2743 50%,#cc2366 75%,#bc1888 100%); }
    .facebook{ background:#1877f2; }
    .website{ background:#4a7c2c; }
    .location{ background:#2d5016; color:#fff; border-radius:15px; padding:1.25rem; text-align:center; }
    .location p{ margin:.75rem 0; font-size:1.15rem; }
    .location a{ color:#ffd700; text-decoration:none; font-weight:800; }
    .location a:hover{ text-decoration:underline; }
    .services{ background:#fdfbf7; border-radius:15px; padding:1.25rem; }
    ul{ list-style:none; padding-left:0; }
    li{ color:#333; padding:.55rem 0; font-size:1.03rem; border-bottom:1px solid #e0e0e0; }
    li:last-child{ border-bottom:none; }
    li::before{ content:"✓"; color:#4a7c2c; font-weight:900; margin-right:.55rem; }
    .gallery{ background:#fdfbf7; border-radius:15px; padding:1.25rem; }
    .gallery p{ text-align:center; color:#666; margin-bottom:1rem; }
    .grid{ display:grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap:1rem; }
    .g-item{
      border-radius:14px; overflow:hidden; background:#fff;
      box-shadow:0 6px 18px rgba(0,0,0,.12);
      position:relative;
    }
    .g-item img{ width:100%; height:220px; object-fit:cover; display:block; }
    .g-cap{
      position:absolute; left:0; right:0; bottom:0;
      padding:10px 12px;
      background: linear-gradient(to top, rgba(45,80,22,.90), rgba(45,80,22,0));
      color:#fff; font-weight:800; font-size:1rem;
    }
    footer{ text-align:center; color:#666; margin-top:2rem; padding-top:1rem; border-top:2px solid #e0e0e0; font-style:italic; }
    @media (max-width: 600px){
      body{ padding:1rem; }
      .container{ padding:1.35rem; }
      h1{ font-size:2.0rem; }
      h2{ font-size:1.45rem; }
      .contact-item strong{ min-width:120px; }
      .g-item img{ height:200px; }
    }
  </style>
</head>

<body>
  <main class="container">
    <header>
      <h1>🌿 Finca La Fantasía 🌿</h1>
      <div class="subtitle">Enlaces, contacto y servicios en un solo lugar</div>
    </header>

    <section aria-labelledby="contacto">
      <h2 id="contacto">📞 Contacto principal</h2>
      <div class="card">
        <!-- 👉 CAMBIAR AQUÍ: nombre -->
        <div class="contact-item"><strong>Nombre:</strong> Alex Mauricio Cardona Moreno</div>

        <!-- 👉 CAMBIAR AQUÍ: número -->
        <div class="contact-item"><strong>Celular:</strong>
          <a class="tel" href="tel:+573113031572    </div>

        <!-- 👉 CAMBIAR AQUÍ: wa.me + texto -->
        <a class="btn whatsapp"
           href="https://wa.me/573113031572?text=Hola,%20me%20interesa%20conocer%20más%20sobre%20Finca%20La%20Fantasía"
          tion>

    <section aria-labelledby="video">
      <h2 id="video">🎥 Video (Instagram)</h2>
      <div class="card">
        <!-- 👉 CAMBIAR AQUÍ: link del video -->
        <a class="btn video"
           href="https://www.instagram.com/p/DINU1s-slvGHeKCPpbhy4rupZnm</a>
      </div>
    </section>

    <section aria-labelledby="redes">
      <h2 id="redes">🌐 Redes sociales y web</h2>
      <div class="card">
        <!-- 👉 CAMBIAR AQUÍ: tu IG -->
        <a class="btn instagram"
           href="https://www.instagram.com/alex_fincalafantasia/"
           target!-- 👉 CAMBIAR AQUÍ: tu FB -->
        <a class="btn facebook"
           href="https://www.facebook.com/share/1A8TZfyFZk/"
           target="_AR AQUÍ: tu web -->
        <a class="btn website"
           href="https://www.cenabventadepropiedadraiz.com</div>
    </section>

    <section aria-labelledby="ubicacion">
      <div class="location">
        <h2 id="ubicacion" style="color:#fff; margin-top:0;">📍 Ubicación</h2>

        <!-- 👉 CAMBIAR AQUÍ: ciudad/sector -->
        <p><strong>Barbosa, Antioquia</strong><br>Sector El Carretero</p>

        <!-- 👉 CAMBIAR AQUÍ: link maps -->
        <a href="https://maps.google.com/?q=Finca+La+Fantasia+Barbosa+Antioquia+El+Carretero"
          /a>
      </div>
    </section>

    <section aria-labelledby="servicios">
      <h2 id="servicios">✨ Servicios incluidos</h2>
      <div class="services">
        <ul>
          <li>🚌 Transporte desde punto de encuentro</li>
          <li>🩺 Tarjeta de asistencia médica</li>
          <li>🍽️ Desayuno, almuerzo y refrigerio</li>
          <li>☕ Tinto, aromática y fruta durante el día</li>
          <li>🦶 Caminata sensorial descalza</li>
          <li>🛀 Masajes y baño con sal de mar</li>
          <li>👣 Sendero terapéutico – Reflexología podal</li>
          <li>🌿 Caminata ecológica a la Fuente de la Eterna Juventud</li>
          <li>💦 Cascadas naturales con hidromasaje</li>
          <li>🎉 Bingo recreativo y actividades grupales</li>
        </ul>
      </div>
    </section>

    <section aria-labelledby="galeria">
      <h2 id="galeria">📸 Galería de fotos</h2>
      <div class="gallery">
        <p>Conoce nuestras instalaciones</p>

        <!-- ✅ RECOMENDACIÓN: para redes y rendimiento, usa URLs (no base64).
             👉 CAMBIAR AQUÍ: reemplaza por tus fotos en hosting/CDN -->
        <div class="grid">
          <div class="g-item">
            <img src="https://TU-DOMINIO.com/fotos/foto1.jpg" alt="Instal="g-cap">Instalaciones</div>
          </div>
          <div class="g-item">
            <img src="https://TU-DOMINIO.com/fotos/foto        <div class="g-cap">Zonas naturales</div>
          </div>
          <div class="g-item">
            <img src="https://.com/fotos/foto3.jpg
            <div class="g-cap">Cascadas</div>
          </div>
        </div>

        <!-- Si quieres conservar tu galería original en base64, puedes pegar aquí tu bloque <div class="grid">... original -->
      </div>
    </section>

    <footer>
      “Respira, desconéctate y renueva tu energía en la naturaleza”
    </footer>
  </main>
</body>
</html>

