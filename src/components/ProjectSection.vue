<template>
  <section id="project" class="project-section">
    <div class="container">
      <div class="section-header fade-in-up">
        <span class="section-tag">PROJECT</span>
        <h2 class="section-title">My Portfolio</h2>
        <p class="section-subtitle">Some of my recent work and personal projects</p>
      </div>
      
      <div class="project-grid">
        <div class="project-card slide-in-left" v-for="(project, index) in projects" :key="index" :style="{ animationDelay: index * 0.1 + 's' }">
          <div class="project-image">
            <img :src="project.image" :alt="project.title" class="project-img" @error="handleImageError(project)" />
            <div class="image-overlay">
              <span class="project-emoji">{{ project.emoji }}</span>
            </div>
          </div>
          <div class="project-info">
            <span class="project-category">{{ project.category }}</span>
            <h3>{{ project.title }}</h3>
            <p>{{ project.description }}</p>
            <div class="project-tech">
              <span v-for="tech in project.tech" :key="tech" class="tech-tag">{{ tech }}</span>
            </div>
            <div class="project-links">
              <a href="#" class="project-link" @click.prevent="openProjectLink(project.link)">
                View Project <span class="arrow">→</span>
              </a>
            </div>
          </div>
        </div>
      </div>
      
      <!-- Portfolio Stats -->
      <div class="portfolio-stats fade-in-up">
        <div class="stat-card">
          <span class="stat-icon">📁</span>
          <h4>10+</h4>
          <p>Projects Completed</p>
        </div>
        <div class="stat-card">
          <span class="stat-icon">👥</span>
          <h4>5+</h4>
          <p>Team Projects</p>
        </div>
        <div class="stat-card">
          <span class="stat-icon">🏆</span>
          <h4>3+</h4>
          <p>Awards</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'ProjectSection',
  data() {
    return {
      projects: [
        {
          emoji: '🛒',
          category: 'Web Development',
          title: 'E-Commerce Platform',
          description: 'Full-stack e-commerce solution with payment integration and admin dashboard.',
          tech: ['Vue.js', 'Node.js', 'MongoDB'],
          image: 'https://images.unsplash.com/photo-1557821552-17105176677c?w=600&h=400&fit=crop',
          link: '#'
        },
        {
          emoji: '🛵',
          category: 'Logistics',
          title: 'Shopee Food Driver',
          description: 'Receive orders through the app, purchase or pick up food from merchants, and deliver it to customers safely and on time.',
          tech: ['Mobile App', 'GPS Navigation', 'Real-time Tracking'],
          image: 'https://cdn.antaranews.com/cache/1200x800/2024/04/08/32DC82EE-CA2D-490F-ABCE-3CE7A2961D5E.jpeg.webp',
          link: '#'
        },
        {
          emoji: '🤖',
          category: 'AI/ML',
          title: 'Predictive Analytics Model',
          description: 'SHAP Local Explanations for Robustness Analysis of Clinical Data Uncertainty in Random Forest and XGBoost Prediction Models for Cardiovascular Disease',
          tech: ['Python', 'Scikit-learn', 'TensorFlow'],
          image: 'https://images.unsplash.com/photo-1551288049-bebda4e38f71?w=600&h=400&fit=crop',
          link: '#'
        },
        {
          emoji: '📱',
          category: 'Mobile App',
          title: 'UKT Classification App',
          description: 'This is my final project with my friends, in which we developed an automatic classification application for UKT.',
          tech: ['Flutter', 'Firebase', 'REST API'],
          image: 'https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?w=600&h=400&fit=crop',
          link: '#'
        }
      ]
    }
  },
  methods: {
    handleImageError(project) {
      // Fallback ke gambar placeholder jika gambar gagal dimuat
      const fallbackImages = {
        'Shopee Food Driver': 'https://placehold.co/600x400/112240/64ffda?text=Shopee+Food+Driver',
        'E-Commerce Platform': 'https://placehold.co/600x400/112240/64ffda?text=E-Commerce+Platform',
        'Predictive Analytics Model': 'https://placehold.co/600x400/112240/64ffda?text=Predictive+Analytics',
        'UKT Classification App': 'https://placehold.co/600x400/112240/64ffda?text=UKT+App'
      }
      project.image = fallbackImages[project.title] || 'https://placehold.co/600x400/112240/64ffda?text=Project'
    },
    openProjectLink(link) {
      if (link && link !== '#') {
        window.open(link, '_blank')
      } else {
        alert('Project link coming soon! 🚀')
      }
    }
  }
}
</script>

