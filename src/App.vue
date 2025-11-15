<template>
  <div class="app-container">
    <header>
      <div class="logo">
        <img src="/public/Frame.png" alt="Hydra Logo" />
        <span>HYDRA</span>
      </div>
      <nav>
        <ul>
          <li><a href="#">ABOUT</a></li>
          <li><a href="#">SERVICES</a></li>
          <li><a href="#">TECHNOLOGIES</a></li>
          <li><a href="#">HOW TO</a></li>
        </ul>
      </nav>
      <div class="buttons">
        <button class="contact-btn">CONTACT US</button>
        <button class="join-btn">JOIN HYDRA</button>
      </div>
    </header>

    <section class="hero">
      <div class="hero-text">
        <h1>
          <span class="colored-text">Dive</span> Into The <span class="highlight">Depths</span><br />
          Of <span class="colored-text">Virtual Reality</span>
        </h1>
        <p>
          Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor
          incididunt ut labore et dolore nisl tincidunt eget. Lectus mauris eros in vitae.
        </p>
        <div class="hero-buttons">
          <button class="build-btn">BUILD YOUR WORLD →</button>
        </div>
      </div>
      <div class="hero-image">
        <img src="../public/mask_group.png" alt="Virtual Reality" />
      </div>
    </section>

    <footer>
      <div class="contact-info">
        <div class="info-item">
          <div class="icon-circle">
            <img src="/public/Location-Icon.png" alt="Location" />
          </div>
          <div>
            <h4>Pay Us a Visit</h4>
            <p>Union St, Seattle, WA 98101, United States</p>
          </div>
        </div>

        <div class="info-item">
          <div class="icon-circle">
            <img src="../public/phone-call.png" alt="Phone" />
          </div>
          <div>
            <h4>Give Us a Call</h4>
            <p>(101) 111-1010</p>
          </div>
        </div>

        <div class="info-item">
          <div class="icon-circle">
            <img src="../public/mail.png" alt="Mail" />
          </div>
          <div>
            <h4>Send Us a Message</h4>
            <p>Contact@HydraVTech.com</p>
          </div>
        </div>
      </div>
    </footer>

    <section class="intro">
      <div class="intro-header">
        <h2>INTRODUCTION TO HYDRA VR →</h2>
      </div>
      <p>
        Vitae sapien pellentesque habitant morbi tristique senectus et netus. Feugiat
        nibh sed pulvinar proin gravida hendrerit lectus. Mi sit amet mauris commodo
        quis imperdiet massa tincidunt nunc. Viverra aliquet eget sit amet tellus.
        Orci nulla pellentesque dignissim enim sit amet venenatis urna cursus eget.
      </p>
      <div class="intro-image">

         </div>
    </section>

    <section class="about">
      <div class="about-image">
        <img src="../public/Mask group (18).png" alt="About VR" />
      </div>
      <div class="about-text">
        <h2>ABOUT HYDRA VR</h2>
        <p>
          Eget mi proin sed libero enim sed faucibus turpis. Nisl rhoncus mattis rhoncus
          urna neque viverra justo. Vivamus at augue eget arcu dictum varius duis at
          consectetur lorem. Vitae sapien pellentesque habitant morbi tristique senectus
          et netus. Eget gravida cum sociis natoque penatibus et magnis dis parturient.
        </p>
        <button class="about-btn">LET’S GET IN TOUCH</button>
      </div>
    </section>

     </div>
</template>

<script>
export default {
  name: "App",
};
</script>

