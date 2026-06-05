<!DOCTYPE html>
<html lang="km">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>រមណីយដ្ឋានប្រវត្តិសាស្ត្រ ភ្នំបុរី</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Khmer&family=Moul&display=swap');

        body {
            font-family: 'Khmer', sans-serif;
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            background-color: #f4f4f9;
            color: #333;
            line-height: 1.8;
        }

        /* Header & Navigation */
        header {
            background-color: #1b4d3e;
            color: white;
            padding: 20px 0;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }

        .nav-container {
            width: 85%;
            margin: auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-family: 'Moul', serif;
            font-size: 24px;
            color: #f1c40f;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin-left: 20px;
            font-weight: bold;
            transition: 0.3s;
        }

        nav a:hover {
            color: #f1c40f;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0, 0, 0, 0.6), rgba(0, 0, 0, 0.6)), url('https://images.unsplash.com/photo-1507525428034-b723cf961d3e?ixlib=rb-1.2.1&auto=format&fit=crop&w=1353&q=80') no-repeat center center/cover;
            /* ចំណាំ៖ បងអាចប្ដូរ Link រូបភាពខាងលើទៅជារូបភាពភ្នំបុរីពិតប្រាកដបាន */
            height: 70vh;
            display: flex;
            justify-content: center;
            align-items: center;
            text-align: center;
            color: white;
        }

        .hero-content h1 {
            font-family: 'Moul', serif;
            font-size: 45px;
            color: #f1c40f;
            margin-bottom: 20px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.8);
        }

        .hero-content p {
            font-size: 20px;
            max-width: 600px;
            margin: auto;
            text-shadow: 1px 1px 3px rgba(0,0,0,0.8);
        }

        /* Main Content Sections */
        .container {
            width: 85%;
            margin: 40px auto;
        }

        section {
            padding: 40px 20px;
            background: white;
            margin-bottom: 30px;
            border-radius: 8px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
        }

        h2 {
            font-family: 'Moul', serif;
            color: #1b4d3e;
            border-bottom: 3px solid #f1c40f;
            padding-bottom: 10px;
            margin-top: 0;
        }

        /* Card Layout for Highlights */
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
            margin-top: 25px;
        }

        .card {
            background: #fafafa;
            padding: 20px;
            border-left: 5px solid #1b4d3e;
            border-radius: 4px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.05);
        }

        .card h3 {
            color: #1b4d3e;
            margin-top: 0;
        }

        /* Footer */
        footer {
            background-color: #11332a;
            color: white;
            text-align: center;
            padding: 20px 0;
            margin-top: 50px;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .nav-container {
                flex-direction: column;
            }
            nav {
                margin-top: 15px;
            }
            nav a {
                margin: 0 10px;
            }
            .hero-content h1 {
                font-size: 30px;
            }
        }
    </style>
</head>
<body>

    <header>
        <div class="nav-container">
            <div class="logo">ភ្នំបុរី</div>
            <nav>
                <a href="#history">ប្រវត្តិសាស្ត្រ</a>
                <a href="#attraction">ចំណុចទាក់ទាញ</a>
                <a href="#location">ទីតាំងភូមិសាស្ត្រ</a>
            </nav>
        </div>
    </header>

    <div class="hero">
        <div class="hero-content">
            <h1>ស្វាគមន៍មកកាន់ ភ្នំបុរី</h1>
            <p>ដែនដីអរិយធម៌ចំណាស់ នៃអាណាចក្រភ្នំ (ហ្វូណន)</p>
        </div>
    </div>

    <div class="container">

        <section id="history">
            <h2>ប្រវត្តិនៃភ្នំបុរី</h2>
            <p>ភ្នំបុរី គឺជារមណីយដ្ឋានវប្បធម៌ប្រវត្តិសាស្ត្រមួយដ៏មានសារៈសំខាន់ ដែលស្ថិតនៅក្នុងស្រុកអង្គរបុរី ខេត្តតាកែវ។ តំបន់នេះត្រូវបានគេជឿជាក់ថាជាផ្នែកមួយនៃរាជធានីចាស់របស់អាណាចក្រភ្នំ (ហ្វូណន) ដែលជា棲息ដ្ឋានដំបូងបង្អស់នៃប្រវត្តិសាស្ត្រខ្មែរ។ នៅលើភ្នំនេះមានបន្សល់ទុកនូវប្រាសាទបុរាណ ស្លាកស្នាមវប្បធម៌ និងរូងភ្នំប្រវត្តិសាស្ត្រជាច្រើន។</p>
        </section>

        <section id="attraction">
            <h2>ចំណុចទាក់ទាញភ្ញៀវទេសចរ</h2>
            <div class="grid">
                <div class="card">
                    <h3>ប្រាសាទភ្នំបុរី</h3>
                    <p>ជាប្រាសាទបុរាណដែលកសាងឡើងអំពីឥដ្ឋ និងថ្មភក់ ស្ថិតនៅលើកំពូលភ្នំ បន្សល់ទុកតាំងពីសម័យមុនអង្គរ។</p>
                </div>
                <div class="card">
                    <h3>រូងភ្នំធម្មជាតិ</h3>
                    <p>មានរូងភ្នំជាច្រើនដែលទាក់ទងនឹងរឿងព្រេងនិទានខ្មែរ និងជាកន្លែងគោរពបូជាខាងសាសនាយ៉ាងស័ក្តិសិទ្ធិ។</p>
                </div>
                <div class="card">
                    <h3>ទស្សនីយភាពធម្មជាតិ</h3>
                    <p>ពីលើកំពូលភ្នំ ភ្ញៀវទេសចរអាចមើលឃើញទិដ្ឋភាពវាលស្រែខៀវស្រងាត់ និងបណ្តាញផ្លូវទឹកព្រែកជីកបុរាណយ៉ាងស្រស់ស្អាត។</p>
                </div>
            </div>
        </section>

        <section id="location">
            <h2>ទីតាំងភូមិសាស្ត្រ</h2>
            <p>ភ្នំបុរី មានទីតាំងស្ថិតនៅឃុំគោកធ្លក ស្រុកអង្គរបុរី ខេត្តតាកែវ។ បងប្អូនអាចធ្វើដំណើរទៅកាន់ទីនោះបានតាមផ្លូវគោក ឬតាមផ្លូវទឹក (ជិះទូក/កាណូតពីទីរួមខេត្តតាកែវ តាមព្រែកជីកបុរាណ) ដែលនឹងផ្តល់នូវបទពិសោធន៍ធ្វើដំណើរកម្សាន្តដ៏ជក់ចិត្ត។</p>
        </section>

    </div>

    <footer>
        <p>&copy; 2026 រក្សាសិទ្ធិគ្រប់យ៉ាងដោយ គេហទំព័រភ្នំបុរី | បង្កើតឡើងដោយក្តីស្រឡាញ់</p>
    </footer>

</body>
</html>
