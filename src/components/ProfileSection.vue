<template>
  <section id="profile" class="profile-section">
    <div class="container">
      <div class="section-header fade-in-up">
        <span class="section-tag">PROFILE</span>
        <h2 class="section-title">About Me</h2>
      </div>
      
      <div class="profile-content">
        <div class="profile-card slide-in-left">
          <div class="card-header">
            <span class="card-icon">👤</span>
            <h3>HELLO, I'AM YOHANES DONBOSCO NDOPO WOGE</h3>
          </div>
          <div class="card-body">
            <h4>ABOUT ME</h4>
            <p>
              Hi, I'm Donbosco, a Computer Science undergraduate student at Malawian University 
              with a background in business services and logistics. I'm active in various 
              campus organizations and focus on leadership and team coordination skills. 
              I possess technical skills in programming (Python, Java, C++), web development, 
              and database management. I'm dedicated to continuing to grow in the tech industry 
              and making a positive contribution through both my technical and organizational skills.
            </p>
            
            <div class="cv-button-wrapper">
              <button class="cv-profile-btn" @click="openCVModal">
                <span class="btn-icon">📄</span>
                View My Curriculum Vitae (CV)
                <span class="btn-arrow">→</span>
              </button>
            </div>
          </div>
        </div>
        
        <div class="experience-card slide-in-right">
          <div class="card-header">
            <span class="card-icon">💼</span>
            <h3>EXPERIENCE</h3>
          </div>
          <div class="card-body">
            <div class="experience-item">
              <div class="exp-icon">🏢</div>
              <div class="exp-content">
                <h4>Kepala Departemen Pendidikan & Kaderisasi</h4>
                <p>My job is to train new members</p>
                <span class="exp-date">2025 - 2025</span>
              </div>
            </div>
            <div class="experience-item">
              <div class="exp-icon">🚚</div>
              <div class="exp-content">
                <h4>Driver Shopee Food</h4>
                <p>receive orders through the app, purchase or pick up food from merchants, and deliver it to customers safely and on time</p>
                <span class="exp-date">2025 - 2025</span>
              </div>
            </div>
          </div>
        </div>
      </div>
      
      <div class="skills-section fade-in-up">
        <div class="skills-header">
          <h3 class="skills-title">TECHNICAL SKILLS</h3>
          <p class="skills-subtitle">My proficiency level in various technologies</p>
        </div>
        
        <div class="skills-grid">
          <div class="skill-item" v-for="skill in skills" :key="skill.name">
            <div class="skill-info">
              <div class="skill-icon">
                <i :class="skill.icon"></i>
              </div>
              <div class="skill-name-wrapper">
                <span class="skill-name">{{ skill.name }}</span>
                <span class="skill-percentage">{{ skill.level }}%</span>
              </div>
            </div>
            <div class="skill-bar">
              <div class="skill-progress" :style="{ width: skill.level + '%' }">
                <span class="progress-glow"></span>
              </div>
            </div>
            <p class="skill-description">{{ skill.description }}</p>
          </div>
        </div>
        
        <!-- Ringkasan Skill -->
        <div class="skills-summary">
          <div class="summary-item">
            <span class="summary-icon">⭐</span>
            <span class="summary-text">Top Skill: <strong>{{ topSkill.name }}</strong> ({{ topSkill.level }}%)</span>
          </div>
          <div class="summary-item">
            <span class="summary-icon">📊</span>
            <span class="summary-text">Average Proficiency: <strong>{{ averageLevel }}%</strong></span>
          </div>
          <div class="summary-item">
            <span class="summary-icon">💻</span>
            <span class="summary-text">Years of Experience: <strong>3+ years</strong></span>
          </div>
        </div>
      </div>
    </div>

    <!-- MODAL UNTUK CV -->
    <div v-if="showModal" class="modal-overlay" @click="closeModal">
      <div class="modal-container" @click.stop>
        <div class="modal-header">
          <div class="modal-title-wrapper">
            <span class="modal-icon">📄</span>
            <h2>Curriculum Vitae</h2>
          </div>
          <button class="modal-close" @click="closeModal">&times;</button>
        </div>
        
        <div class="modal-body">
          <div class="cv-actions">
            <button class="cv-open-btn" @click="openPDFInBrowser">
              <span>📖</span> Buka PDF di Browser
            </button>
            <a :href="cvPdfUrl" :download="cvFileName" class="cv-download-btn">
              <span>⬇️</span> Download PDF
            </a>
          </div>
          
          <div class="pdf-preview">
            <div v-if="pdfLoading" class="pdf-loading">
              <div class="spinner"></div>
              <p>Loading PDF preview...</p>
            </div>
            <iframe 
              :src="cvPdfUrl" 
              frameborder="0" 
              class="pdf-iframe"
              @load="pdfLoading = false"
            ></iframe>
          </div>
          
          <p class="modal-note">
            * Jika preview tidak muncul, klik "Buka PDF di Browser" untuk melihat langsung.
          </p>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'ProfileSection',
  data() {
    return {
      showModal: false,
      pdfLoading: true,
      skills: [
        { 
          icon: 'devicon-python-plain colored', 
          name: 'Python', 
          level: 90,
          description: 'Experienced in data analysis, automation scripts, and backend development using Django & Flask frameworks.'
        },
        { 
          icon: 'devicon-java-plain colored', 
          name: 'Java', 
          level: 85,
          description: 'Proficient in OOP concepts, Spring Boot framework, Android development, and desktop applications.'
        },
        { 
          icon: 'devicon-cplusplus-plain colored', 
          name: 'C++', 
          level: 80,
          description: 'Strong understanding of algorithms, data structures, memory management, and competitive programming.'
        },
        { 
          icon: 'devicon-html5-plain colored', 
          name: 'Web Dev', 
          level: 88,
          description: 'Building responsive websites with HTML5, CSS3, JavaScript, Vue.js, and modern frontend technologies.'
        },
        { 
          icon: 'devicon-mysql-plain colored', 
          name: 'Database', 
          level: 85,
          description: 'Skilled in MySQL, PostgreSQL, MongoDB, database design, optimization, and complex query writing.'
        },
        { 
          icon: 'devicon-vscode-plain colored', 
          name: 'VS Code', 
          level: 95,
          description: 'Daily driver for development. Master of extensions, shortcuts, debugging, and productivity optimization.'
        }
      ]
    }
  },
  computed: {
    cvPdfUrl() {
      return '/CVvvv.pdf'
    },
    cvFileName() {
      return 'CVvvv.pdf'
    },
    topSkill() {
      return this.skills.reduce((max, skill) => 
        skill.level > max.level ? skill : max, this.skills[0]
      )
    },
    averageLevel() {
      const total = this.skills.reduce((sum, skill) => sum + skill.level, 0)
      return Math.round(total / this.skills.length)
    }
  },
  methods: {
    openCVModal() {
      this.showModal = true
      this.pdfLoading = true
      document.body.style.overflow = 'hidden'
    },
    closeModal() {
      this.showModal = false
      document.body.style.overflow = ''
      this.pdfLoading = true
    },
    openPDFInBrowser() {
      window.open(this.cvPdfUrl, '_blank')
    }
  }
}
</script>

