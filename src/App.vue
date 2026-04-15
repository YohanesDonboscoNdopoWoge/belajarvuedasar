<template>
  <div class="app">
    <!-- Navigation -->
    <nav class="navbar">
      <div class="container nav-container">
        <div class="logo">
          <span class="logo-text">DONBOSCO</span>
          <span class="logo-sub">WOGE © 2026</span>
        </div>
        <ul class="nav-menu">
          <li><a href="#home" class="nav-link">Home</a></li>
          <li><a href="#profile" class="nav-link">Profile</a></li>
          <li><a href="#project" class="nav-link">Project</a></li>
          <li><a href="#contact" class="nav-link">Contact</a></li>
        </ul>
      </div>
    </nav>

    <HomeSection @navigate="scrollToSection" />
    <ProfileSection />
    <ProjectSection />
    <ContactSection />

    <footer class="footer">
      <div class="container">
        <div class="footer-content">
          <div class="footer-brand">
            <h3>DONBOSCO WOGE</h3>
            <p>© 2026 All rights reserved</p>
          </div>
          <div class="footer-links">
            <a href="#home">Home</a>
            <a href="#profile">Profile</a>
            <a href="#project">Project</a>
            <a href="#contact">Contact</a>
          </div>
          <div class="footer-contact">
            <span>✉️ boscomof@gmail.com</span>
            <span>📞 0852-4645-4792</span>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<script>
import HomeSection from './components/HomeSection.vue'
import ProfileSection from './components/ProfileSection.vue'
import ProjectSection from './components/ProjectSection.vue'
import ContactSection from './components/ContactSection.vue'

export default {
  name: 'App',
  components: {
    HomeSection,
    ProfileSection,
    ProjectSection,
    ContactSection
  },
  methods: {
    scrollToSection(sectionId) {
      const element = document.getElementById(sectionId)
      if (element) {
        element.scrollIntoView({ behavior: 'smooth' })
      }
    }
  }
}
</script>

<style scoped>
.app {
  min-height: 100vh;
  background:#0a192f;
}

.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  background: rgba(4, 10, 21, 0.95);
  backdrop-filter: blur(1px);
  z-index: 1000;
  padding: 1rem 0;
  border-bottom: 1px solid rgba(100, 255, 218, 0.1);
}

.nav-container {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  display: flex;
  flex-direction: column;
}

.logo-text {
  font-size: 1.3rem;
  font-weight: 600;
  color: #64ffda;
}

.logo-sub {
  font-size: 0.65rem;
  color: #8892b0;
  letter-spacing: 2px;
}

.nav-menu {
  display: flex;
  list-style: none;
  gap: 2rem;
}

.nav-link {
  color: #ccd6f6;
  text-decoration: none;
  font-weight: 500;
  font-size: 0.9rem;
  transition: color 0.3s;
}

.nav-link:hover {
  color: #64ffda;
}

.footer {
  background: rgba(4, 10, 21, 0.95);
  padding: 2rem 0;
  border-top: 1px solid rgba(100, 255, 218, 0.1);
}

.footer-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.footer-brand h3 {
  font-size: 1rem;
  color: #64ffda;
  margin-bottom: 0.25rem;
}

.footer-brand p {
  color: #8892b0;
  font-size: 0.8rem;
}

.footer-links {
  display: flex;
  gap: 2rem;
}

.footer-links a {
  color: #ccd6f6;
  text-decoration: none;
  font-size: 0.85rem;
  transition: color 0.3s;
}

.footer-links a:hover {
  color: #64ffda;
}

.footer-contact {
  display: flex;
  gap: 1.5rem;
  color: #8892b0;
  font-size: 0.8rem;
}

@media (max-width: 768px) {
  .nav-menu {
    display: none;
  }
  
  .footer-content {
    flex-direction: column;
    text-align: center;
    gap: 1rem;
  }
  
  .footer-links {
    flex-wrap: wrap;
    justify-content: center;
  }
  
  .footer-contact {
    flex-direction: column;
    gap: 0.5rem;
  }
}
</style>