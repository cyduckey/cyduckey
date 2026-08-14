<div align="center">

  <!-- SVG Header Banner -->
  <svg viewBox="0 0 850 260" width="100%" xmlns="http://www.w3.org/2000/svg" style="background: linear-gradient(135deg, #2D080A 0%, #4A0E17 50%, #1A0507 100%); border-radius: 16px; border: 1px solid rgba(212, 175, 55, 0.3);">
    <defs>
      <!-- Gold Gradient -->
      <linearGradient id="goldGrad" x1="0%" y1="0%" x2="100%" y2="100%">
        <stop offset="0%" stop-color="#F7E7CE"/>
        <stop offset="50%" stop-color="#D4AF37"/>
        <stop offset="100%" stop-color="#AA7C11"/>
      </linearGradient>
      
      <!-- Claymorphic Drop Shadow -->
      <filter id="clayShadow" x="-20%" y="-20%" width="140%" height="140%">
        <feDropShadow dx="0" dy="8" stdDeviation="6" flood-color="#000000" flood-opacity="0.6"/>
        <feDropShadow dx="-3" dy="-3" stdDeviation="4" flood-color="#F7E7CE" flood-opacity="0.15"/>
      </filter>

      <!-- Glassmorphic Glow -->
      <filter id="glassGlow">
        <feGaussianBlur stdDeviation="3" result="coloredBlur"/>
        <feMerge>
          <feMergeNode in="coloredBlur"/>
          <feMergeNode in="SourceGraphic"/>
        </feMerge>
      </filter>
    </defs>

    <!-- Background Art Elements (Canvas / Paint Stroke Vectors) -->
    <path d="M -50 180 Q 200 40 450 220 T 900 80" fill="none" stroke="url(#goldGrad)" stroke-width="1.5" opacity="0.25" />
    <path d="M 0 60 Q 300 240 600 20 T 900 180" fill="none" stroke="#4A0E17" stroke-width="4" opacity="0.4" />

    <!-- Claymorphic Logo Badge (InventZa Z Monogram) -->
    <g transform="translate(70, 70)" filter="url(#clayShadow)">
      <rect x="0" y="0" width="120" height="120" rx="28" fill="#3D0A11" stroke="url(#goldGrad)" stroke-width="2"/>
      <!-- Monogram Z / Gear Cutout -->
      <path d="M 30 35 L 90 35 L 42 85 L 90 85" fill="none" stroke="url(#goldGrad)" stroke-width="12" stroke-linecap="round" stroke-linejoin="round"/>
      <circle cx="85" cy="35" r="5" fill="#F7E7CE" filter="url(#glassGlow)"/>
    </g>

    <!-- Header Text Content -->
    <text x="220" y="105" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif" font-weight="800" font-size="42" fill="url(#goldGrad)" filter="url(#glassGlow)">
      InventZa
    </text>
    
    <text x="220" y="140" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif" font-weight="500" font-size="20" fill="#F7E7CE" opacity="0.9">
      Founder & CEO • Open Source Engineer • Former Artist
    </text>

    <!-- Pill Badges inside SVG -->
    <g transform="translate(220, 165)">
      <!-- Rust Pill -->
      <rect x="0" y="0" width="90" height="28" rx="14" fill="#5C121C" stroke="url(#goldGrad)" stroke-width="0.8"/>
      <text x="45" y="18" font-family="sans-serif" font-size="12" font-weight="bold" fill="#F7E7CE" text-anchor="middle">RUST</text>
      
      <!-- Node.js Pill -->
      <rect x="100" y="0" width="100" height="28" rx="14" fill="#5C121C" stroke="url(#goldGrad)" stroke-width="0.8"/>
      <text x="150" y="18" font-family="sans-serif" font-size="12" font-weight="bold" fill="#F7E7CE" text-anchor="middle">NODE.JS</text>

      <!-- Language Creator Pill -->
      <rect x="210" y="0" width="160" height="28" rx="14" fill="#5C121C" stroke="url(#goldGrad)" stroke-width="0.8"/>
      <text x="290" y="18" font-family="sans-serif" font-size="12" font-weight="bold" fill="#F7E7CE" text-anchor="middle">PL DEV & COMPILERS</text>
    </g>
  </svg>

  <br/><br/>

  <!-- Tagline Badge Row -->
  <a href="https://github.com/your-username">
    <img src="https://img.shields.io/badge/FOUNDER-InventZa-4A0E17?style=for-the-badge&labelColor=1A0507&color=D4AF37" alt="Founder" />
  </a>
  <a href="https://github.com/your-username">
    <img src="https://img.shields.io/badge/EXPERIMENTS-1000%2B%20Errors%20Embraced-4A0E17?style=for-the-badge&labelColor=1A0507&color=F7E7CE" alt="Errors" />
  </a>
  <a href="https://github.com/your-username">
    <img src="https://img.shields.io/badge/FOCUS-Rust%20%7C%20Node.js%20%7C%20Audio-4A0E17?style=for-the-badge&labelColor=1A0507&color=D4AF37" alt="Focus" />
  </a>

</div>

---

### 🎨 About Me

```rust
pub struct Developer {
    name: &'static str,
    role: &'static str,
    company: &'static str,
    background: &'static str,
    current_focus: Vec<&'static str>,
    philosophy: &'static str,
}

fn get_profile() -> Developer {
    Developer {
        name: "Founder & Creator",
        role: "Chief Executive Officer & Lead Systems Architect",
        company: "InventZa",
        background: "Fine Art Painting & Aesthetic Engineering",
        current_focus: vec![
            "Building an independent interpreted programming language in Rust",
            "Scaling Node.js microservices & event-driven architecture",
            "Crafting tactical developer tools & mechanical audio engines",
        ],
        philosophy: "I love doing radical experiments—even if it costs 1,000+ compiler errors along the way.",
    }
}
