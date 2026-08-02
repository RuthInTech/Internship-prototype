<template>
  <section class="feature-strip">
    <div class="container">
      <div class="features-wrapper">
        <div class="features-grid">
          
          <div class="feature-card">
            <div class="feature-icon">
              <!-- Wheat/Leaf Icon -->
              <svg viewBox="0 0 24 24" width="36" height="36" fill="none" stroke="currentColor" stroke-width="1.5">
                <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>
              </svg>
            </div>
            <div class="feature-info">
              <h3 class="feature-title">Organic Ingredient</h3>
              <p class="feature-desc">We use high quality, locally sourced and organic ingredient</p>
            </div>
          </div>

          <div class="feature-card">
            <div class="feature-icon">
              <!-- Truck Icon -->
              <svg viewBox="0 0 24 24" width="36" height="36" fill="none" stroke="currentColor" stroke-width="1.5">
                <rect x="1" y="3" width="15" height="13"/>
                <polygon points="16 8 20 8 23 11 23 16 16 16 16 8"/>
                <circle cx="5.5" cy="18.5" r="2.5"/>
                <circle cx="18.5" cy="18.5" r="2.5"/>
              </svg>
            </div>
            <div class="feature-info">
              <h3 class="feature-title">Fast Delivery</h3>
              <p class="feature-desc">Freshly baked goods delivered right to your door</p>
            </div>
          </div>

          <div class="feature-card">
            <div class="feature-icon">
              <!-- Chef Hat Icon -->
              <svg viewBox="0 0 24 24" width="36" height="36" fill="none" stroke="currentColor" stroke-width="1.5">
                <path d="M6 13.87A4 4 0 0 1 7.41 6a5.11 5.11 0 0 1 1.05-1.54 5 5 0 0 1 7.08 0A5.11 5.11 0 0 1 16.59 6 4 4 0 0 1 18 13.87V22H6z"/>
              </svg>
            </div>
            <div class="feature-info">
              <h3 class="feature-title">Made by Hand</h3>
              <p class="feature-desc">Our bakers craft everything with love and care</p>
            </div>
          </div>

        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.feature-strip {
  padding: 40px 0;
}

.features-wrapper {
  background: #dacfc6;
  border-radius: 12px;
  padding: 30px;
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.feature-card {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 10px;
}

.feature-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  color: #4b382a;
}

.feature-info {
  display: flex;
  flex-direction: column;
}

.feature-title {
  font-size: 16px;
  font-weight: 700;
  color: #33261d;
  margin-bottom: 4px;
}

.feature-desc {
  font-size: 13px;
  color: #4b382a;
  line-height: 1.4;
}

@media (max-width: 768px) {
  .features-grid {
    grid-template-columns: 1fr;
  }
}
</style>
