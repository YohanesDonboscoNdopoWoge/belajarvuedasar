<template>
    <section id="home" class="home-section">
      <div class="container">
        <div class="home-content">
          <div class="home-text slide-in-left">
            <div class="greeting">
              <span class="wave">👋</span> Hey, I'm a Web Developer
            </div>
            <h1 class="name">
              DONBOSCO<br>
              <span class="name-highlight">WOGE</span>
            </h1>
            <div class="copyright">© 2026</div>
            <div class="tagline">
              I build fast, scalable, and user-friendly web. I am proficient in several programming languages, web development, and database management, and I typically use Visual Studio Code as my software development tool.
            </div>
            <div class="home-buttons">
              <button @click="$emit('navigate', 'profile')" class="btn btn-primary">
                LET'S GOO!
              </button>
              <a href="#contact" class="btn btn-outline">
                Contact Me →
              </a>
            </div>
            <div class="contact-info-bottom">
              <span>✉️ bosc...ayo klik "Let's goo"</span>
              <span class="separator">|</span>
              <span>📞 08.. hayo brp coba, ayo liat2 dulu</span>
            </div>
          </div>
          <div class="home-image slide-in-right">
            <div class="image-wrapper">
              <div class="floating-shape shape-1"></div>
              <div class="floating-shape shape-2"></div>
              <div class="floating-shape shape-3"></div>
              
              <div class="profile-placeholder">
                <img src="/foto.png" alt="Donbosco Woge" />
              </div>
            </div>
          </div>
        </div>
      </div>
      
      <div class="scroll-indicator">
        <span class="scroll-text">Scroll Down</span>
        <div class="scroll-line"></div>
      </div>
    </section>
  </template>
  
  <script>
  export default {
    name: 'HomeSection',
    emits: ['navigate']
  }
  </script>
  
  <style scoped>
  .home-section {
    min-height: 100vh;
    display: flex;
    align-items: center;
    padding-top: 80px;
    position: relative;
  }
  
  .container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
  }
  
  .home-content {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 4rem;
    align-items: center;
  }
  
  .greeting {
    font-size: 1rem;
    color: #64ffda;
    letter-spacing: 1px;
    margin-bottom: 1rem;
    display: flex;
    align-items: center;
    gap: 0.5rem;
  }
  
  .wave {
    font-size: 1.5rem;
    animation: wave 1s infinite;
  }
  
  @keyframes wave {
    0%, 100% { transform: rotate(0deg); }
    25% { transform: rotate(20deg); }
    75% { transform: rotate(-20deg); }
  }
  
  .name {
    font-size: 4rem;
    font-weight: 800;
    line-height: 1.1;
    margin-bottom: 0.5rem;
    color: #ccd6f6;
  }
  
  .name-highlight {
    color: #64ffda;
  }
  
  .copyright {
    font-size: 1rem;
    color: #8892b0;
    margin-bottom: 1.5rem;
  }
  
  .tagline {
    color: #8892b0;
    margin-bottom: 2rem;
    font-size: 1rem;
    max-width: 550px;
    line-height: 1.7;
  }
  
  .home-buttons {
    display: flex;
    gap: 1rem;
    margin-bottom: 2rem;
  }
  
  .btn {
    padding: 0.8rem 2rem;
    border-radius: 4px;
    font-weight: 600;
    font-size: 1rem;
    cursor: pointer;
    transition: all 0.3s;
    border: none;
    text-decoration: none;
    display: inline-block;
  }
  
  .btn-primary {
    background: transparent;
    color: #64ffda;
    border: 2px solid #64ffda;
  }
  
  .btn-primary:hover {
    background: rgba(100, 255, 218, 0.1);
    transform: translateY(-3px);
  }
  
  .btn-outline {
    background: transparent;
    color: #ccd6f6;
    border: 2px solid #1e3a8a;
  }
  
  .btn-outline:hover {
    border-color: #64ffda;
    color: #64ffda;
    transform: translateY(-3px);
  }
  
  .contact-info-bottom {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    color: #8892b0;
    font-size: 0.9rem;
  }
  
  .contact-info-bottom .separator {
    color: #1e3a8a;
  }
  
  .home-image {
    animation-delay: 0.4s;
  }
  
  .image-wrapper {
    position: relative;
    width: 100%;
    aspect-ratio: 1;
    max-width: 450px;
    margin: 0 auto;
  }
  
  .floating-shape {
    position: absolute;
    border-radius: 30% 70% 70% 30% / 30% 30% 70% 70%;
    animation: float 6s ease-in-out infinite;
  }
  
  .shape-1 {
    width: 100%;
    height: 100%;
    background: linear-gradient(135deg, #64ffda 0%, #3b82f6 100%);
    opacity: 0.2;
    animation-delay: 0s;
  }
  
  .shape-2 {
    width: 90%;
    height: 90%;
    background: linear-gradient(135deg, #2563eb 0%, #60a5fa 100%);
    opacity: 0.2;
    top: 5%;
    left: 5%;
    animation-delay: 1s;
  }
  
  .shape-3 {
    width: 80%;
    height: 80%;
    background: linear-gradient(135deg, #1d4ed8 0%, #38bdf8 100%);
    opacity: 0.2;
    top: 10%;
    left: 10%;
    animation-delay: 2s;
  }
  
  .profile-placeholder {
    position: absolute;
    width: 70%;
    height: 70%;
    top: 15%;
    left: 15%;
    background: #112240;
    border-radius: 30% 70% 70% 30% / 30% 30% 70% 70%;
    display: flex;
    align-items: center;
    justify-content: center;
    border: 3px solid #64ffda;
    animation: float 6s ease-in-out infinite;
    animation-delay: 0.5s;
    overflow: hidden;
    box-shadow: 0 10px 40px rgba(0, 0, 0, 0.5);
  }
  
  .profile-placeholder img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.3s;
  }
  
  .profile-placeholder:hover img {
    transform: scale(1.05);
  }
  
  @keyframes float {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-10px); }
  }
  
  .scroll-indicator {
    position: absolute;
    bottom: 30px;
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 10px;
  }
  
  .scroll-text {
    font-size: 0.8rem;
    color: #64ffda;
    letter-spacing: 3px;
    writing-mode: vertical-rl;
    text-orientation: mixed;
  }
  
  .scroll-line {
    width: 2px;
    height: 80px;
    background: linear-gradient(to bottom, #64ffda, transparent);
    animation: pulse 2s infinite;
  }
  
  @keyframes pulse {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.5; }
  }
  
  .slide-in-left {
    animation: slideInLeft 0.8s ease forwards;
  }
  
  .slide-in-right {
    animation: slideInRight 0.8s ease forwards;
  }
  
  @keyframes slideInLeft {
    from {
      opacity: 0;
      transform: translateX(-50px);
    }
    to {
      opacity: 1;
      transform: translateX(0);
    }
  }
  
  @keyframes slideInRight {
    from {
      opacity: 0;
      transform: translateX(50px);
    }
    to {
      opacity: 1;
      transform: translateX(50);
    }
  }
  
  @media (max-width: 768px) {
    .home-content {
      grid-template-columns: 1fr;
      text-align: center;
      gap: 2rem;
    }
    
    .home-text {
      order: 2;
    }
    
    .home-image {
      order: 1;
    }
    
    .name {
      font-size: 2.8rem;
    }
    
    .home-buttons {
      justify-content: center;
    }
    
    .contact-info-bottom {
      justify-content: center;
      flex-wrap: wrap;
    }
    
    .tagline {
      margin-left: auto;
      margin-right: auto;
    }
    
    .scroll-text {
      writing-mode: horizontal-tb;
    }
  }
  </style>