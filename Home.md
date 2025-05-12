<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>गिफ्ट शॉप - फ्लिपकार्ट जैसा फ्रंट पेज</title>
<style>
  * {
    box-sizing: border-box;
  }
  body {
    margin:0;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background: #f8f9fa;
    color: #212529;
  }
  header {
    background-color: #2874f0;
    padding: 10px 20px;
    display: flex;
    align-items: center;
    color: white;
  }
  header .logo {
    font-size: 1.7rem;
    font-weight: 700;
    margin-right: 20px;
    cursor: pointer;
  }
  nav {
    display: flex;
    gap: 15px;
    flex-grow: 1;
  }
  nav a {
    color: white;
    text-decoration: none;
    font-weight: 600;
    padding: 8px 12px;
    border-radius: 4px;
    transition: background-color 0.3s;
  }
  nav a:hover {
    background-color: #185abc;
  }
  .search-bar {
    position: relative;
    flex-grow: 2;
  }
  .search-bar input {
    width: 100%;
    padding: 7px 12px;
    border-radius: 2px;
    border: none;
    font-size: 1rem;
  }
  .search-bar button {
    position: absolute;
    right: 1px;
    top: 1px;
    bottom: 1px;
    border: none;
    background-color: #ffe500;
    padding: 0 15px;
    border-radius: 0 2px 2px 0;
    font-weight: 700;
    cursor: pointer;
  }
  main {
    max-width: 1200px;
    margin: 20px auto;
    padding: 0 15px 60px;
  }
  /* Banner Slider */
  .banner-slider {
    position: relative;
    overflow: hidden;
    border-radius: 10px;
    height: 350px;
    margin-bottom: 40px;
  }
  .banner-slider img {
    width: 100%;
    height: 350px;
    object-fit: cover;
    display: none;
    transition: opacity 0.8s ease;
  }
  .banner-slider img.active {
    display: block;
  }
  .slider-nav {
    position: absolute;
    bottom: 15px;
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    gap: 10px;
  }
  .slider-nav button {
    width: 14px;
    height: 14px;
    background-color: rgba(255,255,255,0.7);
    border: none;
    border-radius: 50%;
    cursor: pointer;
  }
  .slider-nav button.active {
    background-color: #2874f0;
  }
  /* Products Section */
  .products-section h2 {
    font-size: 1.8rem;
    color: #2874f0;
    margin-bottom: 25px;
  }
  .products-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill,minmax(220px,1fr));
    gap: 20px;
  }
  .product-card {
    background: white;
    border-radius: 6px;
    box-shadow: 0 2px 8px rgba(0,0,0,0.1);
    padding: 15px;
    display: flex;
    flex-direction: column;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
  }
  .product-card:hover {
    transform: translateY(-6px);
    box-shadow: 0 6px 15px rgba(0,0,0,0.2);
  }
  .product-image {
    width: 100%;
    height: 160px;
    background-size: contain;
    background-repeat: no-repeat;
    background-position: center;
    margin-bottom: 12px;
  }
  .product-title {
    font-size: 1.1rem;
    font-weight: 700;
    margin-bottom: 8px;
    color: #212529;
    flex-grow: 1;
  }
  .product-price {
    color: #388e3c;
    font-weight: 700;
    size: 1.1rem;
    margin-bottom: 10px;
  }
  .buy-btn {
    background-color: #2874f0;
    color: white;
    border: none;
    padding: 10px 0;
    border-radius: 4px;
    font-weight: 700;
    cursor: pointer;
    transition: background-color 0.3s ease;
  }
  .buy-btn:hover {
    background-color: #185abc;
  }
  footer {
    background-color: #f1f1f1;
    color: #555;
    text-align: center;
    padding: 18px 10px;
    font-size: 0.9rem;
  }

  /* Responsive */
  @media (max-width:768px) {
    nav {
      display: none;
    }
    header {
      flex-wrap: wrap;
      justify-content: center;
      gap: 15px;
    }
    .search-bar {
      flex-grow: 1;
      order: 3;
      width: 100%;
      margin-top: 10px;
    }
  }
</style>
</head>
<body>
<header>
  <div class="logo" tabindex="0">GiftShop</div>
  <nav aria-label="मुख्य नेविगेशन">
    <a href="index.html" class="active" aria-current="page">होम</a>
    <a href="products.html">प्रोडक्ट्स</a>
    <a href="gallery.html">गैलरी</a>
    <a href="about.html">हमारे बारे में</a>
    <a href="contact.html">संपर्क करें</a>
  </nav>
  <div class="search-bar">
    <input type="search" aria-label="प्रोडक्ट खोजें" placeholder="उत्पाद खोजें..." />
    <button aria-label="खोजें">खोजें</button>
  </div>
