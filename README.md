<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Anonymous Portfolio</title>
<style>
:root {
  --bg-color: #f2f2f2;
  --text-color: #333;
  --primary-color: #4CAF50;
  --secondary-color: #FF9800;
  --font-family: 'Segoe UI', Arial, sans-serif;
}
[data-theme="dark"] {
  --bg-color: #1e1e1e;
  --text-color: #f2f2f2;
  --primary-color: #4CAF50;
  --secondary-color: #FF9800;
}
* { box-sizing: border-box; margin: 0; padding: 0; }
body {
  margin: 0;
  font-family: var(--font-family);
  background: var(--bg-color);
  color: var(--text-color);
  transition: all 0.3s ease;
  scroll-behavior: smooth;
  background-image: linear-gradient(120deg, #4CAF50, #81C784, #AED581);
  background-size: 400% 400%;
  animation: gradientBG 15s ease infinite;
}
@keyframes gradientBG { 0% {background-position:0% 50%;} 50% {background-position:100% 50%;} 100% {background-position:0% 50%;} }

header {
  text-align: center;
  padding: 50px 20px;
  background: rgba(0,0,0,0.3);
  color: white;
  border-bottom: 3px solid var(--primary-color);
}
.profile-pic { width: 150px; border-radius: 50%; margin-bottom: 15px; border: 3px solid white; }
nav { text-align: center; margin: 20px 0; }
nav a { text-decoration: none; margin: 0 15px; color: var(--primary-color); font-weight: bold; transition: color 0.2s; }
nav a:hover { color: var(--secondary-color); }
section { padding: 60px 20px; max-width: 900px; margin: auto; opacity: 0; transform: translateY(30px); transition: all 0.6s ease-out; }
section.active { opacity:1; transform: translateY(0); }
h2 { color: var(--primary-color); margin-bottom: 20px; }
button { background-color: var(--primary-color); color: white; border: none; padding: 10px 20px; cursor: pointer; font-size: 16px; border-radius: 5px; transition: background 0.3s; }
button:hover { background-color: var(--secondary-color); }
.lang-btn { margin-left:10px; background-color: var(--secondary-color); }

/* Owner/Admin Panel Styles */
#ownerPanel { display:none; padding:20px; border:2px solid var(--primary-color); margin-top:20px; border-radius:8px; background:rgba(255,255,255,0.1); }
#ownerPanel input, #ownerPanel button { margin:5px 0; padding:5px; }
#adminList { margin-top:10px; }
</style>
</head>
<body data-theme="light">

<header>
  <img id="profilePic" src="https://via.placeholder.com/150" alt="Profile Picture" class="profile-pic">
  <p id="intro">Web Developer | Programmer | Designer</p>
  <button id="themeToggle">Toggle Dark Mode</button>
  <button class="lang-btn" id="langToggle">ES</button>
</header>

<nav>
  <a href="#about">About</a>
  <a href="#projects">Projects</a>
  <a href="#contact">Contact</a>
  <a href="#owner">Owner Panel</a>
</nav>

<section id="about">
  <h2 data-en="About Me" data-es="Sobre mí">About Me</h2>
  <p data-en="I’m a passionate developer building modern websites and apps." 
     data-es="Soy un desarrollador apasionado creando sitios web y aplicaciones modernas.">
    I’m a passionate developer building modern websites and apps.
  </p>
</section>

<section id="projects">
  <h2 data-en="Projects" data-es="Proyectos">Projects</h2>
  <ul>
    <li data-en="Project 1 – Description" data-es="Proyecto 1 – Descripción">Project 1 – Description</li>
    <li data-en="Project 2 – Description" data-es="Proyecto 2 – Descripción">Project 2 – Description</li>
    <li data-en="Project 3 – Description" data-es="Proyecto 3 – Descripción">Project 3 – Description</li>
  </ul>
</section>

<section id="contact">
  <h2 data-en="Contact" data-es="Contacto">Contact</h2>
  <p id="contactEmail" data-en="Email: example@example.com" data-es="Correo: ejemplo@ejemplo.com">
    Email: example@example.com
  </p>
  <button onclick="copyEmail()">Copy Email</button>
</section>

<section id="owner">
  <h2>Owner/Admin Panel</h2>
  <p>Login with Owner Credentials:</p>
  <input type="email" id="ownerEmail" placeholder="Email">
  <input type="password" id="ownerPassword" placeholder="Password">
  <button id="ownerLogin">Login</button>

  <div id="ownerPanel">
    <h3>Admin Management</h3>
    <input type="text" id="newAdmin" placeholder="New Admin Name/Email">
    <button id="addAdminBtn">Add Admin</button>

    <input type="text" id="searchAdmin" placeholder="Search Admin">
    <ul id="adminList"></ul>
  </div>
</section>

<script type="module">
  // Firebase imports
  import { initializeApp } from "https://www.gstatic.com/firebasejs/10.4.0/firebase-app.js";
  import { getAuth, signInWithEmailAndPassword, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/10.4.0/firebase-auth.js";
  import { getFirestore, collection, addDoc, getDocs, query, where } from "https://www.gstatic.com/firebasejs/10.4.0/firebase-firestore.js";

  // Firebase config
  const firebaseConfig = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_PROJECT_ID.appspot.com",
    messagingSenderId: "YOUR_SENDER_ID",
    appId: "YOUR_APP_ID"
  };
  const app = initializeApp(firebaseConfig);
  const auth = getAuth();
  const db = getFirestore();

  const ownerEmails = ["500816@vbstudents.com","Liam23503@gmail.com"];

  // Login owner
  document.getElementById('ownerLogin').addEventListener('click', async ()=>{
    const email = document.getElementById('ownerEmail').value;
    const password = document.getElementById('ownerPassword').value;
    try{
      const userCredential = await signInWithEmailAndPassword(auth,email,password);
      if(ownerEmails.includes(userCredential.user.email)){
        document.getElementById('ownerPanel').style.display='block';
        alert("Owner Access Granted!");
        loadAdmins();
      } else alert("Logged in, but not owner.");
    } catch(err){ alert(err.message); }
  });

  // Load admins from Firestore
  async function loadAdmins(filter=""){
    const list = document.getElementById('adminList');
    const q = query(collection(db,'admins'));
    const querySnapshot = await getDocs(q);
    list.innerHTML='';
    querySnapshot.forEach(doc=>{
      if(doc.data().name.toLowerCase().includes(filter.toLowerCase())){
        const li=document.createElement('li');
        li.textContent=doc.data().name;
        list.appendChild(li);
      }
    });
  }

  // Add admin
  document.getElementById('addAdminBtn').addEventListener('click', async ()=>{
    const name = document.getElementById('newAdmin').value.trim();
    if(!name) return;
    await addDoc(collection(db,'admins'),{name});
    document.getElementById('newAdmin').value='';
    loadAdmins();
  });

  // Search admin
  document.getElementById('searchAdmin').addEventListener('input', (e)=> loadAdmins(e.target.value));

  // ===== Other Website Features =====
  // Dark Mode
  document.getElementById('themeToggle').addEventListener('click', ()=>{
    const body=document.body;
    body.setAttribute('data-theme',body.getAttribute('data-theme')==='light'?'dark':'light');
  });

  // Scroll Animation
  const sections = document.querySelectorAll('section');
  const observer = new IntersectionObserver(entries=>{
    entries.forEach(entry=>{ if(entry.isIntersecting) entry.target.classList.add('active'); });
  },{threshold:0.1});
  sections.forEach(sec=>observer.observe(sec));

  // Smooth Scroll
  document.querySelectorAll('nav a').forEach(link=>{
    link.addEventListener
