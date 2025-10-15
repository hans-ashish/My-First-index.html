# My-First-index.html
I have worked for BPO for almost 2 years for now but I decided to switch my career and make one in coding and I have learned HTML and here is my first index.html project. Don't make fun of me :/

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=2.0">
    <meta name="author" content="Ashish Hans">
    <meta name="decription" content="This page contains all the things I am learning how to create as I learn HTML">  

    <title>My First WebPage</title>
    
    <link rel="icon" href="/assets/images.png">
    <link rel="stylesheet" href="/main.css" type="text/css">
</head>
<body>
    <header>
    <h1>My Goals for the Year</h1>

    <nav aria-label="primary-navigation">
        <ul>
            <li>
                <a href="#html">Learning HTML</a>
            </li>
            <li>
                <a href="#vacation">Planning a vacation</a>
            </li>
            <li>
                <a href="#contact">Contact Me</a>
            </li>
        </ul>
    </nav>
    </header>

    <hr>

    <main>
    <article id="HTML">
    <h2>I am ready to learn HTML</h2>
    <p>This my first WebPage</p>
    <section>
        <h3>HTML5</h3>
    <img src="/assets/HTML5.png" alt="HTML5 Logo" title="I am learning HTML5" width="334" height="300">
    <figure>
        <figcaption>An example of HTML5 code</figcaption>
        <p>
            <code>&lt;h1&gt;Hello World!&lt;/h1&gt;</code>
        </p>
    </figure>
    </section>
    <section>
     <h3>My Daily Schedule</h3>
    <p>Let me tell you how:</p>
        <ol>
        <li>...I learn more about <abbr title="Web Development">web dev.</abbr></li>
        <li>...I plan out my schedule.</li>
        <li>...I use resources from <abbr title="Mozilla developer network"> 
          <a href="https://developer.mozilla.org/">MDN.</a> </abbr></li>
    </ol>
    <aside>
        <details>
            <summary>Guess the <mark>number of hours</mark> I code per day</summary>
            <p>I start at <time datetime="13:00">1 PM</time> and I write code for <time datetime="PT3H">3 hours</time> every day.</p>
        </details>
    </aside>
    <br>
    <table>
        <caption>My Daily Schedule</caption>
        <thead>
        <tr>
            <th>&nbsp;</th>
            <th id="time" scope="col">Time</th>
            <th scope="col">Activity</th>
        </tr>
        </thead>
        <tbody>
        <tr>
            <th id="Morning" scope="row">Morning</th>
            <td>
                <time datetime="13:00">1PM</time>-
                <time datetime="16:00">4PM</time>
            </td>
            <td>write Code</td>
        </tr>
        <tr>
            <th scope="row">Break</th>
            <td>
                <time datetime="16:00">4PM</time>-
                <time datetime="17:00">5PM</time>
            </td>
            <td>Eat Lunch</td>
        </tr>
        <tr>
            <th scope="row">Afternoon</th>
            <td>
                <time datetime="17:00">5PM</time>-
                <time datetime="21:00">9PM</time>
            </td>
            <td>Make Dinner</td>
        </tr>
        <tr>
            <th scope="row">Evening</th>
            <td rowspan="2"> All Other Times</td>
            <td>Free Time</td>
        </tr>
        <tr>
            <th scope="row">Night</th>
            <td>Sleep</td>
        </tr>
        </tbody>
        <tfoot>
            <tr>
                <td colspan="3">And that's what I do everyday 5 days a week.
                    jst eat, sleep, code ..and recharge!</td>
            </tr>
    </table>
    </section>
    </article>

    <hr>

    <article id="vacation">
  <h2>I am Also planning a vacation.</h2>
  <p>I've been working hard and <em>really need a getaway.</em></p>
  <p>I live in Solan and I want to go on a road trip to Ladakh.</p>

  <section>
    <h3>Places I'd like to visit.</h3>
    <ul>
      <li>
        <p>I really want to go to Spiti Valley on my Himalayan 650 with my pretty GF.</p>
        <figure>
          <img src="/assets/losar-village-in-spiti-valley.avif" alt="Losar" title="Losar, Spiti Valley" width="321" height="181" loading="lazy">
          <figcaption>Losar, Spiti Valley.</figcaption>
        </figure>
      </li>
      <li>
        <p>I have heard good things about going here.</p>
        <address>
          Location: Losar is a village in Spiti Valley <br> Himachal Pradesh, India.<br>
          Directions: You can reach it via Manali (June–September) or through Shimla via Kaza (year-round).
        </address>
        <figure>
          <img src="/assets/vacation.jpeg" alt="Trip to mountains" title="Trekking" loading="lazy" width="275" height="183">
          <figcaption>Trek to Mountains.</figcaption>
        </figure>
      </li>
    </ul>
  </section>
