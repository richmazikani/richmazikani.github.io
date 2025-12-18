# richmazikani.gunnerhub.io

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rich Mazikani | University of Nebraska Lincoln</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
        }

        .container {
            max-width: 900px;
            margin: 0 auto;
            padding: 40px 20px;
        }

        header {
            background: white;
            border-radius: 12px;
            padding: 40px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
            margin-bottom: 30px;
            text-align: center;
        }

        h1 {
            color: #667eea;
            font-size: 2.5em;
            margin-bottom: 10px;
        }

        .subtitle {
            color: #666;
            font-size: 1.2em;
            margin-bottom: 20px;
        }

        .intro-section {
            background: white;
            border-radius: 12px;
            padding: 30px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
            margin-bottom: 30px;
        }

        .intro-section h2 {
            color: #667eea;
            margin-bottom: 15px;
            font-size: 1.8em;
        }

        .intro-section p {
            color: #555;
            font-size: 1.1em;
            line-height: 1.8;
        }

        .social-links {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }

        .social-card {
            background: white;
            border-radius: 12px;
            padding: 25px;
            text-align: center;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            text-decoration: none;
            color: inherit;
            display: block;
        }

        .social-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
        }

        .social-card img {
            width: 80px;
            height: 80px;
            border-radius: 50%;
            margin-bottom: 15px;
            object-fit: cover;
        }

        .social-card h3 {
            color: #667eea;
            margin-bottom: 8px;
            font-size: 1.2em;
        }

        .social-card p {
            color: #666;
            font-size: 0.95em;
        }

        .email-section {
            background: white;
            border-radius: 12px;
            padding: 30px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
            text-align: center;
        }

        .email-section h2 {
            color: #667eea;
            margin-bottom: 20px;
        }

        .email-form {
            display: flex;
            gap: 10px;
            max-width: 500px;
            margin: 0 auto;
            flex-wrap: wrap;
        }

        .email-form input {
            flex: 1;
            min-width: 250px;
            padding: 12px 20px;
            border: 2px solid #ddd;
            border-radius: 8px;
            font-size: 1em;
            transition: border-color 0.3s ease;
        }

        .email-form input:focus {
            outline: none;
            border-color: #667eea;
        }

        .email-form button {
            padding: 12px 30px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            border-radius: 8px;
            font-size: 1em;
            font-weight: bold;
            cursor: pointer;
            transition: transform 0.2s ease, box-shadow 0.2s ease;
        }

        .email-form button:hover {
            transform: scale(1.05);
            box-shadow: 0 5px 15px rgba(102, 126, 234, 0.4);
        }

        footer {
            text-align: center;
            color: white;
            margin-top: 40px;
            padding: 20px;
        }

        @media (max-width: 768px) {
            h1 {
                font-size: 2em;
            }

            .social-links {
                grid-template-columns: 1fr;
            }

            .email-form {
                flex-direction: column;
            }

            .email-form input {
                min-width: 100%;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>Rich Mazikani</h1>
            <p class="subtitle"> University of Nebraska Lincoln</p>
        </header>

        <div class="intro-section">
            <h2>In progress developed website</h2>
            <p>Goal is to leverage AI tools in order to create a fully scalable website that is able to help people seeking guidance for all software related objectives be it finding new roles, understanding markets, analyzing trends, learning about recent funding rounds. Thank you Matt Waite.</p>
        </div>

        <div class="social-links">
            <a href="https://www.linkedin.com/pub/richard-mazikani/50/40a/89b" class="social-card" target="_blank">
                <img src="https://media.licdn.com/mpr/mpr/shrinknp_400_400/AAEAAQAAAAAAAAMVAAAAJDE2MDg2ZDhmLTNlYmEtNDdhOS1hZmMwLWI3ZTA0MTA4ZTU0YQ.jpg" alt="LinkedIn Profile">
                <h3>LinkedIn</h3>
                <p>Connect with me professionally</p>
            </a>

            <a href="http://College of Business Administration & Journalism.unl.edu/student-organizations/j-ambassadors" class="social-card" target="_blank">
                <img src="https://c1.staticflickr.com/1/179/401225284_f88be14722.jpg" alt="Student Involvement">
                <h3>Investment Cub</h3>
                <p>J-Phi Delta Theta</p>
            </a>

            <a href="https://www.google.com" class="social-card" target="_blank">
                <img src="https://www.google.com/images/branding/googleg/1x/googleg_standard_color_128dp.png" alt="Google">
                <h3>Favorite Search Engine</h3>
                <p>Google Search</p>
            </a>

            <a href="http://www.arsenal.com/home" class="social-card" target="_blank">
                <img src="https://upload.wikimedia.org/wikipedia/en/5/53/Arsenal_FC.svg" alt="Arsenal FC">
                <h3>SMB, Mid-Market, Enterprise Software Sales</h3>
                <p> Enterprise Account Executive</p>
            </a>
        </div>

        <div class="email-section">
            <h2>Get in Touch</h2>
            <form class="email-form" action="mailto:your-email@unl.edu" method="post" enctype="text/plain">
                <input type="email" name="email" placeholder="Your email address" required>
                <button type="submit">Submit</button>
            </form>
        </div>

        <footer>
            <p>&copy; 2024 Rich Mazikani | University of Nebraska Lincoln</p>
        </footer>
    </div>
</body>
</html>
