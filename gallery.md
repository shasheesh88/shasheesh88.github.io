---
layout: single
title: "Gallery"
permalink: /gallery/
author_profile: false
---

<!-- ════════════════════════════════
     PHOTO GALLERY
     ════════════════════════════════ -->
<div class="gallery-grid">

  <div class="gallery-item">
    <img src="{{ '/images/kalam_sir.jpeg' | relative_url }}" alt="A.P.J. Abdul Kalam" loading="lazy" decoding="async" width="853" height="1280">
    <p>Inspiration through humility, knowledge, and dedication to learning.</p>
  </div>

  <div class="gallery-item">
    <img src="{{ '/images/lincoln.jpeg' | relative_url }}" alt="Abraham Lincoln" loading="lazy" decoding="async" width="853" height="1280">
    <p>Leadership rooted in integrity, resilience, and moral courage.</p>
  </div>

  <div class="gallery-item">
    <img src="{{ '/images/ammamma.jpeg' | relative_url }}" alt="Ammamma" loading="lazy" decoding="async" width="853" height="1280">
    <p>A reminder that strength, sacrifice, and wisdom often begin at home.</p>
  </div>

  <div class="gallery-item">
    <img src="{{ '/images/mindful.jpeg' | relative_url }}" alt="Mindfulness Reminder" loading="lazy" decoding="async" width="853" height="1280">
    <p>Stay present. Focus on what can be controlled. Think clearly.</p>
  </div>

  <div class="gallery-item">
    <img src="{{ '/images/shashi_independence_day.jpg' | relative_url }}" alt="Independence Day" loading="lazy" decoding="async" width="738" height="1600">
    <p>Standing proud on Independence Day — a moment of patriotism, unity, and remembrance of those who gave us freedom.</p>
  </div>

  <div class="gallery-item">
    <img src="{{ '/images/volleyball_team_2022.jpg' | relative_url }}" alt="Volleyball Team 2022" loading="lazy" decoding="async" width="1280" height="960">
    <p>On the court with the crew — friendships built through sweat, teamwork, and the love of the game. 🏐</p>
  </div>

</div>

<!-- ════════════════════════════════
     VIDEO GALLERY
     ════════════════════════════════ -->
