---
title: Prisoner Rights
layout: base
permalink: /prisoner-rights/
homepage: TRUE
position: 4
summary: New Mexico prisons housed many Chicanx people in the 1970s and 80s. Dwight Duran made a huge difference for all subsequent inmates. The image shown to the left is a picture of the barracks after the 1980 prison riot in Santa Fe.
thumbnail: /assets/images/Riot aftermath.jpeg
thumbnail-position: top
thumbnail-zoom: 1.3
---

# Prisoner complaints

Events leading up to the riot


_Duran v. Apodaca_ (1977):  Dwight Duran, an inmate filed a class-action civil rights lawsuit (Duran v. Apodaca) challenging the unconstitutional actions at the Penitentiary of New Mexico. The ACLU's National Prison Project joined the case in 1978

The People and Events Behind Prison Reform
Explore the cards below. Select a card to turn it over and learn more.
<style>
.prison-card-deck {
  display: flex;
  align-items: flex-start;
  justify-content: center;
  padding: 48px 18px 34px;
  margin: 18px auto 42px;
  perspective: 1400px;
  isolation: isolate;
}
.prison-playing-card {
  appearance: none;
  display: block;
  flex: 0 1 205px;
  min-width: 0;
  height: 300px;
  padding: 0;
  border: 0;
  border-radius: 13px;
  background: transparent;
  color: inherit;
  text-align: left;
  cursor: pointer;
  perspective: 1000px;
  position: relative;
  margin: 0 -27px;
  transform-origin: 50% 100%;
  transition: transform 250ms ease, filter 250ms ease;
}
.prison-playing-card:nth-child(1) { transform: rotate(-15deg) translateY(28px); z-index: 1; }
.prison-playing-card:nth-child(2) { transform: rotate(-9deg) translateY(9px); z-index: 2; }
.prison-playing-card:nth-child(3) { transform: rotate(-3deg) translateY(0); z-index: 3; }
.prison-playing-card:nth-child(4) { transform: rotate(3deg) translateY(0); z-index: 4; }
.prison-playing-card:nth-child(5) { transform: rotate(9deg) translateY(9px); z-index: 5; }
.prison-playing-card:nth-child(6) { transform: rotate(15deg) translateY(28px); z-index: 6; }
.prison-playing-card:hover,
.prison-playing-card:focus-visible {
  transform: translateY(-18px) rotate(0deg) scale(1.045);
  z-index: 20;
}
.prison-playing-card:focus-visible {
  outline: 3px solid var(--sage, #788b72);
  outline-offset: 6px;
}
.prison-playing-card-inner {
  position: relative;
  width: 100%;
  height: 100%;
  transition: transform 650ms cubic-bezier(.2,.7,.2,1);
  transform-style: preserve-3d;
}
.prison-playing-card.is-flipped .prison-playing-card-inner {
  transform: rotateY(180deg);
}
.prison-card-face {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: space-between;
  padding: 16px 13px;
  border: 5px double var(--sage, #788b72);
  border-radius: 13px;
  background: #fbfaf5;
  color: #252820;
  box-shadow: 0 5px 13px rgba(0,0,0,.17);
  backface-visibility: hidden;
  -webkit-backface-visibility: hidden;
  overflow: hidden;
}
.prison-card-front::before, .prison-card-front::after {
  content: "✦";
  position: absolute;
  color: var(--sage, #788b72);
  font-size: 19px;
}
.prison-card-front::before { top: 8px; left: 12px; }
.prison-card-front::after { right: 12px; bottom: 8px; }
.prison-card-corner {
  align-self: flex-start;
  color: #596b52;
  font-family: Georgia, serif;
  font-size: 19px;
  line-height: 1;
  font-weight: bold;
}
.prison-card-art {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 132px;
  height: 132px;
  margin: 8px 0;
  border: 1px solid rgba(89,107,82,.55);
  border-radius: 50%;
  background: radial-gradient(circle, #f8f6ec 0%, #e6e9dc 72%, #d7ddcb 100%);
  color: #52654b;
  font-family: Georgia, serif;
  font-size: 62px;
  line-height: 1;
  overflow: hidden;
}
.prison-card-art img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.prison-card-art img.prison-card-photo-contain {
  object-fit: contain;
  padding: 9px;
  box-sizing: border-box;
}
.prison-card-front h3, .prison-card-back h3 {
  margin: 0;
  text-align: center;
  font-family: Georgia, serif;
  font-size: 1.15rem;
  line-height: 1.2;
}
.prison-card-hint {
  margin: 0;
  color: #66705e;
  font-size: .76rem;
  letter-spacing: .08em;
  text-transform: uppercase;
}
.prison-card-back {
  transform: rotateY(180deg);
  justify-content: flex-start;
  gap: 14px;
  background:
    linear-gradient(rgba(251,250,245,.95), rgba(251,250,245,.95)),
    repeating-linear-gradient(45deg, #dce2d3 0, #dce2d3 2px, #fbfaf5 2px, #fbfaf5 8px);
  text-align: center;
}
.prison-card-back h3 { margin-top: 8px; }
.prison-card-back p {
  margin: 0;
  font-size: .91rem;
  line-height: 1.42;
}
.prison-card-back .prison-card-hint {
  margin-top: auto;
  align-self: center;
}
@media (max-width: 900px) {
  .prison-card-deck {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 18px;
    padding: 12px 0 24px;
  }
  .prison-playing-card {
    height: 285px;
    margin: 0;
    transform: none !important;
  }
  .prison-playing-card:hover,
  .prison-playing-card:focus-visible {
    transform: translateY(-7px) !important;
  }
}
@media (max-width: 560px) {
  .prison-card-deck { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 13px; }
  .prison-playing-card { height: 265px; }
  .prison-card-face { padding: 13px 9px; }
  .prison-card-art { width: 108px; height: 108px; font-size: 50px; }
  .prison-card-front h3, .prison-card-back h3 { font-size: 1rem; }
  .prison-card-back p { font-size: .82rem; }
}
@media (prefers-reduced-motion: reduce) {
  .prison-playing-card, .prison-playing-card-inner { transition: none; }
}
</style><div class="prison-card-deck" aria-label="Interactive cards about New Mexico prison reform">  <button class="prison-playing-card" type="button" aria-pressed="false" aria-label="Dwight Duran. Turn card to read more.">
    <span class="prison-playing-card-inner">
      <span class="prison-card-face prison-card-front">
        <span class="prison-card-corner">A ♠</span>
        <span class="prison-card-art">
          <img src="{{ '/assets/images/Duran.jpg' | relative_url }}" alt="Photograph of Dwight Duran">
        </span>
        <h3>Dwight Duran</h3>
        <span class="prison-card-hint">Click to turn</span>
      </span>
      <span class="prison-card-face prison-card-back">
        <span class="prison-card-corner">♠ A</span>
        <h3>Dwight Duran</h3>
        <p>While incarcerated at the Penitentiary of New Mexico, Duran filed a handwritten civil rights complaint in 1977 challenging prison conditions.</p>
        <span class="prison-card-hint">Click to return</span>
      </span>
    </span>
  </button>  <button class="prison-playing-card" type="button" aria-pressed="false" aria-label="ACLU National Prison Project. Turn card to read more.">
    <span class="prison-playing-card-inner">
      <span class="prison-card-face prison-card-front">
        <span class="prison-card-corner">K ♥</span>
        <span class="prison-card-art">
          <img class="prison-card-photo-contain" src="{{ '/assets/images/aclu.jpg' | relative_url }}" alt="ACLU National Prison Project image">
        </span>
        <h3>ACLU National Prison Project</h3>
        <span class="prison-card-hint">Click to turn</span>
      </span>
      <span class="prison-card-face prison-card-back">
        <span class="prison-card-corner">♥ K</span>
        <h3>ACLU National Prison Project</h3>
        <p>The ACLU's National Prison Project joined Duran's lawsuit in 1978, helping pursue the challenge to unconstitutional prison conditions.</p>
        <span class="prison-card-hint">Click to return</span>
      </span>
    </span>
  </button>  <button class="prison-playing-card" type="button" aria-pressed="false" aria-label="Penitentiary of New Mexico. Turn card to read more.">
    <span class="prison-playing-card-inner">
      <span class="prison-card-face prison-card-front">
        <span class="prison-card-corner">Q ♣</span>
        <span class="prison-card-art" aria-hidden="true">♜</span>
        <h3>Penitentiary of New Mexico</h3>
        <span class="prison-card-hint">Click to turn</span>
      </span>
      <span class="prison-card-face prison-card-back">
        <span class="prison-card-corner">♣ Q</span>
        <h3>Penitentiary of New Mexico</h3>
        <p>Known as Old Main, the facility was designed for 850 prisoners but held approximately 1,100 by February 1980.</p>
        <span class="prison-card-hint">Click to return</span>
      </span>
    </span>
  </button>  <button class="prison-playing-card" type="button" aria-pressed="false" aria-label="The 1980 prison riot. Turn card to read more.">
    <span class="prison-playing-card-inner">
      <span class="prison-card-face prison-card-front">
        <span class="prison-card-corner">J ♦</span>
        <span class="prison-card-art" aria-hidden="true">♦</span>
        <h3>The 1980 Prison Riot</h3>
        <span class="prison-card-hint">Click to turn</span>
      </span>
      <span class="prison-card-face prison-card-back">
        <span class="prison-card-corner">♦ J</span>
        <h3>The 1980 Prison Riot</h3>
        <p>The February 1980 uprising exposed the severity of conditions at Old Main and intensified pressure for comprehensive prison reform.</p>
        <span class="prison-card-hint">Click to return</span>
      </span>
    </span>
  </button>  <button class="prison-playing-card" type="button" aria-pressed="false" aria-label="The Duran consent decree. Turn card to read more.">
    <span class="prison-playing-card-inner">
      <span class="prison-card-face prison-card-front">
        <span class="prison-card-corner">10 ♠</span>
        <span class="prison-card-art" aria-hidden="true">§</span>
        <h3>The Duran Consent Decree</h3>
        <span class="prison-card-hint">Click to turn</span>
      </span>
      <span class="prison-card-face prison-card-back">
        <span class="prison-card-corner">♠ 10</span>
        <h3>The Duran Consent Decree</h3>
        <p>The comprehensive final decree, entered in July 1980, established court-supervised requirements for conditions and operations in the penitentiary.</p>
        <span class="prison-card-hint">Click to return</span>
      </span>
    </span>
  </button>  <button class="prison-playing-card" type="button" aria-pressed="false" aria-label="The Special Master. Turn card to read more.">
    <span class="prison-playing-card-inner">
      <span class="prison-card-face prison-card-front">
        <span class="prison-card-corner">9 ♥</span>
        <span class="prison-card-art" aria-hidden="true">⚖</span>
        <h3>The Special Master</h3>
        <span class="prison-card-hint">Click to turn</span>
      </span>
      <span class="prison-card-face prison-card-back">
        <span class="prison-card-corner">♥ 9</span>
        <h3>The Special Master</h3>
        <p>A court-appointed Special Master helped monitor the state's compliance with the decree and report on progress toward required reforms.</p>
        <span class="prison-card-hint">Click to return</span>
      </span>
    </span>
  </button></div><script>
document.addEventListener("DOMContentLoaded", function () {
  document.querySelectorAll(".prison-playing-card").forEach(function (card) {
    card.addEventListener("click", function () {
      var flipped = card.classList.toggle("is-flipped");
      card.setAttribute("aria-pressed", flipped ? "true" : "false");
      card.setAttribute("aria-label", flipped
        ? "Card revealed. Activate to return to the front."
        : "Card front. Activate to reveal more information.");
    });
  });
});
</script>Dwight Duran's complaints
<div class="story-box">Duran was serving a four-year sentence for passing a $35 bad check when he decided to file his complaint.

He had trained himself as a constitutional lawyer prior to submitting his handwritten request to sue the Department of Corrections.

His major concerns, as outlined in the complaint he filed, were:
<ul>
  <li>Overcrowding in the living space—the complaint alleged that over 1,000 inmates were housed at the Santa Fe Penitentiary.</li>
  <li>Food provided was nutritionally deficient and was prepared in unsanitary conditions.</li>
  <li>Physical attacks on prisoners were "commonplace" (using Duran's words).</li>
  <li>Staffing was inadequate and insufficiently trained.</li>
  <li>Visitation and correspondence policies were unnecessarily harsh and restrictive, cutting off ties to friends and family.</li>
</ul>
</div>The "Old Main" prison
<div class="story-box"><ul>
  <li>The prison was originally built in 1956 to replace the 1885 territorial prison. It was not expanded prior to Duran's arrival in 1976.</li>
  <li>In February 1980, the prison had a capacity of 850 prisoners, but it housed 1,100.</li>
</ul><img
  src="{{ '/assets/Prison.png' | relative_url }}"
  alt="Floor plan of the Old Main prison"
  class="timeline-image"
  style="width: 100%; max-width: 900px; height: auto;">
<p class="timeline-image-caption">
  Floor plan of the Old Main prison. Image courtesy of the
  <a href="https://www.cd.nm.gov/divisions/corrections-industries/corrections-industries-contact-us/old-main-photos/"
     target="_blank" rel="noopener noreferrer">
    New Mexico Department of Corrections
  </a>.
</p></div>Consent Decrees
A partial consent decree was signed in 1979.
<div class="story-box"><h3>The Terms of the partial consent order</h3><p>
The partial consent decree was filed on April 18, 1979. Both Duran and the state of New Mexico agreed on immediate improvements:
</p>
<ul>
  <li>Inmates were no longer required to sign a waiver of their right to object to the opening of their mail or to take action to ensure DOC compliance with constitutional standards for correspondence.</li>
</ul></div><div class="story-box"><h3>The Terms of the final order</h3><p>
The final consent decree ordered that all inmates in the penitentiary on or at any point after June 12, 1980, would be subject to the terms of the decree. This meant that the Duran Decree changed life for subsequent inmates in the New Mexico prison system for the better. The decree did not apply to minimum-security prisons.
</p></div>Afterwards
<h3>References</h3><p>
Behnken, Brian D. <i>Brown and Blue</i>. University of North Carolina Press, 2025.
</p>
<p>
1979 partial consent decree in the case, retrieved from
<a href="https://clearinghouse-umich-production.s3.amazonaws.com/media/doc/4137.pdf" target="_blank" rel="noopener noreferrer">the original PDF</a>.
</p>
<p>
Final consent decree in the case, retrieved from
<a href="https://clearinghouse-umich-production.s3.amazonaws.com/media/doc/4180.pdf" target="_blank" rel="noopener noreferrer">the original PDF</a>.
</p>