</article>

<!--TODO : Add more places-->
<section>
<h3>Places I want to avoid</h3>
    <dl>
        <dt>High-altitude villages like Hikkim, Komic, and Langza</dt>
        <dd>These are situated at over 14,000 feet and can be visited on your first day, increasing the risk <strong>Altitude sickness(AMS)</strong></dd>
    </dl>
</section>

<hr>

<article id="contact">
     <h2>Contact Me</h2>
     <p>I'd really like to hear from you!</p>

     <form action="https://httpbin.org/get" method="get">
        <fieldset>
            <legend>Personal Info</legend>
        <p>
        <label for="firstname">First Name:</label>
        <input type="text" name="firstname" 
        id="firstname" placeholder="Isnaha" autocomplete="on" required
         autofocus>
         </p>
         <p>
         <label for="lastname">Last Name:</label>
        <input type="text" name="lastname" 
        id="lastname" placeholder="Limbu" autocomplete="on" required>
         </p>
         <p>
         <label for="password">Password:</label>
        <input type="password" name="password" 
        id="password" placeholder="your secret" required>
         </p>
         <p>
         <label for="phone">Phone:</label>
        <input type="tel" name="phone" 
        id="phone" placeholder="+91 0123456789"
        pattern="[0-9]{3}[0-9]{3}[0-9]{4}" required>
         </p>
         <p>
         <label for="decade">Favorite Decade:</label>
        <input id="decade" type="number" name="decade" min="1950" max="2020" step="10" value="1980">
         </p>
         <p>
            <label for="coffee">Favorite Coffee:</label>
            <select name="coffee" id="coffee" multiple size="5">
                <optgroup label="Coffees">
                <option value="regular coffee">Regular Coffee</option>
                <option value="iced coffee">Iced Coffee</option>
               </optgroup>
               <optgroup label="Espresso Drinks">
                <option value="latte" selected>Latte</option>
                <option value="cappuccino">Cappuccino</option>
                <option value="cortado">Cortado</option>
                <option value="americano">Americano</option>
                </optgroup>
                <option value="other">Other</option>
            </select>
         </p>
         <!-- <p>
            <label for="coffee">Favorite Coffee:</label>
            <input type="text" name="coffee" id="coffee" list="coffee-list">
            <datalist id="coffee-list">
            <option value="coffee">
            <option value="latte">
            <option value="espresso">
            <option value="cortado">
            <option value="americano">
            <option value="other">
            </option>
            </datalist>
         </p> -->    
         </fieldset>
         <br>
         <fieldset>
            <legend>What is your favorite food?</legend>
            <p>
                <input type="radio" name="food" id="tacos" value="tacos">
                <label for="tacos">Tacos</label>
            </p>
            <p>
                <input type="radio" name="food" id="pizza" value="pizza">
                <label for="pizza">Pizza</label>
            </p>
            <p>
                <input type="radio" name="food" id="other" value="other">
                <label for="other">Other</label>
            </p>
         </fieldset>
         <br>
         <fieldset>
            <legend>Do you have pets?</legend>
            <p>
                <input type="checkbox" name="pets" id="dog" value="dog">
                <label for="dog">Dog</label>
            </p>
            <p>
                <input type="checkbox" name="pets" id="cat" value="cat">
                <label for="cat">Cat</label>
            </p>
            <p>
                <input type="checkbox" name="pets" id="fish" value="fish">
                <label for="fish">Fish</label>
            </p>
            <p>
                <input type="checkbox" name="pets" id="otherpet" value="otherpet">
                <label for="otherpet">Other</label>
            </p>
         </fieldset>
         <br>
         <fieldset>
            <legend>Send Me a Note</legend>
            <label for="message">Your Message</label>
            <br>
            <textarea name="message" id="message" cols="30" rows="10" placeholder="Type your message here..."></textarea>
         </fieldset>
         <br>
         <button type="submit">Submit</button>
         <button type="submit" formaction="https://httpbin.org/post" formmethod="post">Post</button>
         <button type="reset">reset</button>
     </form>
</article>
    </main>
    <hr>
    <footer>
        <p>
    &lt;&lt;&lt; &copy; <a href="/about.html">Ashish Hans</a> &gt;&gt;&gt;
    </p>
    <p>
        <a href="#">Back to top</a>
    </p>
    </footer>
</body>
</html> 