<style scoped>
.profile-section {
  padding: 100px 0;
  background: #0a192f;
  position: relative;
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

.profile-content {
  display: grid;
  grid-template-columns: 1.5fr 1fr;
  gap: 2rem;
  margin-bottom: 4rem;
}

.profile-card,
.experience-card {
  background: #112240;
  border-radius: 8px;
  padding: 2rem;
  box-shadow: 0 10px 30px -15px rgba(2, 12, 27, 0.7);
  transition: transform 0.3s;
}

.profile-card:hover,
.experience-card:hover {
  transform: translateY(-5px);
}

.card-header {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1.5rem;
  padding-bottom: 1rem;
  border-bottom: 1px solid rgba(100, 255, 218, 0.2);
}

.card-icon {
  font-size: 2rem;
  color: #64ffda;
}

.card-header h3 {
  font-size: 1.1rem;
  font-weight: 500;
  color: #ccd6f6;
}

.card-body h4 {
  color: #64ffda;
  font-size: 0.9rem;
  margin-bottom: 1rem;
  letter-spacing: 1px;
}

.card-body p {
  color: #8892b0;
  line-height: 1.8;
}

.cv-button-wrapper {
  margin-top: 1.5rem;
  text-align: center;
}

.cv-profile-btn {
  background: linear-gradient(135deg, rgba(100, 255, 218, 0.15), rgba(100, 255, 218, 0.05));
  border: 1.5px solid #64ffda;
  color: #64ffda;
  padding: 12px 28px;
  font-size: 0.9rem;
  font-weight: 500;
  border-radius: 40px;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  gap: 12px;
  transition: all 0.3s ease;
  backdrop-filter: blur(4px);
  font-family: inherit;
}

.cv-profile-btn:hover {
  background: #64ffda;
  color: #0a192f;
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(100, 255, 218, 0.3);
}

.cv-profile-btn .btn-icon {
  font-size: 1.2rem;
}

.cv-profile-btn .btn-arrow {
  transition: transform 0.3s ease;
}

.cv-profile-btn:hover .btn-arrow {
  transform: translateX(5px);
}

.experience-item {
  display: flex;
  gap: 1rem;
  padding: 1rem 0;
  border-bottom: 1px solid rgba(100, 255, 218, 0.1);
}

.experience-item:last-child {
  border-bottom: none;
}

.exp-icon {
  font-size: 1.5rem;
  color: #64ffda;
}

.exp-content h4 {
  color: #ccd6f6;
  font-size: 1rem;
  margin-bottom: 0.25rem;
}

.exp-content p {
  color: #8892b0;
  font-size: 0.85rem;
  margin-bottom: 0.25rem;
}

.exp-date {
  font-size: 0.75rem;
  color: #64ffda;
}

/* SKILLS SECTION - DIPERBARUI */
.skills-section {
  background: #112240;
  border-radius: 8px;
  padding: 2.5rem;
}

.skills-header {
  margin-bottom: 2rem;
  text-align: center;
}

.skills-title {
  font-size: 1.3rem;
  letter-spacing: 1px;
  color: #64ffda;
  margin-bottom: 0.5rem;
}

.skills-subtitle {
  color: #8892b0;
  font-size: 0.85rem;
}

.skills-grid {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.skill-item {
  background: rgba(10, 25, 47, 0.5);
  border-radius: 12px;
  padding: 1rem 1.25rem;
  transition: all 0.3s ease;
  border: 1px solid rgba(100, 255, 218, 0.1);
}

.skill-item:hover {
  transform: translateX(5px);
  border-color: rgba(100, 255, 218, 0.3);
  background: rgba(100, 255, 218, 0.05);
}

.skill-info {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 0.75rem;
}

.skill-icon {
  font-size: 2rem;
  width: 45px;
  text-align: center;
}

.skill-icon i {
  font-size: 2rem;
}

.skill-name-wrapper {
  flex: 1;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.skill-name {
  font-weight: 600;
  color: #ccd6f6;
  font-size: 1rem;
}

.skill-percentage {
  color: #64ffda;
  font-weight: 600;
  font-size: 0.9rem;
  background: rgba(100, 255, 218, 0.1);
  padding: 2px 8px;
  border-radius: 20px;
}

.skill-bar {
  height: 8px;
  background: #1e3a8a;
  border-radius: 4px;
  overflow: hidden;
  margin-bottom: 0.75rem;
}

.skill-progress {
  height: 100%;
  background: linear-gradient(90deg, #64ffda, #4cd8b6);
  border-radius: 4px;
  position: relative;
  transition: width 1s ease;
}

.progress-glow {
  position: absolute;
  right: 0;
  top: -2px;
  width: 6px;
  height: 12px;
  background: #64ffda;
  border-radius: 2px;
  filter: blur(2px);
}

.skill-description {
  color: #8892b0;
  font-size: 0.75rem;
  line-height: 1.5;
  margin-top: 0.5rem;
}

/* SKILLS SUMMARY */
.skills-summary {
  display: flex;
  justify-content: space-around;
  flex-wrap: wrap;
  gap: 1rem;
  margin-top: 2rem;
  padding-top: 1.5rem;
  border-top: 1px solid rgba(100, 255, 218, 0.2);
}

.summary-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  background: rgba(100, 255, 218, 0.05);
  padding: 0.5rem 1rem;
  border-radius: 30px;
}

.summary-icon {
  font-size: 1rem;
}

.summary-text {
  color: #8892b0;
  font-size: 0.8rem;
}

.summary-text strong {
  color: #64ffda;
}

/* MODAL STYLES */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(10, 25, 47, 0.98);
  backdrop-filter: blur(12px);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
  animation: fadeIn 0.2s ease;
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

.modal-container {
  background: linear-gradient(135deg, #112240 0%, #0a192f 100%);
  border: 1px solid rgba(100, 255, 218, 0.3);
  border-radius: 20px;
  width: 90%;
  max-width: 950px;
  max-height: 85vh;
  display: flex;
  flex-direction: column;
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
  animation: slideUp 0.3s ease;
}

@keyframes slideUp {
  from {
    transform: translateY(30px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 24px;
  border-bottom: 1px solid rgba(100, 255, 218, 0.2);
}

.modal-title-wrapper {
  display: flex;
  align-items: center;
  gap: 12px;
}

.modal-icon {
  font-size: 28px;
}

.modal-header h2 {
  font-family: inherit;
  font-size: 1.6rem;
  font-weight: 600;
  color: #64ffda;
  margin: 0;
}

.modal-close {
  background: transparent;
  border: none;
  color: #ccd6f6;
  font-size: 32px;
  cursor: pointer;
  transition: all 0.2s;
  line-height: 1;
  padding: 0;
  width: 36px;
  height: 36px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
}

.modal-close:hover {
  background: rgba(100, 255, 218, 0.2);
  color: #64ffda;
}

.modal-body {
  padding: 24px;
  overflow-y: auto;
  flex: 1;
}

.cv-actions {
  display: flex;
  gap: 16px;
  justify-content: center;
  margin-bottom: 24px;
  flex-wrap: wrap;
}

.cv-open-btn, .cv-download-btn {
  padding: 10px 28px;
  font-family: inherit;
  font-size: 0.9rem;
  font-weight: 500;
  border-radius: 40px;
  cursor: pointer;
  transition: all 0.3s;
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  gap: 10px;
}

.cv-open-btn {
  background: #64ffda;
  border: none;
  color: #0a192f;
}

.cv-open-btn:hover {
  background: #4cd8b6;
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(100, 255, 218, 0.4);
}

.cv-download-btn {
  background: transparent;
  border: 1.5px solid #64ffda;
  color: #64ffda;
}

.cv-download-btn:hover {
  background: rgba(100, 255, 218, 0.1);
  transform: translateY(-2px);
}

.pdf-preview {
  margin-top: 16px;
  border-radius: 12px;
  overflow: hidden;
  background: #0a192f;
  min-height: 450px;
  position: relative;
}

.pdf-loading {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  background: #0a192f;
  gap: 16px;
  z-index: 2;
}

.spinner {
  width: 40px;
  height: 40px;
  border: 3px solid rgba(100, 255, 218, 0.2);
  border-top: 3px solid #64ffda;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.pdf-loading p {
  color: #8892b0;
  font-size: 0.9rem;
}

.pdf-iframe {
  width: 100%;
  height: 550px;
  border: none;
  border-radius: 8px;
}

.modal-note {
  font-family: inherit;
  font-size: 0.75rem;
  color: #5a6e8a;
  text-align: center;
  margin-top: 16px;
}

/* Responsive */
@media (max-width: 768px) {
  .profile-content {
    grid-template-columns: 1fr;
  }
  
  .skills-summary {
    flex-direction: column;
    align-items: center;
  }
  
  .modal-container {
    width: 95%;
    max-height: 90vh;
  }
  
  .pdf-iframe {
    height: 350px;
  }
  
  .modal-header h2 {
    font-size: 1.3rem;
  }
}

@media (max-width: 480px) {
  .cv-actions {
    flex-direction: column;
    align-items: center;
  }
  
  .cv-open-btn, .cv-download-btn {
    width: 100%;
    justify-content: center;
  }
  
  .pdf-iframe {
    height: 280px;
  }
  
  .skill-info {
    flex-wrap: wrap;
  }
  
  .skill-name-wrapper {
    flex: 1;
    min-width: 150px;
  }
}
</style>