---
title: Food Bank
permalink: /food-bank/
description: Free groceries for our neighbors every Friday from 12 to 2 PM at 9100 Tujunga Canyon Blvd, Tujunga. Get your number from 10 AM. A partner agency of the Los Angeles Regional Food Bank.
eyebrow: Ministries · UFIC
lede: Free groceries for our neighbors, every Friday, right here on campus.
---
{%- assign s = site.data.site -%}
{%- assign fb = s.food_bank -%}

<dl class="info-box">
  <div>
    <dt>{% include icon.html name="clock" %} When</dt>
    <dd>Every Friday, {{ fb.hours_long }}<br><span class="small-note">Numbers from {{ fb.numbers_from }}</span></dd>
  </div>
  <div>
    <dt>{% include icon.html name="pin" %} Where</dt>
    <dd><a href="{{ s.map_url }}">{{ s.address.full }}</a></dd>
  </div>
  <div>
    <dt>{% include icon.html name="food" %} Cost</dt>
    <dd>Free</dd>
  </div>
</dl>

<div class="prose">

<section aria-labelledby="about-food-bank">
  <h2 id="about-food-bank">Groceries for our neighbors</h2>
  <p>Every Friday, we share free groceries with our neighbors on our campus in Tujunga. Our food bank is run by Unity of Friends in Christ, a 501(c)(3) nonprofit, and is a partner agency of the Los Angeles Regional Food Bank.</p>
  <p><strong>Everyone who needs food is welcome, and the food is free.</strong></p>
</section>

<section aria-labelledby="not-needed">
  <h2 id="not-needed">What you do not need</h2>
  <ul>
    <li>You do not need to pay or donate anything to receive food.</li>
    <li>You do not need proof of income or a Social Security number.</li>
    <li>We do not ask about immigration status.</li>
    <li>ID is not required. When you sign up, we may ask to scan your driver's license to enter your information faster, but you can sign up without it.</li>
    <li>We do not share your information with any government agency.</li>
  </ul>
</section>

<section aria-labelledby="how-it-works">
  <h2 id="how-it-works">How it works</h2>
  <ol>
    <li>Starting at {{ fb.numbers_from }}, scan your food bank card at the kiosk on the deck to get your number.</li>
    <li>Please have a seat anywhere while you wait.</li>
    <li>We call numbers five at a time at the check-in desk.</li>
    <li>When your number is called, come to the desk and check in with your card.</li>
  </ol>
  <p>No card yet? Press “No card” on the kiosk to get a number.</p>
</section>

<section aria-labelledby="signing-up">
  <h2 id="signing-up">Signing up</h2>
  <p><strong>Who can receive food.</strong> To receive USDA food, your household income must be within the TEFAP income guidelines. Please check the chart posted at the desk. No proof of income is needed.</p>
  <p><strong>Your first visit.</strong> At the desk, we sign you up with your name, address, and the number of people in your household, and you sign a form stating that your income is within those guidelines. You do not have to answer any other questions to receive food. You will receive food that same day. Your food bank card will be ready the following week.</p>
  <p><strong>Every visit.</strong> Please bring your card every week. We scan it at the desk to check you in, and that is how we report how many neighbors we serve to the Los Angeles Regional Food Bank. You also use it at the kiosk to get your number.</p>
  <p><strong>If you lose your card.</strong> Tell the desk. The first replacement is free, and after that a fee may apply.</p>
</section>

<section aria-labelledby="guidelines">
  <h2 id="guidelines">Our shared guidelines</h2>
  <ul>
    <li>One person per household picks up food, once a week.</li>
    <li>Food is for your household only. USDA rules and the form you sign when you sign up do not allow selling, trading, or bartering it.</li>
    <li>Please scan only your own household's card.</li>
    <li>Please treat volunteers and other guests with kindness and respect.</li>
    <li>Please keep the steps and walkways clear.</li>
    <li>Parking: please drive slowly and watch for people walking. Spaces are limited, so please park close to the car next to you.</li>
  </ul>
</section>

<section aria-labelledby="someone-else">
  <h2 id="someone-else">Picking up for someone else</h2>
  <p>If a member of your household cannot come, they can name a representative with form EFA-15. The household member needs to come in person once to sign up and sign the form. After that, the representative can pick up for them for one year.</p>
</section>

<section aria-labelledby="tips">
  <h2 id="tips">Helpful tips</h2>
  <ul>
    <li>Let a volunteer know about any allergies or special diets.</li>
    <li>Put cold and frozen food in the refrigerator or freezer soon after you get home.</li>
    <li>“Best by” dates are about quality, not safety. Infant formula is the exception.</li>
  </ul>
</section>

<section aria-labelledby="rights">
  <h2 id="rights">Your rights</h2>
  <div class="notice">
    <p>This food bank is supported by the federal government. Please read about your rights before you receive food: <a class="text-link" href="{{ '/food-bank/your-rights/' | relative_url }}">Your rights</a>.</p>
  </div>
</section>

<section aria-labelledby="handout">
  <h2 id="handout">Printable handout</h2>
  <p>Everything on this page, with your rights on the back, on one double-sided page.</p>
  <ul>
    <li><a href="{{ '/assets/files/food-bank-handout-en.pdf' | relative_url }}">English (PDF)</a></li>
    <li><a href="{{ '/assets/files/food-bank-handout-es.pdf' | relative_url }}" hreflang="es"><span lang="es">Español</span> (PDF)</a></li>
    <li><a href="{{ '/assets/files/food-bank-handout-hy.pdf' | relative_url }}" hreflang="hy"><span lang="hy">Հայերեն</span> (PDF)</a></li>
    <li><a href="{{ '/assets/files/food-bank-handout-ko.pdf' | relative_url }}" hreflang="ko"><span lang="ko">한국어</span> (PDF)</a></li>
  </ul>
</section>

<section aria-labelledby="volunteer">
  <h2 id="volunteer">Volunteer with us</h2>
  <p>Volunteers arrive around {{ fb.volunteers_arrive }} on Fridays to get ready. If you would like to help, email <a href="mailto:{{ s.email_ufic }}">{{ s.email_ufic }}</a>.</p>
</section>

<section aria-labelledby="questions">
  <h2 id="questions">Questions</h2>
  <p>Call our info line at <a href="tel:{{ fb.phone_link }}">{{ fb.phone }}</a> or email <a href="mailto:{{ s.email_ufic }}">{{ s.email_ufic }}</a>.</p>
  <p>To find other food pantries near you, visit <a href="https://www.lafoodbank.org/findfood/">LAFoodBank.org/findfood</a> or call 211.</p>
  <p class="small-note">The Food Bank is a ministry of Unity of Friends in Christ (UFIC), the nonprofit that cares for our campus. This institution is an equal opportunity provider.</p>
</section>

</div>
