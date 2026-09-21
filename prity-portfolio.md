Welcome to the index.html wiki!
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Prity Kumari | AI Data Annotator | AI Trainer | LLM Evaluator</title>

    <meta name="description"
          content="Prity Kumari - AI Data Annotator, AI Trainer, Hindi Language Evaluator and LLM Evaluation professional.">

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            font-family: Arial, Helvetica, sans-serif;
            line-height: 1.6;
            color: #1f2937;
            background: #f8fafc;
        }

        a {
            text-decoration: none;
        }

        .container {
            width: 90%;
            max-width: 1100px;
            margin: auto;
        }

        /* NAVBAR */

        nav {
            position: sticky;
            top: 0;
            z-index: 1000;
            background: #ffffff;
            border-bottom: 1px solid #e5e7eb;
        }

        .nav-container {
            max-width: 1100px;
            width: 90%;
            margin: auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 16px 0;
        }

        .logo {
            font-size: 22px;
            font-weight: bold;
            color: #111827;
        }

        .nav-links {
            display: flex;
            gap: 22px;
            list-style: none;
        }

        .nav-links a {
            color: #374151;
            font-weight: 500;
        }

        .nav-links a:hover {
            color: #2563eb;
        }

        /* HERO */

        .hero {
            min-height: 90vh;
            display: flex;
            align-items: center;
            background: linear-gradient(135deg, #eff6ff, #ffffff);
        }

        .hero-content {
            max-width: 800px;
        }

        .hero h1 {
            font-size: 52px;
            line-height: 1.1;
            margin-bottom: 15px;
            color: #111827;
        }

        .hero h2 {
            font-size: 24px;
            color: #2563eb;
            margin-bottom: 20px;
        }

        .hero p {
            font-size: 18px;
            color: #4b5563;
            margin-bottom: 28px;
            max-width: 720px;
        }

        .buttons {
            display: flex;
            gap: 12px;
            flex-wrap: wrap;
        }

        .btn {
            display: inline-block;
            padding: 12px 22px;
            border-radius: 8px;
            font-weight: bold;
            transition: 0.2s;
        }

        .btn-primary {
            background: #2563eb;
            color: white;
        }

        .btn-primary:hover {
            background: #1d4ed8;
        }

        .btn-secondary {
            background: white;
            color: #2563eb;
            border: 1px solid #2563eb;
        }

        .btn-secondary:hover {
            background: #eff6ff;
        }

        /* SECTIONS */

        section {
            padding: 75px 0;
        }

        .section-title {
            text-align: center;
            font-size: 32px;
            margin-bottom: 40px;
            color: #111827;
        }

        .section-title span {
            color: #2563eb;
        }

        /* ABOUT */

        .about {
            background: white;
        }

        .about-text {
            max-width: 850px;
            margin: auto;
            text-align: center;
            font-size: 17px;
            color: #4b5563;
        }

        /* SKILLS */

        .skills-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
            gap: 18px;
        }

        .skill-card {
            background: white;
            padding: 22px;
            border-radius: 10px;
            border: 1px solid #e5e7eb;
        }

        .skill-card h3 {
            margin-bottom: 8px;
            color: #111827;
        }

        .skill-card p {
            color: #6b7280;
            font-size: 14px;
        }

        /* EXPERIENCE */

        .experience {
            background: white;
        }

        .timeline {
            max-width: 850px;
            margin: auto;
        }

        .experience-item {
            border-left: 3px solid #2563eb;
            padding-left: 25px;
            margin-bottom: 35px;
        }

        .experience-item h3 {
            color: #111827;
            margin-bottom: 5px;
        }

        .experience-item .company {
            color: #2563eb;
            font-weight: bold;
            margin-bottom: 3px;
        }

        .experience-item .date {
            color: #6b7280;
            font-size: 14px;
            margin-bottom: 12px;
        }

        .experience-item ul {
            padding-left: 20px;
            color: #4b5563;
        }

        /* PROJECTS */

        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 22px;
        }

        .project-card {
            background: white;
            border: 1px solid #e5e7eb;
            border-radius: 12px;
            padding: 25px;
            transition: 0.2s;
        }

        .project-card:hover {
            transform: translateY(-4px);
            box-shadow: 0 10px 25px rgba(0,0,0,0.08);
        }

        .project-card h3 {
            margin-bottom: 10px;
            color: #111827;
        }

        .project-card p {
            color: #6b7280;
            font-size: 15px;
            margin-bottom: 15px;
        }

        .tags {
            display: flex;
            flex-wrap: wrap;
            gap: 7px;
        }

        .tag {
            background: #eff6ff;
            color: #1d4ed8;
            padding: 5px 9px;
            border-radius: 5px;
            font-size: 12px;
        }

        /* EDUCATION */

        .education {
            background: white;
        }

        .education-box {
            max-width: 800px;
            margin: auto;
            display: grid;
            gap: 15px;
        }

        .education-item {
            padding: 20px;
            border: 1px solid #e5e7eb;
            border-radius: 10px;
        }

        .education-item h3 {
            color: #111827;
        }

        .education-item p {
            color: #6b7280;
        }

        /* CONTACT */

        .contact {
            background: #111827;
            color: white;
            text-align: center;
        }

        .contact .section-title {
            color: white;
        }

        .contact p {
            color: #d1d5db;
            margin-bottom: 25px;
        }

        .contact-links {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 12px;
        }

        .contact-links a {
            color: white;
            border: 1px solid #4b5563;
            padding: 10px 17px;
            border-radius: 7px;
        }

        .contact-links a:hover {
            background: #2563eb;
            border-color: #2563eb;
        }

        /* FOOTER */

        footer {
            background: #030712;
            color: #9ca3af;
            text-align: center;
            padding: 20px;
            font-size: 14px;
        }

        /* MOBILE */

        @media (max-width: 700px) {

            .nav-links {
                display: none;
            }

            .hero h1 {
                font-size: 38px;
            }

            .hero h2 {
                font-size: 20px;
            }

            .hero p {
                font-size: 16px;
            }

            section {
                padding: 55px 0;
            }
        }
    </style>
