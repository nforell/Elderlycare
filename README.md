# Elderlycare
Geriatric care website
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Senior Bridge | Wellness & Tech Concierge</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap');
        body { font-family: 'Inter', sans-serif; scroll-behavior: smooth; }
        .glass { background: rgba(255, 255, 255, 0.7); backdrop-filter: blur(10px); border: 1px solid rgba(255, 255, 255, 0.2); }
        .gradient-text { background: linear-gradient(135deg, #2563eb, #7c3aed); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
        .hover-card:hover { transform: translateY(-5px); transition: all 0.3s ease; }
    </style>
</head>
<body class="bg-slate-50 text-slate-900">

    <!-- Navigation -->
    <nav class="fixed w-full z-50 glass px-6 py-4 flex justify-between items-center">
        <div class="text-2xl font-bold gradient-text">SENIOR BRIDGE</div>
        <div class="hidden md:flex space-x-8 font-medium">
            <a href="#services" class="hover:text-blue-600">Services</a>
            <a href="#compliance" class="hover:text-blue-600">The RN Advantage</a>
            <a href="#contact" class="px-5 py-2 bg-blue-600 text-white rounded-full hover:bg-blue-700 transition">Get Started</a>
        </div>
    </nav>

    <!-- Hero Section -->
    <header class="pt-32 pb-20 px-6 max-w-7xl mx-auto flex flex-col md:flex-row items-center">
        <div class="md:w-1/2 space-y-6">
            <h1 class="text-5xl md:text-7xl font-bold leading-tight">
                Empowering Seniors through <span class="gradient-text">Care & Tech.</span>
            </h1>
            <p class="text-xl text-slate-600 max-w-lg">
                Non-medical home visits that bridge the gap between digital connection and daily wellness. Backed by clinical RN expertise.
            </p>
            <div class="flex space-x-4">
                <a href="#contact" class="px-8 py-4 bg-slate-900 text-white rounded-xl font-semibold hover:shadow-lg transition">Book an Intake</a>
                <a href="#services" class="px-8 py-4 border border-slate-300 rounded-xl font-semibold hover:bg-slate-100 transition">View Services</a>
            </div>
        </div>
        <div class="md:w-1/2 mt-12 md:mt-0 relative">
            <div class="w-full h-96 bg-blue-100 rounded-3xl overflow-hidden shadow-2xl flex items-center justify-center">
                <!-- Placeholder for actual photography -->
                <i class="fa-solid fa-house-chimney-medical text-9xl text-blue-300"></i>
            </div>
        </div>
    </header>

    <!-- Interactive Services Grid -->
    <section id="services" class="py-20 bg-white px-6">
        <div class="max-w-7xl mx-auto text-center mb-16">
            <h2 class="text-3xl font-bold mb-4">Our Three Pillars</h2>
            <p class="text-slate-500">A holistic approach to aging-in-place.</p>
        </div>
        
        <div class="max-w-7xl mx-auto grid grid-cols-1 md:grid-cols-3 gap-8">
            <!-- Pillar 1 -->
            <div class="p-8 rounded-3xl bg-slate-50 border border-slate-100 hover-card">
                <div class="w-12 h-12 bg-blue-600 text-white rounded-lg flex items-center justify-center mb-6">
                    <i class="fa-solid fa-laptop-code text-xl"></i>
                </div>
                <h3 class="text-xl font-bold mb-3">The Connector</h3>
                <p class="text-slate-600">Smart home setup, iPad training, and scam protection to keep families connected safely.</p>
            </div>
            <!-- Pillar 2 -->
            <div class="p-8 rounded-3xl bg-slate-50 border border-slate-100 hover-card">
                <div class="w-12 h-12 bg-purple-600 text-white rounded-lg flex items-center justify-center mb-6">
                    <i class="fa-solid fa-heart-pulse text-xl"></i>
                </div>
                <h3 class="text-xl font-bold mb-3">The Guardian</h3>
                <p class="text-slate-600">Wellness checks, nutrition audits, and mobility support designed by our clinical RN advisor.</p>
            </div>
            <!-- Pillar 3 -->
            <div class="p-8 rounded-3xl bg-slate-50 border border-slate-100 hover-card">
                <div class="w-12 h-12 bg-emerald-600 text-white rounded-lg flex items-center justify-center mb-6">
                    <i class="fa-solid fa-book-open text-xl"></i>
                </div>
                <h3 class="text-xl font-bold mb-3">The Archivist</h3>
                <p class="text-slate-600">Capturing life stories and preserving memories using AI-assisted transcription and organization.</p>
            </div>
        </div>
    </section>

    <!-- The RN Advantage Section -->
    <section id="compliance" class="py-20 bg-slate-900 text-white overflow-hidden relative">
        <div class="max-w-7xl mx-auto px-6 flex flex-col md:flex-row items-center">
            <div class="md:w-1/2 z-10">
                <span class="text-blue-400 font-bold tracking-widest uppercase text-sm">Professional Integrity</span>
                <h2 class="text-4xl font-bold mt-4 mb-6">Clinical Oversight, <br>Personal Touch.</h2>
                <p class="text-slate-400 text-lg mb-8 leading-relaxed">
                    While we focus on non-medical companion care, our systems and safety audits are overseen by a Registered Nurse. This ensures your loved one receives professional-grade wellness monitoring without the clinical atmosphere.
                </p>
                <ul class="space-y-4">
                    <li class="flex items-center space-x-3 italic text-slate-300">
                        <i class="fa-solid fa-check-circle text-blue-500"></i>
                        <span>Custom Wellness Checklists designed by an RN</span>
                    </li>
                    <li class="flex items-center space-x-3 italic text-slate-300">
                        <i class="fa-solid fa-check-circle text-blue-500"></i>
                        <span>Direct triage path if medical needs are detected</span>
                    </li>
                </ul>
            </div>
            <div class="md:w-1/2 mt-12 md:mt-0 md:pl-20">
                <div class="glass p-10 rounded-3xl text-slate-900">
                    <div class="flex items-center space-x-4 mb-6">
                        <div class="w-16 h-16 bg-slate-200 rounded-full"></div>
                        <div>
                            <h4 class="font-bold">John Forell, RN</h4>
                            <p class="text-sm text-slate-500">Clinical Advisor</p>
                        </div>
                    </div>
                    <p class="italic text-slate-600">"We bridge the gap between basic companionship and medical necessity, ensuring safety at every step."</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Lead Generation Form -->
    <section id="contact" class="py-20 px-6 bg-slate-50">
        <div class="max-w-3xl mx-auto glass p-12 rounded-3xl shadow-xl">
            <h2 class="text-3xl font-bold text-center mb-8">Start Your 30-Day Wellness Journey</h2>
            <form class="space-y-6">
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <input type="text" placeholder="Your Name" class="p-4 rounded-xl border border-slate-200 w-full focus:ring-2 focus:ring-blue-500 outline-none">
                    <input type="email" placeholder="Email Address" class="p-4 rounded-xl border border-slate-200 w-full focus:ring-2 focus:ring-blue-500 outline-none">
                </div>
                <select class="p-4 rounded-xl border border-slate-200 w-full focus:ring-2 focus:ring-blue-500 outline-none bg-white">
                    <option>Interested in: Tech Help</option>
                    <option>Interested in: Wellness/Home Help</option>
                    <option>Interested in: Both (Full Concierge)</option>
                </select>
                <textarea rows="4" placeholder="How can we help your loved one?" class="p-4 rounded-xl border border-slate-200 w-full focus:ring-2 focus:ring-blue-500 outline-none"></textarea>
                <button class="w-full py-4 bg-blue-600 text-white font-bold rounded-xl hover:bg-blue-700 shadow-lg transition duration-300">Send Inquiry</button>
            </form>
            <p class="text-xs text-center text-slate-400 mt-6 italic">Powered by Claude Cowork - You will receive a response within 2 hours.</p>
        </div>
    </section>

    <footer class="py-10 text-center text-slate-500 text-sm border-t border-slate-200">
        &copy; 2026 Senior Bridge Wellness Concierge. All Rights Reserved.
    </footer>

</body>
</html>
