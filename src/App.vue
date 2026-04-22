<template>
  <div>

    <!-- NAVBAR -->
    <nav class="navbar">
      <ul>
        <li><a href="#inicio">Inicio</a></li>
        <li><a href="#sobre">Sobre mí</a></li>
        <li><a href="#proyectos">Proyectos</a></li>
        <li><a href="#contacto">Contacto</a></li>
      </ul>
    </nav>

    <!-- HERO -->
    <section id="inicio" class="hero">
      <video autoplay muted loop playsinline class="video-bg">
        <source src="/video.mp4" type="video/mp4">
      </video>

      <div class="overlay"></div>

      <div class="contenido">
        <h1>Leslie Sáez Salazar</h1>
        <h2>Desarrolladora Frontend</h2>
        <p>Creo experiencias digitales modernas con Vue.js</p>
        <a href="#proyectos" class="btn">Ver proyectos</a>
      </div>
    </section>

    <!-- SOBRE MI -->
    <section id="sobre" class="sobre">
      <div class="perfil">
        <img :src="perfil" alt="Leslie">

        <div>
          <h2>Sobre mí</h2>
          <p>
            Desarrolladora frontend en formación con experiencia en Vue.js,
            consumo de APIs y creación de interfaces modernas.
          </p>
          <p>
            Me enfoco en desarrollar soluciones funcionales y centradas en el usuario.
          </p>
        </div>
      </div>
    </section>

    <!-- PROYECTOS -->
    <section id="proyectos" class="proyectos">
      <h2>Mis Proyectos</h2>

      <div class="card" v-for="p in proyectos" :key="p.nombre">
        <img :src="p.img" alt="">
        <h3>{{ p.nombre }}</h3>
        <p>{{ p.descripcion }}</p>
        <a :href="p.link" target="_blank">Ver proyecto</a>
      </div>

    </section>

    <!-- CONTACTO -->
    <section id="contacto" class="contacto">
      <h2>Contacto</h2>
      <p>📧 Email: lessaez@gmail.com</p>
      <p>📱 Teléfono: +56 9 8141 5420</p>
      <p>
        💼 LinkedIn:
        <a href="https://linkedin.com/in/lesliesaezsalazar" target="_blank">
          Ver perfil
        </a>
      </p>
    </section>

    <footer>
      <p>© 2026 Leslie Sáez Salazar</p>
    </footer>

  </div>
</template>

<script setup>
import perfil from './assets/img/perfil.png'

const proyectos = [
  {
    nombre: "Store Beauty",
    descripcion: "E-commerce en Vue con consumo de API",
    link: "https://storebeauty-2026.netlify.app/#/",
    img: new URL('./assets/img/showcase.jpg', import.meta.url).href
  },
  {
    nombre: "TaskFlow",
    descripcion: "Gestión de tareas",
    link: "https://taskflow-2026.netlify.app/",
    img: new URL('./assets/img/taskflow.jpg', import.meta.url).href
  },
  {
    nombre: "Smart Budget",
    descripcion: "Control financiero",
    link: "https://smartbudget-2026.netlify.app/",
    img: new URL('./assets/img/smartbudget.jpg', import.meta.url).href
  },
  {
    nombre: "Wallet",
    descripcion: "Aplicación financiera",
    link: "https://walletalke-2026.netlify.app/",
    img: new URL('./assets/img/alkewallet.jpg', import.meta.url).href
  },
  {
    nombre: "BookList",
    descripcion: "Gestión de libros",
    link: "https://lessaez.github.io/Proyecto-M6-BookList/#/",
    img: new URL('./assets/img/booklist.jpg', import.meta.url).href
  }
]
</script>

<style>
html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #0f172a;
  color: white;
}

/* NAVBAR */
.navbar {
  position: fixed;
  width: 100%;
  top: 0;
  background: rgba(0,0,0,0.8);
  display: flex;
  justify-content: center;
  padding: 15px;
  z-index: 1000;
}

.navbar ul {
  display: flex;
  gap: 20px;
  list-style: none;
}

.navbar a {
  color: white;
  text-decoration: none;
}

.navbar a:hover {
  color: #38bdf8;
}

/* HERO */
.hero {
  position: relative;
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
  overflow: hidden;
}

.video-bg {
  position: absolute;
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.overlay {
  position: absolute;
  width: 100%;
  height: 100%;
  background: rgba(0,0,0,0.7);
}

.contenido {
  position: relative;
  z-index: 2;
}

.contenido h1 {
  font-size: 42px;
}

/* BOTÓN */
.btn {
  display: inline-block;
  margin-top: 15px;
  padding: 10px 20px;
  background: white;
  color: #0a66c2;
  border-radius: 20px;
  text-decoration: none;
  font-weight: bold;
}

/* SOBRE MI */
.perfil {
  display: flex;
  gap: 20px;
  align-items: center;
}

.perfil img {
  width: 150px;
  border-radius: 50%;
  border: 3px solid #38bdf8;
  box-shadow: 0 0 20px rgba(56,189,248,0.6);
}

/* SECCIONES */
section {
  padding: 120px 20px;
  max-width: 1000px;
  margin: auto;
}

/* PROYECTOS */
.proyectos {
  text-align: center;
}

.card {
  background: #1e293b;
  padding: 20px;
  margin: 10px;
  border-radius: 12px;
  display: inline-block;
  width: 260px;
  transition: 0.3s;
}

.card:hover {
  transform: translateY(-10px) scale(1.05);
}

.card img {
  width: 100%;
  height: 150px;
  object-fit: cover;
  border-radius: 10px;
}

.card a {
  display: inline-block;
  margin-top: 10px;
  color: #38bdf8;
  text-decoration: none;
}

/* CONTACTO */
.contacto {
  text-align: center;
  background: #020617;
}

/* FOOTER */
footer {
  text-align: center;
  padding: 15px;
  background: black;
}

/* RESPONSIVE */
@media (max-width: 768px) {
  .perfil {
    flex-direction: column;
    text-align: center;
  }

  .card {
    width: 90%;
  }
}
</style>