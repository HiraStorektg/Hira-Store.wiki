<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>गिफ्ट शॉप - होम</title>
<style>
  /* Reset and base styles */
  * {
    box-sizing: border-box;
  }
  body {
    margin: 0;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background-color: #fff0f6;
    color: #333;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
  }
  header {
    background-color: #ff4c91;
    color: white;
    padding: 15px 20px;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
  header .logo {
    font-size: 1.8rem;
    font-weight: 700;
    letter-spacing: 1px;
  }
  nav {
    display: flex;
    gap: 20px;
  }
  nav a {
    color: white;
    text-decoration: none;
    font-weight: 600;
    font-size: 1rem;
    padding: 6px 10px;
    border-radius: 6px;
    transition: background-color 0.3s ease;
  }
  nav a:hover, nav a.active {
    background-color: #ff2a6d;
  }
  main {
    flex: 1;
    max-width: 1200px;
    margin: 20px auto;
    padding: 0 20px 40px;
  }
  .hero {
    display: flex;
    flex-wrap: wrap;
    background: #ffd7e4;
    border-radius: 15px;
    overflow: hidden;
    box-shadow: 0 4px 20px rgba(255, 76, 145, 0.3);
    margin-bottom: 40px;
  }
  .hero-text {
    flex: 1 1 300px;
    padding: 40px 30px;
    display: flex;
    flex-direction: column;
    justify-content: center;
  }
  .hero-text h1 {
    font-size: 2.8rem;
    color: #a70042;
    margin: 0 0 20px;
    line-height: 1.1;
  }
  .hero-text p {
    font-size: 1.2rem;
    color: #550028;
    margin-bottom: 30px;
  }
  .hero-text a {
    width: max-content;
    background-color: #ff4c91;
    color: white;
    font-weight: 700;
    padding: 14px 30px;
    border-radius: 30px;
    text-decoration: none;
    box-shadow: 0 6px 15px rgba(255, 76, 145, 0.5);
    transition: background-color 0.3s ease;
  }
  .hero-text a:hover {
    background-color: #e0367a;
  }
  .hero-image {
    flex: 1 1 300px;
    background: url('https://images.unsplash.com/photo-1529156069898-49953e39b3ac?auto=format&fit=crop&w=600&q=80') no-repeat center/cover;
    min-height: 300px;
  }
  section.products {
    max-width: 1200px;
    margin: 0 auto 40px;
  }
  section.products h2 {
    text-align: center;
    font-size: 2rem;
    color: #a70042;
    margin-bottom: 25px;
  }
  .product-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(220px,1fr));
    gap: 25px;
  }
  .product-card {
    background: white;
    border-radius: 15px;
    box-shadow: 0 3px 12px rgba(255, 76, 145, 0.15);
    overflow: hidden;
    display: flex;
    flex-direction: column;
    transition: transform 0.3s ease;
  }
  .product-card:hover {
    transform: translateY(-6px);
  }
  .product-image {
    width: 100%;
    height: 180px;
    background-size: cover;
    background-position: center;
  }
  .product-info {
    padding: 15px 20px;
    flex-grow: 1;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
  }
  .product-info h3 {
    margin: 0 0 10px;
    font-weight: 700;
    color: #a70042;
  }
  .product-info p {
    margin: 0 0 15px;
    font-size: 0.9rem;
    color: #5a1f3d;
    flex-grow: 1;
  }
  .product-info .price {
    font-weight: 700;
    color: #ff2a6d;
    font-size: 1.1rem;
    margin-bottom: 10px;
  }
  .product-info button {
    background-color: #ff4c91;
    color: white;
    font-weight: 600;
    border: none;
    padding: 10px 0;
    border-radius: 25px;
    cursor: pointer;
    transition: background-color 0.3s ease;
  }
  .product-info button:hover {
    background-color: #e0367a;
  }
  footer {
    background-color: #ff4c91;
    color: white;
    text-align: center;
    padding: 15px 10px;
    font-size: 1rem;
  }

  /* Mobile responsiveness */
  @media (max-width: 768px) {
    .hero {
      flex-direction: column;
    }
    .hero-image {
      min-height: 220px;
    }
  }
  @media (max-width: 480px) {
    header {
      flex-direction: column;
      gap: 10px;
      padding: 15px;
    }
    nav {
      justify-content: center;
      flex-wrap: wrap;
      gap: 10px;
    }
  }
