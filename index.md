---
layout: default
---

<section class="home-intro">
  <h1>Lokesh<br><em>Undergraduate Student of Mathematics & Computer Science.</em></h1>
  <p class="tagline">
    Final-year undergraduate in Mathematics and Computer Science at BITS Pilani, Hyderabad.
    Interested in algebraic complexity, randomness, abstract algebra and combinatorics.
  </p>
</section>

<section class="home-section">
  <h2>Now</h2>
  <p>
    Wrapping up my dual degree (M.Sc. Mathematics & B.E. CS) at BITS Pilani.
    Currently pursuing my year-long thesis at IMSc Chennai on algebraic methods in computational complexity.
  </p>
</section>


</section>

<section class="home-section">
  <h2>Recent Writing</h2>

  <div class="blog-list">
    {% for post in site.posts limit:4 %}
    <div class="recent-post">
      <span class="recent-post-date">{{ post.date | date: "%b %d, %Y" }}</span>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    </div>
    {% else %}
    <p style="color: var(--gray-mid); font-size: 0.9rem;">No posts yet. Coming soon.</p>
    {% endfor %}
  </div>

  <a class="view-all" href="{{ '/blog' | relative_url }}">all writing →</a>
</section>
