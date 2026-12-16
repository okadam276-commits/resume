<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Omkar Kadam | Resume & Portfolio</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- FontAwesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <!-- Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    body { font-family: 'Inter', sans-serif; }
    @media print {
      .no-print { display: none !important; }
      body { background: white; color: black; }
      .resume-container { box-shadow: none !important; max-width: 100% !important; margin: 0 !important; padding: 0 !important; border: none !important; }
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 min-h-screen">

  <!-- TOP ADMIN BAR (Visible ONLY to Omkar when logged in) -->
  <div id="admin-bar" class="no-print bg-slate-900 text-white px-4 py-2.5 flex justify-between items-center hidden sticky top-0 z-50 shadow-md">
    <div class="flex items-center gap-2">
      <span class="inline-block w-2.5 h-2.5 bg-emerald-500 rounded-full animate-pulse"></span>
      <span class="text-sm font-semibold tracking-wide">Owner Editing Mode Active</span>
      <span class="text-xs text-slate-400 bg-slate-800 px-2 py-0.5 rounded" id="admin-email">okadam276@gmail.com</span>
    </div>
    <div class="flex gap-2">
      <button id="btn-save" onclick="saveResume()" class="bg-emerald-600 hover:bg-emerald-500 text-xs text-white font-bold py-1.5 px-4 rounded shadow flex items-center gap-1.5 transition">
        <i class="fa-solid fa-cloud-arrow-up"></i> Save Changes
      </button>
      <button id="btn-logout" onclick="logout()" class="bg-rose-600 hover:bg-rose-500 text-xs text-white font-medium py-1.5 px-3 rounded transition">
        Sign Out
      </button>
    </div>
  </div>

  <!-- FLOATING ADMIN LOGIN BUTTON -->
  <div class="no-print fixed bottom-6 right-6 z-50">
    <button id="btn-admin-login" onclick="loginWithGoogle()" class="bg-indigo-600 hover:bg-indigo-700 text-white font-semibold py-3 px-5 rounded-full shadow-lg flex items-center gap-2 transition duration-200">
      <i class="fa-solid fa-lock"></i>
      <span id="login-btn-text">Owner Login</span>
    </button>
  </div>

  <!-- MAIN RESUME CONTAINER -->
  <main class="max-w-4xl mx-auto my-8 px-4 sm:px-6 lg:px-8">
    
    <!-- Action / Export Header -->
    <div class="no-print flex justify-between items-center mb-4">
      <div class="flex items-center gap-2 text-xs text-slate-500">
        <span class="w-2 h-2 rounded-full bg-emerald-500"></span>
        <span>Public View • Editable only by Omkar Kadam</span>
      </div>
      <button onclick="window.print()" class="bg-white hover:bg-slate-100 text-slate-700 border border-slate-300 font-medium text-sm py-2 px-4 rounded-lg shadow-sm flex items-center gap-2 transition duration-150">
        <i class="fa-solid fa-file-pdf text-rose-500"></i> Download PDF / Print Resume
      </button>
    </div>

    <div class="resume-container bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
      
      <!-- HERO / HEADER -->
      <div class="bg-slate-900 text-white p-8 sm:p-12">
        <div class="flex flex-col sm:flex-row gap-6 items-center sm:items-start justify-between">
          <div class="text-center sm:text-left flex-1">
            <h1 id="res-name" contenteditable="false" class="text-3xl sm:text-4xl font-extrabold tracking-tight outline-none focus:ring-2 focus:ring-indigo-400 p-1 rounded">OMKAR KADAM</h1>
            <p id="res-title" contenteditable="false" class="text-lg text-indigo-300 font-medium mt-1 outline-none focus:ring-2 focus:ring-indigo-400 p-1 rounded">B.Sc. Computer Applications | Data Science & Agentic AI</p>
            
            <!-- Profile / Summary -->
            <p id="res-bio" contenteditable="false" class="text-slate-300 text-sm mt-4 max-w-2xl leading-relaxed outline-none focus:ring-2 focus:ring-indigo-400 p-1 rounded">
              Motivated Bachelor of Science in Computer Applications (B.Sc. CA) student with practical training in Data Science, Python, Web Development, and Agentic AI. Looking forward to applying strong programming, analytical, and software development skills in my first professional role.
            </p>
          </div>
          
          <!-- Avatar / Initials Circle -->
          <div class="w-24 h-24 bg-indigo-600/20 border-2 border-indigo-400/40 rounded-full flex items-center justify-center shrink-0">
            <span class="text-3xl font-bold text-indigo-200">OK</span>
          </div>
        </div>

        <!-- Contact Badges -->
        <div class="mt-8 pt-6 border-t border-slate-800 grid grid-cols-1 sm:grid-cols-2 md:grid-cols-4 gap-4 text-xs text-slate-300">
          <div class="flex items-center gap-2">
            <i class="fa-solid fa-phone text-indigo-400 w-4 text-center"></i>
            <span id="res-phone" contenteditable="false" class="outline-none focus:ring-2 focus:ring-indigo-400">+91-9405360367</span>
          </div>
          <div class="flex items-center gap-2">
            <i class="fa-solid fa-envelope text-indigo-400 w-4 text-center"></i>
            <span id="res-email" contenteditable="false" class="outline-none focus:ring-2 focus:ring-indigo-400">okadam276@gmail.com</span>
          </div>
          <div class="flex items-center gap-2">
            <i class="fa-solid fa-location-dot text-indigo-400 w-4 text-center"></i>
            <span id="res-location" contenteditable="false" class="outline-none focus:ring-2 focus:ring-indigo-400">Pimpri, Pune, Maharashtra, India</span>
          </div>
          <div class="flex items-center gap-2">
            <i class="fa-brands fa-linkedin text-indigo-400 w-4 text-center"></i>
            <a id="res-linkedin-link" href="https://linkedin.com/in/omkar-kadam-208093354" target="_blank" class="hover:text-white transition">
              <span id="res-linkedin" contenteditable="false" class="outline-none focus:ring-2 focus:ring-indigo-400">linkedin.com/in/omkar-kadam-208093354</span>
            </a>
          </div>
        </div>
      </div>

      <!-- MAIN CONTENT -->
      <div class="p-8 sm:p-12 grid grid-cols-1 md:grid-cols-3 gap-8">
        
        <!-- LEFT / MAIN COLUMN -->
        <div class="md:col-span-2 space-y-8">
          
          <!-- CERTIFICATION & TRAINING -->
          <section>
            <h2 class="text-lg font-bold text-slate-900 border-b border-slate-200 pb-2 mb-4 flex items-center gap-2">
              <i class="fa-solid fa-award text-indigo-600"></i> Certification & Training
            </h2>
            <div class="bg-indigo-50/50 border border-indigo-100 rounded-xl p-5 mb-6">
              <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-1 mb-3">
                <h3 class="font-bold text-slate-800 text-base" id="cert-title" contenteditable="false">Data Science with Agentic AI</h3>
                <span class="text-xs font-semibold text-indigo-700 bg-indigo-100 px-2.5 py-1 rounded" id="cert-duration" contenteditable="false">6 Months | Practical & Projects</span>
              </div>
              <p class="text-sm font-medium text-slate-600 mb-3" id="cert-provider" contenteditable="false">Teknowell EduTech</p>
              
              <ul class="space-y-3.5 text-sm text-slate-600" id="cert-details">
                <li class="flex gap-2">
                  <span class="text-indigo-500 mt-1">•</span>
                  <div contenteditable="false" class="outline-none focus:ring-1 focus:ring-indigo-400">
                    <strong>Python & Web Frameworks:</strong> Built modular applications using Core & Advanced Python (OOP, decorators, generators, regex, JSON/CSV handling) and developed RESTful APIs with Django, Flask, and FastAPI.
                  </div>
                </li>
                <li class="flex gap-2">
                  <span class="text-indigo-500 mt-1">•</span>
                  <div contenteditable="false" class="outline-none focus:ring-1 focus:ring-indigo-400">
                    <strong>Data Analytics & Visualization:</strong> Cleaned, sorted, and migrated datasets using NumPy, Pandas, and Advanced Excel; created interactive dashboards with Power BI (DAX, 30+ chart types), Streamlit, Plotly, Matplotlib, and Seaborn.
                  </div>
                </li>
                <li class="flex gap-2">
                  <span class="text-indigo-500 mt-1">•</span>
                  <div contenteditable="false" class="outline-none focus:ring-1 focus:ring-indigo-400">
                    <strong>Database Management:</strong> Applied relational database fundamentals to design tables, manage relationships, and write SQL queries with joins.
                  </div>
                </li>
                <li class="flex gap-2">
                  <span class="text-indigo-500 mt-1">•</span>
                  <div contenteditable="false" class="outline-none focus:ring-1 focus:ring-indigo-400">
                    <strong>Machine Learning & Deep Learning:</strong> Implemented supervised, unsupervised, semi-supervised, and reinforcement learning algorithms alongside deep learning (ANN, RNN, CNN) and NLP projects.
                  </div>
                </li>
                <li class="flex gap-2">
                  <span class="text-indigo-500 mt-1">•</span>
                  <div contenteditable="false" class="outline-none focus:ring-1 focus:ring-indigo-400">
                    <strong>Generative & Agentic AI:</strong> Applied AI theory, Generative AI, and Agentic AI concepts to design intelligent, automated solutions.
                  </div>
                </li>
              </ul>
            </div>
          </section>

          <!-- EDUCATION -->
          <section>
            <h2 class="text-lg font-bold text-slate-900 border-b border-slate-200 pb-2 mb-4 flex items-center gap-2">
              <i class="fa-solid fa-graduation-cap text-indigo-600"></i> Education
            </h2>
            <div class="space-y-6" id="edu-list">
              <div class="edu-item border-l-2 border-indigo-200 pl-4 py-1">
                <div class="flex justify-between items-start">
                  <h3 class="font-bold text-slate-800 text-sm" contenteditable="false">Bachelor of Science in Computer Applications (B.Sc. CA)</h3>
                  <span class="text-xs font-semibold text-slate-500 bg-slate-100 px-2 py-0.5 rounded" contenteditable="false">Currently Pursuing</span>
                </div>
                <p class="text-sm text-indigo-600 font-medium" contenteditable="false">Dr. D. Y. Patil ACS College, Pimpri</p>
                <p class="text-xs text-slate-500 mt-1" contenteditable="false">Developing knowledge and skills in computer applications, programming basics, and application-oriented IT subjects.</p>
              </div>

              <div class="edu-item border-l-2 border-slate-200 pl-4 py-1">
                <div class="flex justify-between items-start">
                  <h3 class="font-bold text-slate-800 text-sm" contenteditable="false">Higher Secondary Certificate (12th)</h3>
                  <span class="text-xs font-semibold text-slate-500 bg-slate-100 px-2 py-0.5 rounded" contenteditable="false">Feb 2024</span>
                </div>
                <p class="text-sm text-indigo-600 font-medium" contenteditable="false">SVJC, Chatori, Parbhani</p>
                <p class="text-xs text-slate-500 mt-1" contenteditable="false">Secured 80.83%</p>
              </div>

              <div class="edu-item border-l-2 border-slate-200 pl-4 py-1">
                <div class="flex justify-between items-start">
                  <h3 class="font-bold text-slate-800 text-sm" contenteditable="false">Secondary School Certificate (10th)</h3>
                  <span class="text-xs font-semibold text-slate-500 bg-slate-100 px-2 py-0.5 rounded" contenteditable="false">Mar 2022</span>
                </div>
                <p class="text-sm text-indigo-600 font-medium" contenteditable="false">Ankur Bal Vikas Kendra, Latur</p>
                <p class="text-xs text-slate-500 mt-1" contenteditable="false">Secured an outstanding score of 94.60%</p>
              </div>
            </div>
          </section>

          <!-- TECHNICAL INTERESTS -->
          <section>
            <h2 class="text-lg font-bold text-slate-900 border-b border-slate-200 pb-2 mb-3 flex items-center gap-2">
              <i class="fa-solid fa-lightbulb text-indigo-600"></i> Technical Interests
            </h2>
            <p id="tech-interests" contenteditable="false" class="text-sm text-slate-600 leading-relaxed outline-none focus:ring-2 focus:ring-indigo-400 p-1 rounded">
              Actively interested in Data Science, Agentic AI, web development, and software development, with a strong commitment to learning new technologies and tools.
            </p>
          </section>
        </div>

        <!-- RIGHT COLUMN -->
        <div class="space-y-8">
          
          <!-- TECHNICAL SKILLS -->
          <section>
            <h2 class="text-lg font-bold text-slate-900 border-b border-slate-200 pb-2 mb-4 flex items-center gap-2">
              <i class="fa-solid fa-laptop-code text-indigo-600"></i> Computer & Technical Skills
            </h2>
            
            <div class="space-y-4" id="skills-section">
              <div>
                <h3 class="text-xs font-bold text-slate-500 uppercase tracking-wider mb-2">Programming & Frameworks</h3>
                <div class="flex flex-wrap gap-1.5">
                  <span class="text-xs bg-slate-100 border border-slate-200 text-slate-700 px-2.5 py-1 rounded-md font-medium">Python (Core & Advanced)</span>
                  <span class="text-xs bg-slate-100 border border-slate-200 text-slate-700 px-2.5 py-1 rounded-md font-medium">OOP</span>
                  <span class="text-xs bg-slate-100 border border-slate-200 text-slate-700 px-2.5 py-1 rounded-md font-medium">Django</span>
                  <span class="text-xs bg-slate-100 border border-slate-200 text-slate-700 px-2.5 py-1 rounded-md font-medium">Flask</span>
                  <span class="text-xs bg-slate-100 border border-slate-200 text-slate-700 px-2.5 py-1 rounded-md font-medium">FastAPI</span>
                  <span class="text-xs bg-slate-100 border border-slate-200 text-slate-700 px-2.5 py-1 rounded-md font-medium">RESTful APIs</span>
                </div>
              </div>

              <div>
                <h3 class="text-xs font-bold text-slate-500 uppercase tracking-wider mb-2">Data Analytics & BI</h3>
                <div class="flex flex-wrap gap-1.5">
                  <span class="text-xs bg-slate-100 border border-slate-200 text-slate-700 px-2.5 py-1 rounded-md font-medium">NumPy</span>
                  <span class="text-xs bg-slate-100 border border-slate-200 text-slate-700 px-2.5 py-1 rounded-md font-medium">Pandas</span>
                  <span class="text-xs bg-slate-100 border border-slate-200 text-slate-700 px-2.5 py-1 rounded-md font-medium">Matplotlib</span>
                  <span class="text-xs bg-slate-100 border border-slate-200 text-slate-700 px-2.5 py-1 rounded-md font-medium">Seaborn</span>
                  <span class="text-xs bg-slate-100 border border-slate-200 text-slate-700 px-2.5 py-1 rounded-md font-medium">Plotly</span>
                  <span class="text-xs bg-slate-100 border border-slate-200 text-slate-700 px-2.5 py-1 rounded-md font-medium">Streamlit</span>
                  <span class="text-xs bg-slate-100 border border-slate-200 text-slate-700 px-2.5 py-1 rounded-md font-medium">Power BI (DAX)</span>
                  <span class="text-xs bg-slate-100 border border-slate-200 text-slate-700 px-2.5 py-1 rounded-md font-medium">Advanced Excel</span>
                </div>
              </div>

              <div>
                <h3 class="text-xs font-bold text-slate-500 uppercase tracking-wider mb-2">Databases & AI/ML</h3>
                <div class="flex flex-wrap gap-1.5">
                  <span class="text-xs bg-slate-100 border border-slate-200 text-slate-700 px-2.5 py-1 rounded-md font-medium">SQL</span>
                  <span class="text-xs bg-slate-100 border border-slate-200 text-slate-700 px-2.5 py-1 rounded-md font-medium">Relational Databases</span>
                  <span class="text-xs bg-slate-100 border border-slate-200 text-slate-700 px-2.5 py-1 rounded-md font-medium">Machine Learning</span>
                  <span class="text-xs bg-slate-100 border border-slate-200 text-slate-700 px-2.5 py-1 rounded-md font-medium">Deep Learning (ANN, RNN, CNN)</span>
                  <span class="text-xs bg-slate-100 border border-slate-200 text-slate-700 px-2.5 py-1 rounded-md font-medium">NLP</span>
                  <span class="text-xs bg-slate-100 border border-slate-200 text-slate-700 px-2.5 py-1 rounded-md font-medium">Generative AI</span>
                  <span class="text-xs bg-slate-100 border border-slate-200 text-slate-700 px-2.5 py-1 rounded-md font-medium">Agentic AI</span>
                </div>
              </div>

              <div>
                <h3 class="text-xs font-bold text-slate-500 uppercase tracking-wider mb-2">Office & Core IT</h3>
                <div class="flex flex-wrap gap-1.5">
                  <span class="text-xs bg-slate-100 border border-slate-200 text-slate-700 px-2.5 py-1 rounded-md font-medium">MS-CIT Certified</span>
                  <span class="text-xs bg-slate-100 border border-slate-200 text-slate-700 px-2.5 py-1 rounded-md font-medium">Tally</span>
                  <span class="text-xs bg-slate-100 border border-slate-200 text-slate-700 px-2.5 py-1 rounded-md font-medium">Spreadsheets</span>
                  <span class="text-xs bg-slate-100 border border-slate-200 text-slate-700 px-2.5 py-1 rounded-md font-medium">Slide Presentations</span>
                  <span class="text-xs bg-slate-100 border border-slate-200 text-slate-700 px-2.5 py-1 rounded-md font-medium">English Typing (30-40 WPM)</span>
                </div>
              </div>
            </div>
          </section>

          <!-- LANGUAGES -->
          <section>
            <h2 class="text-lg font-bold text-slate-900 border-b border-slate-200 pb-2 mb-3 flex items-center gap-
