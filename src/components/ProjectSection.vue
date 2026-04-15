<template>
    <section id="project" class="project-section">
      <div class="container">
        <div class="section-header fade-in-up">
          <span class="section-tag">PROJECT</span>
          <h2 class="section-title">My Portfolio</h2>
        </div>
        
        <div class="project-grid">
          <div class="project-card slide-in-left" v-for="(project, index) in projects" :key="index" :style="{ animationDelay: index * 0.1 + 's' }">
            <div class="project-image">
              <span class="project-emoji">{{ project.emoji }}</span>
            </div>
            <div class="project-info">
              <span class="project-category">{{ project.category }}</span>
              <h3>{{ project.title }}</h3>
              <p>{{ project.description }}</p>
              <div class="project-tech">
                <span v-for="tech in project.tech" :key="tech" class="tech-tag">{{ tech }}</span>
              </div>
              <div class="project-links">
                <a href="#" class="project-link">View Project →</a>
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
            tech: ['Vue.js', 'Node.js', 'MongoDB']
          },
          {
            emoji: '📊',
            category: 'Data Analysis',
            title: 'Business Intelligence Dashboard',
            description: 'Interactive dashboard for real-time business metrics and analytics.',
            tech: ['Python', 'Pandas', 'Plotly']
          },
          {
            emoji: '🚚',
            category: 'Logistics',
            title: 'Supply Chain Management System',
            description: 'End-to-end logistics tracking and inventory management solution.',
            tech: ['Java', 'Spring Boot', 'PostgreSQL']
          },
          {
            emoji: '🤖',
            category: 'AI/ML',
            title: 'Predictive Analytics Model',
            description: 'Machine learning model for demand forecasting and trend analysis.',
            tech: ['Python', 'Scikit-learn', 'TensorFlow']
          },
          {
            emoji: '📱',
            category: 'Mobile App',
            title: 'Campus Organization App',
            description: 'Mobile application for managing campus events and activities.',
            tech: ['Flutter', 'Firebase', 'REST API']
          },
          {
            emoji: '🗄️',
            category: 'Database',
            title: 'Enterprise Database System',
            description: 'Optimized database design and management for large-scale applications.',
            tech: ['SQL', 'PostgreSQL', 'Redis']
          }
        ]
      }
    }
  }
  </script>
  
  <style scoped>
  .project-section {
    padding: 100px 0;
    background: var(--primary);
  }
  
  .section-header {
    text-align: center;
    margin-bottom: 4rem;
  }
  
  .section-tag {
    color: var(--accent);
    font-size: 0.9rem;
    letter-spacing: 4px;
    font-weight: 600;
  }
  
  .section-title {
    font-size: 2.5rem;
    font-weight: 700;
    margin-top: 0.5rem;
  }
  
  .project-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 2rem;
    margin-bottom: 4rem;
  }
  
  .project-card {
    background: var(--card-bg);
    border-radius: 20px;
    overflow: hidden;
    box-shadow: var(--shadow);
    transition: all 0.3s;
    animation: fadeInUp 0.6s ease forwards;
    opacity: 0;
  }
  
  .project-card:hover {
    transform: translateY(-10px);
    box-shadow: var(--shadow-hover);
  }
  
  .project-image {
    height: 180px;
    background: var(--gradient-1);
    display: flex;
    align-items: center;
    justify-content: center;
  }
  
  .project-emoji {
    font-size: 4rem;
  }
  
  .project-info {
    padding: 1.5rem;
  }
  
  .project-category {
    font-size: 0.8rem;
    color: var(--accent);
    letter-spacing: 2px;
    text-transform: uppercase;
  }
  
  .project-info h3 {
    font-size: 1.3rem;
    margin: 0.5rem 0;
    font-weight: 600;
  }
  
  .project-info p {
    color: var(--text-gray);
    font-size: 0.9rem;
    margin-bottom: 1rem;
    line-height: 1.6;
  }
  
  .project-tech {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    margin-bottom: 1.5rem;
  }
  
  .tech-tag {
    background: rgba(233, 69, 96, 0.2);
    color: var(--accent);
    padding: 0.25rem 0.75rem;
    border-radius: 20px;
    font-size: 0.75rem;
    font-weight: 500;
  }
  
  .project-links {
    border-top: 1px solid rgba(255, 255, 255, 0.1);
    padding-top: 1rem;
  }
  
  .project-link {
    color: var(--text-light);
    text-decoration: none;
    font-weight: 500;
    transition: color 0.3s;
  }
  
  .project-link:hover {
    color: var(--accent);
  }
  
  /* Portfolio Stats */
  .portfolio-stats {
    display: flex;
    justify-content: center;
    gap: 3rem;
    margin-top: 2rem;
  }
  
  .stat-card {
    text-align: center;
    padding: 2rem 3rem;
    background: var(--card-bg);
    border-radius: 20px;
    box-shadow: var(--shadow);
    transition: transform 0.3s;
  }
  
  .stat-card:hover {
    transform: scale(1.05);
  }
  
  .stat-icon {
    font-size: 2.5rem;
    margin-bottom: 0.5rem;
    display: block;
  }
  
  .stat-card h4 {
    font-size: 2rem;
    font-weight: 700;
    color: var(--accent);
  }
  
  .stat-card p {
    color: var(--text-gray);
    font-size: 0.9rem;
  }
  
  @media (max-width: 992px) {
    .project-grid {
      grid-template-columns: repeat(2, 1fr);
    }
  }
  
  @media (max-width: 768px) {
    .project-grid {
      grid-template-columns: 1fr;
    }
    
    .portfolio-stats {
      flex-direction: column;
      gap: 1rem;
    }
    
    .stat-card {
      padding: 1.5rem;
    }
    
    .section-title {
      font-size: 2rem;
    }
  }
  </style>