<div class="video-section">
  <h2>📽️ Videos</h2>
  <div class="video-grid">

    <!-- 1. Childhood Animation -->
    <div class="video-card">
      <video id="vid-childhood" preload="none" poster="{{ '/images/poster_childhood.jpg' | relative_url }}" playsinline>
        <source src="{{ '/images/childhood.mp4' | relative_url }}" type="video/mp4">
        Your browser does not support HTML5 video.
      </video>
      <div class="video-info">
        <span class="badge badge-animation">🎨 Animation</span>
        <h3>🌾 Childhood — An Andhra Story</h3>
        <p>A nostalgic animated journey through the little joys of growing up in Andhra Pradesh —
           summer mangoes, clay games, school bells, and the warmth of a simpler time.</p>
      </div>
      <div class="video-controls">
        <button class="btn-play-pause" id="btn-childhood"
                onclick="togglePlay('vid-childhood','btn-childhood')">▶ Play</button>
        <button class="btn-stop" id="stop-childhood"
                onclick="stopVid('vid-childhood','btn-childhood')" disabled>⏹ Stop</button>
      </div>
      <div class="copyright-notice">
        <span class="label">© Copyright:</span> Original animated content. All rights reserved.
        Unauthorised reproduction or distribution is prohibited.
      </div>
    </div>

    <!-- 2. Honey Documentary -->
    <div class="video-card">
      <video id="vid-honey" preload="none" poster="{{ '/images/poster_honey.jpg' | relative_url }}" playsinline>
        <source src="{{ '/images/honey.mp4' | relative_url }}" type="video/mp4">
        Your browser does not support HTML5 video.
      </video>
      <div class="video-info">
        <span class="badge badge-documentary">🎥 Documentary</span>
        <h3>🍯 Honey — Nature's Gold</h3>
        <p>Watch bees craft one of nature's most incredible creations — a glimpse into
           the fascinating world of honey-making.</p>
      </div>
      <div class="video-controls">
        <button class="btn-play-pause" id="btn-honey"
                onclick="togglePlay('vid-honey','btn-honey')">▶ Play</button>
        <button class="btn-stop" id="stop-honey"
                onclick="stopVid('vid-honey','btn-honey')" disabled>⏹ Stop</button>
      </div>
      <div class="copyright-notice">
        <span class="label">⚠ Copyright Notice:</span> Documentary excerpt. All rights belong to
        the respective production house and distributors. Shared for personal,
        non-commercial viewing only.
      </div>
    </div>

    <!-- 3. Otters Documentary -->
    <div class="video-card">
      <video id="vid-otters" preload="none" poster="{{ '/images/poster_otters.jpg' | relative_url }}" playsinline>
        <source src="{{ '/images/otters.mp4' | relative_url }}" type="video/mp4">
        Your browser does not support HTML5 video.
      </video>
      <div class="video-info">
        <span class="badge badge-documentary">🎥 Documentary</span>
        <h3>🦦 Otters — Life by the Water</h3>
        <p>Otters at play and at peace — a delightful look at one of nature's most
           charming creatures living their best lives.</p>
      </div>
      <div class="video-controls">
        <button class="btn-play-pause" id="btn-otters"
                onclick="togglePlay('vid-otters','btn-otters')">▶ Play</button>
        <button class="btn-stop" id="stop-otters"
                onclick="stopVid('vid-otters','btn-otters')" disabled>⏹ Stop</button>
      </div>
      <div class="copyright-notice">
        <span class="label">⚠ Copyright Notice:</span> Documentary excerpt. All rights belong to
        the respective production house and distributors. Shared for personal,
        non-commercial viewing only.
      </div>
    </div>

    <!-- 4. Shashi Badminton — Civil -->
    <div class="video-card">
      <video id="vid-shashi-civi" preload="none" poster="{{ '/images/poster_shashi_civi.jpg' | relative_url }}" playsinline>
        <source src="{{ '/images/VID-20240107-WA0064.mp4' | relative_url }}" type="video/mp4">
        Your browser does not support HTML5 video.
      </video>
      <div class="video-info">
        <span class="badge badge-my-video">🏸 My Video</span>
        <h3>Shashi on Court — Civil</h3>
        <p>Smashes, drops, and rallies — a personal badminton session captured on camera.</p>
      </div>
      <div class="video-controls">
        <button class="btn-play-pause" id="btn-shashi-civi"
                onclick="togglePlay('vid-shashi-civi','btn-shashi-civi')">▶ Play</button>
        <button class="btn-stop" id="stop-shashi-civi"
                onclick="stopVid('vid-shashi-civi','btn-shashi-civi')" disabled>⏹ Stop</button>
      </div>
      <div class="copyright-notice">
        <span class="label">© Copyright:</span> Original content created and owned by Shashi.
        All rights reserved. Unauthorised reproduction or distribution is prohibited.
      </div>
    </div>

    <!-- 5. Shashi Badminton — Bat -->
    <div class="video-card">
      <video id="vid-shashi-bat" preload="none" poster="{{ '/images/poster_shashi_bat.jpg' | relative_url }}" playsinline>
        <source src="{{ '/images/shashi_bat.mp4' | relative_url }}" type="video/mp4">
        Your browser does not support HTML5 video.
      </video>
      <div class="video-info">
        <span class="badge badge-my-video">🏸 My Video</span>
        <h3>Shashi on Court — Bat Cam</h3>
        <p>Another angle, more action — Shashi brings the energy to every rally
           on the badminton court.</p>
      </div>
      <div class="video-controls">
        <button class="btn-play-pause" id="btn-shashi-bat"
                onclick="togglePlay('vid-shashi-bat','btn-shashi-bat')">▶ Play</button>
        <button class="btn-stop" id="stop-shashi-bat"
                onclick="stopVid('vid-shashi-bat','btn-shashi-bat')" disabled>⏹ Stop</button>
      </div>
      <div class="copyright-notice">
        <span class="label">© Copyright:</span> Original content created and owned by Shashi.
        All rights reserved. Unauthorised reproduction or distribution is prohibited.
      </div>
    </div>

  </div>
</div>

<script>
function togglePlay(vidId, btnId) {
  const v       = document.getElementById(vidId);
  const btn     = document.getElementById(btnId);
  const stopBtn = document.getElementById(btnId.replace('btn-', 'stop-'));

  if (v.paused) {
    // Pause every other video first
    document.querySelectorAll('video').forEach(other => {
      if (other.id !== vidId && !other.paused) {
        other.pause();
        const otherBtnId  = 'btn-'  + other.id.replace('vid-', '');
        const otherStopId = 'stop-' + other.id.replace('vid-', '');
        const otherBtn    = document.getElementById(otherBtnId);
        const otherStop   = document.getElementById(otherStopId);
        if (otherBtn)  { otherBtn.textContent = '▶ Play'; otherBtn.classList.remove('playing'); }
        if (otherStop) { otherStop.disabled = true; }
      }
    });

    v.play();
    btn.textContent = '⏸ Pause';
    btn.classList.add('playing');
    if (stopBtn) stopBtn.disabled = false;

  } else {
    v.pause();
    btn.textContent = '▶ Play';
    btn.classList.remove('playing');
  }
}

function stopVid(vidId, btnId) {
  const v       = document.getElementById(vidId);
  const btn     = document.getElementById(btnId);
  const stopBtn = document.getElementById(btnId.replace('btn-', 'stop-'));

  v.pause();
  v.currentTime = 0;
  btn.textContent = '▶ Play';
  btn.classList.remove('playing');
  if (stopBtn) stopBtn.disabled = true;
}

// Auto-reset buttons when a video ends naturally
document.addEventListener('DOMContentLoaded', () => {
  document.querySelectorAll('video').forEach(v => {
    v.addEventListener('ended', () => {
      const btnId   = 'btn-'  + v.id.replace('vid-', '');
      const stopId  = 'stop-' + v.id.replace('vid-', '');
      const btn     = document.getElementById(btnId);
      const stopBtn = document.getElementById(stopId);
      if (btn)     { btn.textContent = '▶ Play'; btn.classList.remove('playing'); }
      if (stopBtn) stopBtn.disabled = true;
    });
  });
});
</script>
