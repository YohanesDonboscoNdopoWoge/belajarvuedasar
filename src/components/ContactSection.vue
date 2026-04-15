<template>
  <section id="contact" class="contact-section">
    <div class="container">
      <div class="section-header fade-in-up">
        <span class="section-tag">CONTACT PERSON</span>
        <h2 class="section-title">Get In Touch</h2>
      </div>
      
      <div class="contact-content">
        <!-- Contact Info -->
        <div class="contact-info slide-in-left">
          <h3>CONTACT ME</h3>
          <div class="contact-details">
            <div class="contact-item">
              <span class="contact-icon">📧</span>
              <div class="contact-text">
                <span class="contact-label">Email</span>
                <a href="mailto:boscomof@gmail.com" class="contact-value">boscomof@gmail.com</a>
              </div>
            </div>
            <div class="contact-item">
              <span class="contact-icon">📱</span>
              <div class="contact-text">
                <span class="contact-label">Phone</span>
                <a href="tel:+6285246454792" class="contact-value">0852-4645-4792</a>
              </div>
            </div>
            <div class="contact-item">
              <span class="contact-icon">📍</span>
              <div class="contact-text">
                <span class="contact-label">Location</span>
                <span class="contact-value">Samarinda / Indonesia</span>
              </div>
            </div>
          </div>
          
          <!-- Social Links -->
          <div class="social-links">
            <h4>FOLLOW ME</h4>
            <div class="social-grid">
              
              <!-- GitHub -->
              <a href="https://github.com/ZZZZ" target="_blank" class="social-link">
                <span>ZZZZ</span>
                <span class="platform">GitHub</span>
              </a>
              
              <!-- LinkedIn -->
              <a href="https://www.linkedin.com/in/yohanes-donbosco-ndopo-woge-7371513b6/" target="_blank" class="social-link">
                <span>Yohanes Donbosco</span>
                <span class="platform">Ndopo Woge • LinkedIn</span>
              </a>
              
              <!-- Twitter/X -->
              <a href="https://twitter.com/BOSCOWOGE" target="_blank" class="social-link">
                <span>BOSCOWOGE</span>
                <span class="platform">Twitter</span>
              </a>
              
              <!-- Instagram -->
              <a href="https://instagram.com/boscowoge" target="_blank" class="social-link">
                <span>boscowoge</span>
                <span class="platform">Instagram</span>
              </a>
              
            </div>
          </div>
        </div>
        
        <!-- Contact Form -->
        <div class="contact-form slide-in-right">
          <h3>SEND MESSAGE</h3>
          <form @submit.prevent="handleSubmit">
            <div class="form-group">
              <input type="text" placeholder="Your Name" v-model="form.name" required>
            </div>
            <div class="form-group">
              <input type="email" placeholder="Your Email" v-model="form.email" required>
            </div>
            <div class="form-group">
              <input type="text" placeholder="Subject" v-model="form.subject" required>
            </div>
            <div class="form-group">
              <textarea placeholder="Your Message" v-model="form.message" rows="5" required></textarea>
            </div>
            <button type="submit" class="btn-submit">
              Send Message
              <span class="arrow">→</span>
            </button>
          </form>
        </div>
      </div>
      
      <!-- Thank You Section -->
      <div class="thank-you fade-in-up">
        <h2>THANK YOU</h2>
        <p>© 2026 - YOHANES DONBOSCO NDOPO WOGE</p>
        <div class="thank-you-line"></div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'ContactSection',
  data() {
    return {
      form: {
        name: '',
        email: '',
        subject: '',
        message: ''
      }
    }
  },
  methods: {
    handleSubmit() {
      alert('Thank you for your message! I will get back to you soon.')
      this.form = { name: '', email: '', subject: '', message: '' }
    }
  }
}
</script>

<style scoped>
.contact-section {
  padding: 100px 0;
  background: #0a192f;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

.section-header {
  text-align: left;
  margin-bottom: 3rem;
}

.section-tag {
  color: #64ffda;
  font-size: 0.9rem;
  letter-spacing: 2px;
  font-weight: 500;
}

.section-title {
  font-size: 2rem;
  font-weight: 600;
  margin-top: 0.5rem;
  color: #ccd6f6;
}

.contact-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 3rem;
  margin-bottom: 4rem;
}