</head>

<body>

<!-- NAVIGATION -->

<nav>
    <div class="nav-container">

        <div class="logo">
            Prity Kumari
        </div>

        <ul class="nav-links">
            <li><a href="#about">About</a></li>
            <li><a href="#skills">Skills</a></li>
            <li><a href="#experience">Experience</a></li>
            <li><a href="#projects">Projects</a></li>
            <li><a href="#education">Education</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>

    </div>
</nav>


<!-- HERO -->

<section class="hero">

    <div class="container hero-content">

        <h1>Hi, I'm Prity Kumari.</h1>

        <h2>
            AI Data Annotator • AI Trainer • LLM Evaluator
        </h2>

        <p>
            I work at the intersection of AI, language, data and quality evaluation.
            I have 5+ years of experience in AI/data annotation and research workflows,
            with experience in Hindi language evaluation, NLP datasets, prompt-based
            data creation and AI response review.
        </p>

        <div class="buttons">

            <a class="btn btn-primary"
               href="#projects">
                View My Projects
            </a>

            <a class="btn btn-secondary"
               href="Prity_Kumari_AI_Data_Annotator_Resume.pdf"
               target="_blank">
                View Resume
            </a>

        </div>

    </div>

</section>


<!-- ABOUT -->

<section id="about" class="about">

    <div class="container">

        <h2 class="section-title">
            About <span>Me</span>
        </h2>

        <p class="about-text">

            I am an AI/Data Annotation and Language Evaluation professional
            with experience supporting AI and NLP research projects.

            My experience includes AI data annotation, data cleaning,
            quality assurance, prompt-based data creation, language evaluation,
            contextual accuracy review, audio data preparation and AI-generated
            response evaluation.

            I have worked on AI and research projects at IIT Bombay and IIT Madras,
            including AI4Bharat/AI4 India-related work.

            <br><br>

            Currently, I am strengthening my skills in Python, SQL, Machine Learning,
            Generative AI, LLMs and Agentic AI with the long-term goal of moving
            into AI Engineering and Agentic AI roles.

        </p>

    </div>

</section>


<!-- SKILLS -->