<style scoped>
.project-section {
  padding: 100px 0;
  background: #0a192f;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

.section-header {
  text-align: center;
  margin-bottom: 4rem;
}

.section-tag {
  color: #64ffda;
  font-size: 0.9rem;
  letter-spacing: 4px;
  font-weight: 600;
}

.section-title {
  font-size: 2.5rem;
  font-weight: 700;
  margin-top: 0.5rem;
  color: #ccd6f6;
}

.section-subtitle {
  color: #8892b0;
  margin-top: 0.5rem;
  font-size: 0.9rem;
}

.project-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 2rem;
  margin-bottom: 4rem;
}

.project-card {
  background: #112240;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 10px 30px -15px rgba(2, 12, 27, 0.7);
  transition: all 0.3s ease;
  animation: fadeInUp 0.6s ease forwards;
  opacity: 0;
  border: 1px solid rgba(100, 255, 218, 0.1);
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

.project-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 20px 30px -15px rgba(2, 12, 27, 0.9);
  border-color: rgba(100, 255, 218, 0.3);
}

.project-image {
  position: relative;
  height: 220px;
  overflow: hidden;
  background: linear-gradient(135deg, #1a365d, #0a192f);
}

.project-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.5s ease;
}

.project-card:hover .project-img {
  transform: scale(1.05);
}

.image-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, rgba(100, 255, 218, 0.2), rgba(10, 25, 47, 0.8));
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.project-card:hover .image-overlay {
  opacity: 1;
}

.project-emoji {
  font-size: 3rem;
  background: rgba(10, 25, 47, 0.8);
  padding: 1rem;
  border-radius: 50%;
  backdrop-filter: blur(4px);
}

.project-info {
  padding: 1.5rem;
}

.project-category {
  font-size: 0.75rem;
  color: #64ffda;
  letter-spacing: 2px;
  text-transform: uppercase;
  font-weight: 500;
}

.project-info h3 {
  font-size: 1.25rem;
  margin: 0.5rem 0;
  font-weight: 600;
  color: #ccd6f6;
}

.project-info p {
  color: #8892b0;
  font-size: 0.85rem;
  margin-bottom: 1rem;
  line-height: 1.6;
}

.project-tech {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-bottom: 1.25rem;
}

.tech-tag {
  background: rgba(100, 255, 218, 0.1);
  color: #64ffda;
  padding: 0.25rem 0.75rem;
  border-radius: 20px;
  font-size: 0.7rem;
  font-weight: 500;
  letter-spacing: 0.3px;
}

.project-links {
  border-top: 1px solid rgba(100, 255, 218, 0.1);
  padding-top: 1rem;
}

.project-link {
  color: #64ffda;
  text-decoration: none;
  font-weight: 500;
  font-size: 0.85rem;
  transition: all 0.3s;
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  cursor: pointer;
}

.project-link .arrow {
  transition: transform 0.3s ease;
}

.project-link:hover {
  color: #4cd8b6;
}

.project-link:hover .arrow {
  transform: translateX(5px);
}

/* Portfolio Stats */
.portfolio-stats {
  display: flex;
  justify-content: center;
  gap: 2rem;
  margin-top: 2rem;
  flex-wrap: wrap;
}

.stat-card {
  text-align: center;
  padding: 1.5rem 2.5rem;
  background: #112240;
  border-radius: 16px;
  box-shadow: 0 10px 30px -15px rgba(2, 12, 27, 0.7);
  transition: all 0.3s;
  border: 1px solid rgba(100, 255, 218, 0.1);
  min-width: 150px;
}

.stat-card:hover {
  transform: translateY(-5px);
  border-color: rgba(100, 255, 218, 0.3);
}

.stat-icon {
  font-size: 2rem;
  margin-bottom: 0.5rem;
  display: block;
}

.stat-card h4 {
  font-size: 1.75rem;
  font-weight: 700;
  color: #64ffda;
  margin: 0.5rem 0;
}

.stat-card p {
  color: #8892b0;
  font-size: 0.8rem;
}

/* Animations */
.slide-in-left {
  animation: slideInLeft 0.6s ease forwards;
  opacity: 0;
}

@keyframes slideInLeft {
  from {
    opacity: 0;
    transform: translateX(-30px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

.fade-in-up {
  animation: fadeInUp 0.6s ease forwards;
}

/* Responsive */
@media (max-width: 992px) {
  .project-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 1.5rem;
  }
}

@media (max-width: 768px) {
  .project-grid {
    grid-template-columns: 1fr;
  }
  
  .portfolio-stats {
    flex-direction: column;
    align-items: center;
    gap: 1rem;
  }
  
  .stat-card {
    padding: 1rem 2rem;
    width: 100%;
    max-width: 250px;
  }
  
  .section-title {
    font-size: 2rem;
  }
  
  .project-image {
    height: 180px;
  }
}

@media (max-width: 480px) {
  .project-section {
    padding: 60px 0;
  }
  
  .project-info h3 {
    font-size: 1.1rem;
  }
  
  .project-info p {
    font-size: 0.8rem;
  }
  
  .tech-tag {
    font-size: 0.65rem;
  }
}
</style>