.contact-info,
.contact-form {
  background: rgba(10, 25, 47, 0.4);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(100, 255, 218, 0.25);
  border-radius: 8px;
  padding: 2rem;
}

.contact-info h3,
.contact-form h3 {
  font-size: 1.2rem;
  letter-spacing: 1px;
  margin-bottom: 2rem;
  color: #64ffda;
}

.contact-details {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  margin-bottom: 2.5rem;
}

.contact-item {
  display: flex;
  align-items: flex-start;
  gap: 1rem;
}

.contact-icon {
  font-size: 1.5rem;
  color: #64ffda;
}

.contact-text {
  display: flex;
  flex-direction: column;
}

.contact-label {
  font-size: 0.75rem;
  color: #8892b0;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.contact-value {
  font-size: 1rem;
  color: #ccd6f6;
  text-decoration: none;
  transition: color 0.3s;
}

a.contact-value:hover {
  color: #64ffda;
}

/* Social Links */
.social-links h4 {
  font-size: 0.9rem;
  margin-bottom: 1rem;
  color: #64ffda;
  letter-spacing: 1px;
}

.social-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1rem;
}

.social-link {
  background: rgba(100, 255, 218, 0.05);
  padding: 1rem;
  border-radius: 8px;
  text-decoration: none;
  color: #ccd6f6;
  transition: all 0.3s;
  display: flex;
  flex-direction: column;
  border: 1px solid rgba(100, 255, 218, 0.1);
}

.social-link:hover {
  background: rgba(100, 255, 218, 0.1);
  border-color: #64ffda;
  transform: translateY(-3px);
}

.social-link span:first-child {
  font-weight: 600;
  margin-bottom: 0.25rem;
}

.social-link .platform {
  font-size: 0.75rem;
  opacity: 0.7;
}

/* Form */
.form-group {
  margin-bottom: 1.5rem;
}

.form-group input,
.form-group textarea {
  width: 100%;
  padding: 0.8rem;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(100, 255, 218, 0.2);
  border-radius: 6px;
  color: #ccd6f6;
  font-size: 0.95rem;
  transition: all 0.3s;
  font-family: inherit;
}

.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #64ffda;
  background: rgba(255, 255, 255, 0.08);
}

.form-group input::placeholder,
.form-group textarea::placeholder {
  color: #8892b0;
}

.btn-submit {
  width: 100%;
  padding: 1rem;
  background: transparent;
  color: #64ffda;
  border: 2px solid #64ffda;
  border-radius: 6px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  transition: all 0.3s;
}

.btn-submit:hover {
  background: rgba(100, 255, 218, 0.1);
  transform: translateY(-3px);
}

.btn-submit .arrow {
  transition: transform 0.3s;
}

.btn-submit:hover .arrow {
  transform: translateX(5px);
}

/* Thank You */
.thank-you {
  text-align: center;
  padding: 2rem;
}

.thank-you h2 {
  font-size: 2.5rem;
  font-weight: 700;
  color: #64ffda;
  margin-bottom: 0.5rem;
}

.thank-you p {
  color: #8892b0;
  margin-bottom: 1rem;
}

.thank-you-line {
  width: 100px;
  height: 2px;
  background: #64ffda;
  margin: 1rem auto;
}

/* Animations */
.fade-in-up {
  animation: fadeInUp 0.8s ease forwards;
}

.slide-in-left {
  animation: slideInLeft 0.8s ease forwards;
}

.slide-in-right {
  animation: slideInRight 0.8s ease forwards;
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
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
    transform: translateX(0);
  }
}

/* Responsive */
@media (max-width: 768px) {
  .contact-content {
    grid-template-columns: 1fr;
  }
  
  .social-grid {
    grid-template-columns: 1fr;
  }
  
  .thank-you h2 {
    font-size: 2rem;
  }
}
</style>