</style>
</head>
<body>
<header>
  <div class="logo">गिफ्ट शॉप</div>
  <nav aria-label="मुख्य नेविगेशन">
    <a href="index.html" class="active" aria-current="page">होम</a>
    <a href="products.html">प्रोडक्ट्स</a>
    <a href="gallery.html">गैलरी</a>
    <a href="about.html">हमारे बारे में</a>
    <a href="contact.html">संपर्क करें</a>
  </nav>
</header>
<main>
  <section class="hero" aria-label="मुख्य प्रमोशनल सेक्शन">
    <div class="hero-text">
      <h1>आपके खास मौकों के लिए खूबसूरत गिफ्ट्स</h1>
      <p>हमारे खूबसूरत और अनूठे गिफ्ट आइटम्स आपके प्यार को खास बनाने के लिए तैयार हैं।</p>
      <a href="products.html" aria-label="हमारे गिफ्ट प्रोडक्ट्स देखें">अभी खरीदें</a>
    </div>
    <div class="hero-image" role="img" aria-label="लुभावने गिफ्ट आइटम्स की तस्वीर"></div>
  </section>

  <section class="products" aria-label="प्रमुख गिफ्ट उत्पाद">
    <h2>लोकप्रिय गिफ्ट आइटम्स</h2>
    <div class="product-grid">
      <article class="product-card" tabindex="0">
        <div class="product-image" style="background-image: url('https://images.unsplash.com/photo-1506744038136-46273834b3fb?auto=format&fit=crop&w=400&q=80');"></div>
        <div class="product-info">
          <h3>हैंडमेड कैंडल्स सेट</h3>
          <p>खुशबूदार और रंगीन हैंडमेड कैंडल्स का सुंदर सेट।</p>
          <div class="price">₹499</div>
          <button type="button" aria-label="हैंडमेड कैंडल्स सेट खरीदें">खरीदें</button>
        </div>
      </article>
      <article class="product-card" tabindex="0">
        <div class="product-image" style="background-image: url('https://images.unsplash.com/photo-1542831371-d531d36971e6?auto=format&fit=crop&w=400&q=80');"></div>
        <div class="product-info">
          <h3>ज्वेलरी बॉक्स</h3>
          <p>लकड़ी का सुंदर ज्वेलरी बॉक्स, उपहार के लिए उपयुक्त।</p>
          <div class="price">₹799</div>
          <button type="button" aria-label="ज्वेलरी बॉक्स खरीदें">खरीदें</button>
        </div>
      </article>
      <article class="product-card" tabindex="0">
        <div class="product-image" style="background-image: url('https://images.unsplash.com/photo-1520962911013-a404a2a5b271?auto=format&fit=crop&w=400&q=80');"></div>
        <div class="product-info">
          <h3>कस्टमाइज्ड गिफ्ट पैक</h3>
          <p>आपकी पसंद के अनुसार सजाया गया कस्टम गिफ्ट पैक।</p>
          <div class="price">₹1199</div>
          <button type="button" aria-label="कस्टमाइज्ड गिफ्ट पैक खरीदें">खरीदें</button>
        </div>
      </article>
      <article class="product-card" tabindex="0">
        <div class="product-image" style="background-image: url('https://images.unsplash.com/photo-1519710164239-da123dc03ef4?auto=format&fit=crop&w=400&q=80');"></div>
        <div class="product-info">
          <h3>गिफ्ट हैंडबैग</h3>
          <p>स्टाइलिश और टिकाऊ गिफ्ट हैंडबैग, हर अवसर के लिए।</p>
          <div class="price">₹699</div>
          <button type="button" aria-label="गिफ्ट हैंडबैग खरीदें">खरीदें</button>
        </div>
      </article>
    </div>
  </section>
</main>
<footer>
  &copy; 2025 गिफ्ट आइटम्स की दुकान। सर्वाधिकार सुरक्षित।
</footer>
</body>
</html>

