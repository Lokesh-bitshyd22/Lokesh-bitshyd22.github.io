---
layout: default
---

<h1 class="page-name">Lokesh Lakshminarayanan</h1>

<div class="intro">
  <div class="intro-text about-body">
    <p>
      I'm a final-year undergraduate pursuing a dual degree in mathematics and computer science.
      My interests sit at the intersection of mathematics and theoretical computer science.
    </p>
    <div class="links">
      <a href="{{ '/assets/Lokesh-CV-Dec31.pdf' | relative_url }}" target="_blank" rel="noopener">CV</a> ·
      <a href="mailto:1901lokesh@gmail.com">Email</a> ·
      <a href="https://github.com/Lokesh-bitshyd22" target="_blank" rel="noopener">GitHub</a> ·
      <a href="https://linkedin.com/in/lokesh2005" target="_blank" rel="noopener">LinkedIn</a>
    </div>
  </div>
  <img src="{{ '/assets/profile.jpg' | relative_url }}" alt="Lokesh Lakshminarayanan" class="profile-pic" />
</div>

<section class="home-section" style="margin-top: 2.5rem; margin-bottom: 0;">
  <h2>Now</h2>
  <p>
    Wrapping up my dual degree (M.Sc. Mathematics & B.E. CS) at BITS Pilani.
    Currently pursuing my year-long thesis at IMSc Chennai on algebraic methods in computational complexity.
  </p>
</section>

<div class="skills-grid">
 <!--  <div class="skill-group">
    <h3>Mathematics</h3>
    <ul>
      <li>Abstract Algebra</li>
      <li>Linear Algebra</li>
      <li>Combinatorics & Graph Theory</li>
      <li>Number Theory</li>
      <li>Topology</li>
      <li>Real Analysis & Measure theory</li>
      <li>Functional Analysis</li>
      <li>Differential Geometry</li>
    </ul>
  </div>
  <div class="skill-group">
    <h3>Theoretical CS</h3>
    <ul>
      <li>Theory of Computation</li>
      <li>Logic in CS</li>
      <li>Discrete Mathematics</li>
      <li>Data structures and Algorithms</li>
      <li>Combinatorial Optimization</li>
      <li>Algebraic Complexity Theory</li>
    </ul>
  </div>
  <div class="skill-group"> -->
    <h3>Currently Exploring</h3>
    <ul>
      <li>Algebraic Complexity</li>
      <li>Proof Complexity</li>
    </ul>
</div>

<section class="home-section" style="margin-top: 3.5rem;">
  <h2>Education</h2>

  <div class="exp-item">
    <div class="exp-date">2026 — now</div>
    <div class="exp-content">
      <h3>Visiting Student (Thesis)</h3>
      <p class="org">The Institute of Mathematical Sciences (IMSc), Chennai</p>
      <p>Year-long thesis on algebraic methods in computational complexity.</p>
    </div>
  </div>

  <div class="exp-item">
    <div class="exp-date">2022 — 2027</div>
    <div class="exp-content">
      <h3>M.Sc. Mathematics & B.E. Computer Science (Dual Degree)</h3>
      <p class="org">BITS Pilani, Hyderabad Campus</p>
    </div>
  </div>
</section>

<section class="home-section">
  <h2>Publications</h2>

  <div class="exp-item">
    <div class="exp-date">2025</div>
    <div class="exp-content">
      <h3>Efficient and Scalable Galerkin Neural Networks for Multiphysics Problems via Domain Decomposition</h3>
      <p class="org">Machine Learning for Computational Science and Engineering</p>
      <p>Joint work with Prof. Gujji Murali Mohan Reddy (BITS Pilani) and Prof. Padmanabhan Seshaiyer (George Mason University). <a href="https://link.springer.com/article/10.1007/s44379-026-00056-0" target="_blank" rel="noopener">Paper ↗</a></p>
    </div>
  </div>
</section>

<section class="home-section">
 <h2>A few fragments of mine <span class="hint">refresh for more</span></h2>
  <div id="fragments">
    {% for f in site.data.fragments limit:4 %}
    <p class="fragment">{{ f.text }}{% if f.note %}<span class="note">{{ f.note }}</span>{% endif %}</p>
    {% endfor %}
  </div>
</section>

<script>
(function () {
  var COUNT = 4;
  var all = {{ site.data.fragments | jsonify }};
  var box = document.getElementById('fragments');
  if (!box || !all || !all.length) return;
  for (var i = all.length - 1; i > 0; i--) {
    var j = Math.floor(Math.random() * (i + 1));
    var t = all[i]; all[i] = all[j]; all[j] = t;
  }
  box.innerHTML = '';
  all.slice(0, COUNT).forEach(function (f) {
    var p = document.createElement('p');
    p.className = 'fragment';
    p.appendChild(document.createTextNode(f.text));
    if (f.note) {
      var n = document.createElement('span');
      n.className = 'note';
      n.textContent = f.note;
      p.appendChild(n);
    }
    box.appendChild(p);
  });
})();
</script>