</header>
<main>
  <section class="banner-slider" aria-label="प्रमुख बैनर">
    <img src="https://images.unsplash.com/photo-1506744038136-46273834b3fb?auto=format&fit=crop&w=1200&q=80" alt="हैंडमेड कैंडल्स" class="active" data-slide="0" />
    <img src="https://images.unsplash.com/photo-1542831371-d531d36971e6?auto=format&fit=crop&w=1200&q=80" alt="ज्वेलरी बॉक्स" data-slide="1" />
    <img src="https://images.unsplash.com/photo-1520962911013-a404a2a5b271?auto=format&fit=crop&w=1200&q=80" alt="कस्टमाइज्ड गिफ्ट पैक" data-slide="2" />
    <div class="slider-nav" role="tablist" aria-label="स्लाइड नियंत्रण">
      <button class="active" aria-selected="true" aria-controls="slide0" role="tab" tabindex="0"></button>
      <button aria-selected="false" aria-controls="slide1" role="tab" tabindex="-1"></button>
      <button aria-selected="false" aria-controls="slide2" role="tab" tabindex="-1"></button>
    </div>
  </section>

  <section class="products-section" aria-label="लोकप्रिय गिफ्ट उत्पाद">
    <h2>लोकप्रिय गिफ्ट आइटम्स</h2>
    <div class="products-grid" role="list">
      <article class="product-card" role="listitem" tabindex="0">
        <div class="product-image" style="background-image:url('https://images.unsplash.com/photo-1506744038136-46273834b3fb?auto=format&fit=crop&w=400&q=80');" aria-label="हैंडमेड कैंडल्स"></div>
        <h3 class="product-title">हैंडमेड कैंडल्स सेट</h3>
        <div class="product-price">₹499</div>
        <button class="buy-btn" aria-label="हैंडमेड कैंडल्स सेट खरीदें">खरीदें</button>
      </article>
      <article class="product-card" role="listitem" tabindex="0">
        <div class="product-image" style="background-image:url('https://images.unsplash.com/photo-1542831371-d531d36971e6?auto=format&fit=crop&w=400&q=80');" aria-label="ज्वेलरी बॉक्स"></div>
        <h3 class="product-title">ज्वेलरी बॉक्स</h3>
        <div class="product-price">₹799</div>
        <button class="buy-btn" aria-label="ज्वेलरी बॉक्स खरीदें">खरीदें</button>
      </article>
      <article class="product-card" role="listitem" tabindex="0">
        <div class="product-image" style="background-image:url('https://images.unsplash.com/photo-1520962911013-a404a2a5b271?auto=format&fit=crop&w=400&q=80');" aria-label="कस्टमाइज्ड गिफ्ट पैक"></div>
        <h3 class="product-title">कस्टमाइज्ड गिफ्ट पैक</h3>
        <div class="product-price">₹1199</div>
        <button class="buy-btn" aria-label="कस्टमाइज्ड गिफ्ट पैक खरीदें">खरीदें</button>
      </article>
      <article class="product-card" role="listitem" tabindex="0">
        <div class="product-image" style="background-image:url('https://images.unsplash.com/photo-1519710164239-da123dc03ef4?auto=format&fit=crop&w=400&q=80');" aria-label="गिफ्ट हैंडबैग"></div>
        <h3 class="product-title">गिफ्ट हैंडबैग</h3>
        <div class="product-price">₹699</div>
        <button class="buy-btn" aria-label="गिफ्ट हैंडबैग खरीदें">खरीदें</button>
      </article>
    </div>
  </section>
</main>
<footer>
  &copy; 2025 गिफ्ट आइटम्स की दुकान। सर्वाधिकार सुरक्षित।
</footer>
<script>
  // Simple banner slider script
  const slides = document.querySelectorAll('.banner-slider img');
  const navButtons = document.querySelectorAll('.slider-nav button');
  let currentSlide = 0;

  function showSlide(index) {
    slides.forEach((slide,i) => {
      slide.classList.toggle('active', i === index);
      navButtons[i].classList.toggle('active', i === index);
      navButtons[i].setAttribute('aria-selected', i === index ? 'true' : 'false');
      navButtons[i].setAttribute('tabindex', i === index ? '0' : '-1');
    });
    currentSlide = index;
  }
  
  navButtons.forEach((btn, idx) => {
    btn.addEventListener('click', () => {
      showSlide(idx);
    });
  });

  // Auto slide every 6 seconds
  setInterval(() => {
    let next = (currentSlide + 1) % slides.length;
    showSlide(next);
  }, 6000);
</script>
</body>
</html>
