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
        <h3 class="skills-title">TECHNICAL SKILLS</h3>
        <div class="skills-grid">
          <div class="skill-item" v-for="skill in skills" :key="skill.name">
            <div class="skill-icon">
              <i :class="skill.icon + ' colored'"></i>
            </div>
            <span>{{ skill.name }}</span>
            <div class="skill-bar">
              <div class="skill-progress" :style="{ width: skill.level + '%' }"></div>
            </div>
          </div>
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
      skills: [
        { icon: 'devicon-python-plain', name: 'Python', level: 90 },
        { icon: 'devicon-java-plain', name: 'Java', level: 85 },
        { icon: 'devicon-cplusplus-plain', name: 'C++', level: 80 },
        { icon: 'devicon-html5-plain', name: 'Web Dev', level: 88 },
        { icon: 'devicon-mysql-plain', name: 'Database', level: 85 },
        { icon: 'devicon-vscode-plain', name: 'VS Code', level: 95 }
      ]
    }
  }
}
</script>

<style scoped>
.profile-section {
  padding: 100px 0;
  background: #0a192f;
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

.skills-section {
  background: #112240;
  border-radius: 8px;
  padding: 2.5rem;
}

.skills-title {
  font-size: 1.1rem;
  letter-spacing: 1px;
  margin-bottom: 2rem;
  color: #64ffda;
}

.skills-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2rem;
}

.skill-item {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.skill-icon {
  font-size: 2.5rem;
  margin-bottom: 0.5rem;
  color: #64ffda;
}

.skill-icon i {
  font-size: 2.5rem;
}

.skill-item span {
  font-weight: 500;
  margin-bottom: 0.5rem;
  color: #ccd6f6;
}

.skill-bar {
  height: 6px;
  background: #1e3a8a;
  border-radius: 3px;
  overflow: hidden;
}

.skill-progress {
  height: 100%;
  background: #64ffda;
  border-radius: 3px;
}

@media (max-width: 768px) {
  .profile-content {
    grid-template-columns: 1fr;
  }
  
  .skills-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 480px) {
  .skills-grid {
    grid-template-columns: 1fr;
  }
}
</style>