<section id="skills">

    <div class="container">

        <h2 class="section-title">
            My <span>Skills</span>
        </h2>

        <div class="skills-grid">

            <div class="skill-card">
                <h3>AI & LLM</h3>
                <p>
                    LLM Evaluation, AI Response Evaluation,
                    Prompt Engineering, AI Training, RLHF concepts,
                    AI Quality Evaluation.
                </p>
            </div>

            <div class="skill-card">
                <h3>Data Annotation</h3>
                <p>
                    NLP Annotation, Classification, Data Labeling,
                    Data Cleaning, Validation, QA and Guideline Compliance.
                </p>
            </div>

            <div class="skill-card">
                <h3>Language Evaluation</h3>
                <p>
                    Hindi and English language evaluation,
                    grammar, fluency, contextual accuracy,
                    translation and code-mixing review.
                </p>
            </div>

            <div class="skill-card">
                <h3>Python & Data</h3>
                <p>
                    Python, SQL, MySQL, data cleaning,
                    data analysis, plotting and basic Machine Learning.
                </p>
            </div>

            <div class="skill-card">
                <h3>AI Research Data</h3>
                <p>
                    Emotion, sarcasm, bias, sentiment and
                    other NLP/research dataset annotation workflows.
                </p>
            </div>

            <div class="skill-card">
                <h3>Audio & Speech</h3>
                <p>
                    Audio clip cutting, preparation,
                    speech/language dataset support and Audacity.
                </p>
            </div>

        </div>

    </div>

</section>


<!-- EXPERIENCE -->

<section id="experience" class="experience">

    <div class="container">

        <h2 class="section-title">
            Professional <span>Experience</span>
        </h2>

        <div class="timeline">

            <div class="experience-item">

                <div class="company">
                    IIT Madras — AI4Bharat / AI4 India
                </div>

                <h3>
                    Senior Executive — AI Project / AI Prompt & Review Work
                </h3>

                <div class="date">
                    April 2026 – Present
                </div>

                <ul>
                    <li>
                        Support AI-related review and quality-check workflows
                        involving prompts, responses, language and context.
                    </li>

                    <li>
                        Perform prompt-based data creation and review for
                        AI/NLP workflows.
                    </li>

                    <li>
                        Evaluate relevance, clarity, correctness, consistency
                        and contextual fit of AI-generated content.
                    </li>

                    <li>
                        Apply project guidelines consistently and identify
                        ambiguous or low-quality data.
                    </li>
                </ul>

            </div>


            <div class="experience-item">

                <div class="company">
                    IIT Bombay
                </div>

                <h3>
                    Data Annotator / Annotation Engineer
                </h3>

                <div class="date">
                    September 2021 – October 2025
                </div>

                <ul>

                    <li>
                        Worked with research teams and PhD students
                        on AI/NLP datasets.
                    </li>

                    <li>
                        Performed annotation, labeling, cleaning,
                        validation and quality review.
                    </li>

                    <li>
                        Worked on emotion, sarcasm, bias and
                        mental-health-related language datasets.
                    </li>

                    <li>
                        Created and reviewed AI/prompt-based data.
                    </li>

                    <li>
                        Performed audio clip cutting and preparation
                        for language and speech datasets.
                    </li>

                    <li>
                        Contributed to the Half-Truth dataset.
                    </li>

                </ul>

            </div>


            <div class="experience-item">

                <div class="company">
                    Sanskrit Shabdamitra / IndoWordNet Project — IIT Bombay
                </div>

                <h3>
                    Web Developer / Data & Language Project Support
                </h3>

                <div class="date">
                    April 2023 – October 2023
                </div>

                <ul>

                    <li>
                        Supported web and language-data workflows
                        involving IndoWordNet resources.
                    </li>

                    <li>
                        Worked with audio-visual content and
                        grammatical-property related data.
                    </li>

                </ul>

            </div>

        </div>

    </div>

</section>


<!-- PROJECTS -->