<style scoped>
.app-container {
  background: linear-gradient(135deg, #2f2c45, #1a1630);
  color: #b5b0d9;
  font-family: 'Poppins', sans-serif;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 60px;
  background: rgba(36, 34, 56, 0.6);
  border-radius: 0 0 20px 20px;
  backdrop-filter: blur(8px);
}
.logo {
  display: flex;
  align-items: center;
  gap: 10px;
  color: #a899d9;
  font-weight: 700;
  font-size: 24px;
  transition: transform 0.3s;
}
.logo:hover {
  transform: scale(1.05);
}
nav ul {
  display: flex;
  gap: 30px;
  list-style: none;
  padding: 0;
  margin: 0;
}
nav ul li a {
  color: #b5b0d9;
  text-decoration: none;
  font-weight: 600;
  transition: color 0.3s;
}
nav ul li a:hover {
  color: #8b81d4;
}
.buttons button {
  border-radius: 20px;
  padding: 8px 20px;
  font-weight: 600;
  cursor: pointer;
  border: 1px solid #b5b0d9;
  background-color: transparent;
  color: #b5b0d9;
  margin-left: 10px;
  transition: all 0.3s ease;
}
.buttons .join-btn {
  background: linear-gradient(90deg, #7c6fd1, #a296e5);
  border: none;
  color: white;
  box-shadow: 0 4px 10px rgba(124, 111, 209, 0.4);
}
.buttons .contact-btn:hover {
  background-color: #7c6fd1;
  border-color: #7c6fd1;
  color: white;
}
.buttons .join-btn:hover {
  opacity: 0.9;
  transform: translateY(-2px);
}

.hero {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 80px 60px;
  gap: 50px;
}
.hero-text {
  flex: 1;
}
.hero-text h1 {
  font-weight: 800;
  font-size: 3rem;
  margin-bottom: 20px;
  color: white;
  line-height: 1.2;
}
.highlight {
  color: #8b81d4;
}
.colored-text {
  color: #8176AF;
}
.hero-text p {
  font-size: 1rem;
  line-height: 1.7;
  margin-bottom: 40px;
  color: #d0cce9;
}
.hero-buttons {
  display: flex;
  gap: 20px;
}
.build-btn {
  background: linear-gradient(90deg, #7c6fd1, #a296e5);
  border: none;
  color: white;
  font-weight: 700;
  padding: 14px 32px;
  border-radius: 40px;
  cursor: pointer;
  transition: 0.3s;
  box-shadow: 0 6px 18px rgba(124, 111, 209, 0.3);
}
.build-btn:hover {
  transform: translateY(-2px);
  opacity: 0.95;
}
.hero-image {
  flex: 1;
  max-width: 500px;
  border-radius: 40px;
  overflow: hidden;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.5);
}
.hero-image img {
  width: 100%;
  height: auto;
  display: block;
}

footer {
  margin-top: auto;
  background-color: #242238;
  padding: 40px 60px;
  color: #b5b0d9;
  display: flex;
  justify-content: center;
  border-radius: 20px 20px 0 0;
}
.contact-info {
  display: flex;
  gap: 60px;
  max-width: 1000px;
  width: 100%;
  justify-content: space-between;
}
.info-item {
  display: flex;
  gap: 15px;
  align-items: center;
  max-width: 280px;
}
.icon-circle {
  background: #3a365c;
  padding: 12px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}
.icon-circle img {
  width: 22px;
  height: 22px;
}
.info-item h4 {
  margin: 0 0 6px 0;
  font-weight: 600;
  color: white;
}
.info-item p {
  margin: 0;
  font-size: 0.9rem;
  color: #d0cce9;
}

.intro {
  padding: 80px 60px;
}
.intro h2 {
  color: white;
  font-size: 2rem;
  margin-bottom: 20px;
}
.intro p {
  max-width: 800px;
  line-height: 1.8;
  color: #d0cce9;
}
.intro-image {
  margin-top: 40px;
  border-radius: 30px;
  overflow: hidden;
}
.intro-image img {
  width: 100%;
  display: block;
}

.about {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 80px 60px;
  gap: 40px;
}
.about-image {
  flex: 1;
  border-radius: 30px;
  overflow: hidden;
}
.about-image img {
  width: 100%;
  display: block;
}
.about-text {
  flex: 1;
}
.about-text h2 {
  color: white;
  font-size: 2rem;
  margin-bottom: 20px;
}
.about-text p {
  line-height: 1.8;
  margin-bottom: 30px;
  color: #d0cce9;
}
.about-btn {
  background: linear-gradient(90deg, #7c6fd1, #a296e5);
  border: none;
  padding: 14px 32px;
  border-radius: 40px;
  font-weight: 700;
  color: white;
  cursor: pointer;
  transition: 0.3s;
}
.about-btn:hover {
  transform: translateY(-2px);
  opacity: 0.9;
}

.why-build {
  padding: 80px 60px;
  text-align: left;
}
.why-build h2 {
  color: white;
  font-size: 2rem;
  margin-bottom: 20px;
}
.why-build p {
  line-height: 1.8;
  color: #d0cce9;
  max-width: 800px;
}
</style>
