## **Experiment: Health Care Information Website**

### **Aim**

To design and develop a colourful Health Care Information Website using HTML and CSS. The website provides information about health care services, healthy food, exercise, and daily health tips.

### **Procedure**

1. Open Visual Studio Code (VS Code).
2. Create a new folder named `HealthCareWebsite`.
3. Create a new file named `index.html`.
4. Write the basic HTML structure in the file.
5. Add CSS styles inside the `<style>` tag in the `<head>` section.
6. Create different sections such as Home, About, Services, Health Tips, and Contact.
7. Apply background colours, gradients, text styles, and card designs using CSS.
8. Save the file using `Ctrl + S`.
9. Run the HTML file using Live Server.
10. View the final Health Care Information Website output in the browser
11. 

<!DOCTYPE html>
<html>
<head>
    <title>Health Care Center</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: Arial, sans-serif;
            background: linear-gradient(120deg, #ff9a9e, #a1c4fd, #84fab0);
        }
        header {
            background: linear-gradient(to right, #ff00cc, #3333ff);
            color: white;
            text-align: center;
            padding: 30px;
        }
        header h1 {
            font-size: 35px;
            margin-bottom: 10px;
        }
        nav {
            background: #222;
            text-align: center;
            padding: 18px;
        }
        nav a {
            color: white;
            text-decoration: none;
            margin: 15px;
            font-size: 18px;
        }
        nav a:hover {
            color: yellow;
        }
        .home {
            text-align: center;
            padding: 90px 20px;
            color: white;
            background: linear-gradient(to right, #ff512f, #dd2476, #6a11cb);
        }
        .home h2 {
            font-size: 38px;
            margin-bottom: 20px;
        }
        .home p {
            font-size: 20px;
            margin-bottom: 25px;
        }
        .btn {
            display: inline-block;
            background: yellow;
            color: black;
            padding: 12px 25px;
            text-decoration: none;
            border-radius: 25px;
            font-weight: bold;
        }
        .about {
            text-align: center;
            padding: 45px 20px;
            background: linear-gradient(to right, #f6d365, #fda085);
        }
        .about h2, .services h2, .tips h2, .contact h2 {
            font-size: 30px;
            margin-bottom: 20px;
        }
        .about p {
            font-size: 18px;
            line-height: 1.8;
        }
        .services {
            text-align: center;
            padding: 45px 20px;
            background: linear-gradient(to right, #84fab0, #8fd3f4);
        }
        .container {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 25px;
            margin-top: 30px;
        }
        .card {
            width: 230px;
            padding: 30px 20px;
            border-radius: 15px;
            color: white;
            box-shadow: 0 5px 12px #777;
        }
        .card h3 {
            margin-bottom: 15px;
        }
        .card p {
            line-height: 1.6;
        }
        .card1 {
            background: linear-gradient(to right, #ff512f, #dd2476);
        }
        .card2 {
            background: linear-gradient(to right, #11998e, #38ef7d);
        }
        .card3 {
            background: linear-gradient(to right, #4776e6, #8e54e9);
        }
        .card4 {
            background: linear-gradient(to right, #f7971e, #ffd200);
        }
        .tips {
            padding: 45px;
            text-align: center;
            background: linear-gradient(to right, #c471f5, #fa71cd);
            color: white;
        }
        .tips ul {
            display: inline-block;
            text-align: left;
            font-size: 19px;
            line-height: 2;
        }
        .contact {
            text-align: center;
            padding: 40px;
            background: linear-gradient(to right, #43cea2, #185a9d);
            color: white;
        }
        .contact p {
            margin: 10px;
            font-size: 18px;
        }
        footer {
            background: #222;
            color: white;
            text-align: center;
            padding: 20px;
        }
        @media (max-width: 600px) {
            nav a {
                display: inline-block;
                margin: 8px;
            }
            .home h2 {
                font-size: 27px;
            }
            .card {
                width: 100%;
            }
        }
    </style>
</head>

<body>
    <header>
        <h1>💖 HEALTH CARE CENTER</h1>
        <p>Your Health Is Our First Priority</p>
    </header>
    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#services">Services</a>
        <a href="#tips">Health Tips</a>
        <a href="#contact">Contact</a>
    </nav>
    <section class="home" id="home">
        <h2>Welcome To Health Care Website</h2>
        <p>Take Care Of Your Health And Live A Happy Life</p>
        <a href="#services" class="btn">Explore More</a>
    </section>
    <section class="about" id="about">
        <h2>About Health Care</h2>
        <p>
            Health care is important for every person.
            It helps us maintain good health and live a happy life.
        </p>
    </section>
    <section class="services" id="services">
        <h2>Our Health Services</h2>
        <div class="container">
            <div class="card card1">
                <h3>🩺 General Checkup</h3>
                <p>Regular health checkups help us understand our health.</p>
            </div>
            <div class="card card2">
                <h3>🥗 Healthy Food</h3>
                <p>Eat fresh fruits and vegetables for good health.</p>
            </div>
            <div class="card card3">
                <h3>🏃 Exercise</h3>
                <p>Daily physical activity keeps our body active.</p>
            </div>
            <div class="card card4">
                <h3>💧 Drinking Water</h3>
                <p>Drink enough clean water every day.</p>
            </div>
        </div>
    </section>
    <section class="tips" id="tips">
        <h2>Daily Health Tips</h2>
        <ul>
            <li>Eat healthy and balanced food.</li>
            <li>Drink enough water.</li>
            <li>Exercise regularly.</li>
            <li>Get enough sleep.</li>
            <li>Maintain personal hygiene.</li>
        </ul>
    </section>
    <section class="contact" id="contact">
        <h2>Contact Us</h2>
        <p>Email: healthcare@gmail.com</p>
        <p>Phone: 9876543210</p>
        <p>Address: India</p>
    </section>
    <footer>
        <p>© 2026 Health Care Center | Stay Healthy ❤️</p>
    </footer>
    
</body>
</html>