<section id="projects">

    <div class="container">

        <h2 class="section-title">
            Featured <span>Projects</span>
        </h2>

        <div class="projects-grid">


            <div class="project-card">

                <h3>
                    Hindi LLM Evaluation
                </h3>

                <p>
                    Evaluation of AI-generated responses for grammar,
                    fluency, relevance, contextual accuracy, tone and
                    instruction following.
                </p>

                <div class="tags">
                    <span class="tag">LLM</span>
                    <span class="tag">Hindi</span>
                    <span class="tag">Evaluation</span>
                    <span class="tag">NLP</span>
                </div>

            </div>


            <div class="project-card">

                <h3>
                    AI Dataset Annotation
                </h3>

                <p>
                    Annotation and quality validation of AI/NLP datasets,
                    including classification, labeling, cleaning and
                    ambiguous-case review.
                </p>

                <div class="tags">
                    <span class="tag">NLP</span>
                    <span class="tag">Annotation</span>
                    <span class="tag">QA</span>
                    <span class="tag">AI</span>
                </div>

            </div>


            <div class="project-card">

                <h3>
                    Emotion & Sentiment Dataset
                </h3>

                <p>
                    Research-data annotation involving emotion,
                    sentiment and language-related classification.
                </p>

                <div class="tags">
                    <span class="tag">Python</span>
                    <span class="tag">NLP</span>
                    <span class="tag">Classification</span>
                </div>

            </div>


            <div class="project-card">

                <h3>
                    Bias & Sarcasm Dataset
                </h3>

                <p>
                    AI research annotation involving bias, sarcasm
                    and contextual interpretation of language.
                </p>

                <div class="tags">
                    <span class="tag">AI</span>
                    <span class="tag">NLP</span>
                    <span class="tag">Annotation</span>
                </div>

            </div>


            <div class="project-card">

                <h3>
                    Coder Dataset Analysis
                </h3>

                <p>
                    Data analysis projects involving Delhi and Bangalore
                    coder datasets, data cleaning and exploratory analysis.
                </p>

                <div class="tags">
                    <span class="tag">Python</span>
                    <span class="tag">Data Analysis</span>
                    <span class="tag">Pandas</span>
                </div>

            </div>


            <div class="project-card">

                <h3>
                    AI Prompt-Based Data Creation
                </h3>

                <p>
                    Creation and review of structured AI examples using
                    prompts, guidelines and contextual requirements.
                </p>

                <div class="tags">
                    <span class="tag">Prompt Engineering</span>
                    <span class="tag">GenAI</span>
                    <span class="tag">LLM</span>
                </div>

            </div>


        </div>

    </div>

</section>


<!-- FUTURE LEARNING -->

<section>

    <div class="container">

        <h2 class="section-title">
            Currently <span>Learning</span>
        </h2>

        <div class="skills-grid">

            <div class="skill-card">
                <h3>Machine Learning</h3>
                <p>
                    Supervised learning, unsupervised learning,
                    model evaluation and practical ML projects.
                </p>
            </div>

            <div class="skill-card">
                <h3>Generative AI</h3>
                <p>
                    LLMs, embeddings, vector databases,
                    RAG and AI application development.
                </p>
            </div>

            <div class="skill-card">
                <h3>Agentic AI</h3>
                <p>
                    AI agents, tool calling, workflows,
                    automation and multi-step AI systems.
                </p>
            </div>

            <div class="skill-card">
                <h3>AI Engineering</h3>
                <p>
                    Python development, APIs, GitHub,
                    deployment and production-oriented AI applications.
                </p>
            </div>

        </div>

    </div>

</section>


<!-- EDUCATION -->

<section id="education" class="education">

    <div class="container">

        <h2 class="section-title">
            Education & <span>Learning</span>
        </h2>

        <div class="education-box">

            <div class="education-item">

                <h3>
                    Master’s — IGNOU
                </h3>

                <p>
                    Distance Education
                </p>

            </div>


            <div class="education-item">

                <h3>
                    Bachelor of Computer Applications (BCA)
                </h3>

                <p>
                    University of Mysore
                </p>

            </div>


            <div class="education-item">

                <h3>
                    The Ultimate Job Ready Data Science Course
                </h3>

                <p>
                    Code With Harry — Ongoing
                </p>

            </div>

        </div>

    </div>

</section>


<!-- CONTACT -->

<section id="contact" class="contact">

    <div class="container">

        <h2 class="section-title">
            Let's <span>Connect</span>
        </h2>

        <p>
            I am open to AI Data Annotation, AI Trainer,
            LLM Evaluation, Hindi Language Evaluation,
            Data Analyst and entry-level AI/ML opportunities.
        </p>

        <div class="contact-links">

            <a href="mailto:pritysinghseniorex@gmail.com">
                Email
            </a>

            <a href="https://github.com/ashuprit"
               target="_blank">
                GitHub
            </a>

            <!-- Replace the URL below with your LinkedIn profile -->
            <a href="#"
               onclick="alert('Add your LinkedIn profile URL here.'); return false;">
                LinkedIn
            </a>

        </div>

    </div>

</section>


<!-- FOOTER -->

<footer>

    © 2026 Prity Kumari. All rights reserved.

</footer>


</body>
</html>
```
