<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Understanding Consciousness in Ancient Indian Knowledge Systems</title>
    <!-- Tailwind CSS for layout and styling -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Cinzel for philosophical headings, Lora for academic body text -->
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;500;600;700&family=Lora:ital,wght@0,400;0,500;0,600;1,400&display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        void: '#0a0a0c',
                        prana: '#d4af37', // soft gold
                        ash: '#8b8c8f',
                        midnight: '#12141c',
                    },
                    fontFamily: {
                        sans: ['Lora', 'serif'],
                        serif: ['Cinzel', 'serif'],
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #0a0a0c;
            color: #e2e8f0;
            overflow-x: hidden;
        }

        /* Calming Breathing Background */
        .ambient-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100vw;
            height: 100vh;
            z-index: -1;
            background: radial-gradient(circle at 50% 50%, #171923 0%, #0a0a0c 100%);
            overflow: hidden;
        }

        .orb {
            position: absolute;
            border-radius: 50%;
            filter: blur(80px);
            opacity: 0.4;
            animation: breathe 15s infinite alternate ease-in-out;
        }

        .orb-1 {
            width: 40vw;
            height: 40vw;
            background: #1e1b4b;
            top: -10%;
            left: -10%;
            animation-delay: 0s;
        }

        .orb-2 {
            width: 50vw;
            height: 50vw;
            background: #3f2c0b;
            bottom: -20%;
            right: -10%;
            animation-delay: -5s;
        }

        @keyframes breathe {
            0% { transform: scale(1) translate(0, 0); opacity: 0.3; }
            50% { transform: scale(1.1) translate(2%, 2%); opacity: 0.5; }
            100% { transform: scale(0.9) translate(-2%, -2%); opacity: 0.3; }
        }

        /* Scroll Reveal Animations */
        .reveal {
            opacity: 0;
            transform: translateY(30px);
            transition: all 1.2s cubic-bezier(0.5, 0, 0, 1);
        }

        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }

        /* Custom scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #0a0a0c; 
        }
        ::-webkit-scrollbar-thumb {
            background: #3f3f46; 
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #d4af37; 
        }

        /* Typography Enhancements */
        p {
            line-height: 1.8;
            margin-bottom: 1.5rem;
            color: #a1a1aa;
        }
        
        .drop-cap::first-letter {
            font-family: 'Cinzel', serif;
            font-size: 3.5rem;
            float: left;
            margin-top: 0.15em;
            margin-right: 0.15em;
            line-height: 0.8;
            color: #d4af37;
        }

        .glass-panel {
            background: rgba(18, 20, 28, 0.6);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.05);
        }

        /* Image Enhancements */
        .img-wrap {
            overflow: hidden;
            border-radius: 0.75rem;
            border: 1px solid rgba(212, 175, 55, 0.15);
            box-shadow: 0 20px 40px -10px rgba(0,0,0,0.5);
        }
        
        .img-wrap img {
            transition: transform 1.2s cubic-bezier(0.25, 0.46, 0.45, 0.94);
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .img-wrap:hover img {
            transform: scale(1.08);
        }

        .hero-overlay {
            background: linear-gradient(to bottom, rgba(10, 10, 12, 0.3) 0%, rgba(10, 10, 12, 1) 100%);
        }

        /* Card Hover Effects */
        .state-card {
            transition: all 0.4s ease;
        }
        .state-card:hover {
            transform: translateY(-5px);
            border-color: rgba(212, 175, 55, 0.4);
            box-shadow: 0 10px 30px -10px rgba(212, 175, 55, 0.1);
        }
    </style>
</head>
<body class="antialiased selection:bg-prana selection:text-void">

    <!-- Ambient Animated Background -->
    <div class="ambient-bg">
        <div class="orb orb-1"></div>
        <div class="orb orb-2"></div>
    </div>

    <!-- Navigation -->
    <nav class="fixed w-full z-50 glass-panel border-b-0 transition-all duration-500 py-4" id="navbar">
        <div class="max-w-7xl mx-auto px-6 flex justify-between items-center">
            <a href="#hero" class="font-serif text-prana text-xl tracking-widest uppercase">Prajñā</a>
            <div class="hidden lg:flex space-x-8 text-sm tracking-widest text-ash font-serif uppercase">
                <a href="#introduction" class="hover:text-prana transition-colors">Intro</a>
                <a href="#concepts" class="hover:text-prana transition-colors">Concepts</a>
                <a href="#states" class="hover:text-prana transition-colors">States</a>
                <a href="#comparison" class="hover:text-prana transition-colors">Comparison</a>
                <a href="#applications" class="hover:text-prana transition-colors">Applications</a>
            </div>
            <!-- Mobile Menu Button -->
            <button class="lg:hidden text-prana focus:outline-none" id="mobile-menu-btn">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path></svg>
            </button>
        </div>
        <!-- Mobile Menu -->
        <div class="hidden lg:hidden glass-panel absolute w-full left-0 top-full" id="mobile-menu">
            <div class="flex flex-col px-6 py-4 space-y-4 text-center font-serif text-ash uppercase tracking-widest text-sm">
                <a href="#introduction" class="hover:text-prana transition-colors mobile-link">Introduction</a>
                <a href="#concepts" class="hover:text-prana transition-colors mobile-link">Core Concepts</a>
                <a href="#states" class="hover:text-prana transition-colors mobile-link">States of Consciousness</a>
                <a href="#comparison" class="hover:text-prana transition-colors mobile-link">Comparison</a>
                <a href="#applications" class="hover:text-prana transition-colors mobile-link">Applications</a>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <header id="hero" class="min-h-screen flex items-center justify-center relative px-6 pt-20 overflow-hidden">
        <!-- Hero Background Image -->
        <div class="absolute inset-0 z-0 opacity-30">
            <img src="https://images.unsplash.com/photo-1519681393784-d120267933ba?auto=format&fit=crop&q=80&w=2070" alt="Cosmic Background" class="w-full h-full object-cover mix-blend-luminosity">
            <div class="absolute inset-0 hero-overlay"></div>
        </div>

        <div class="max-w-4xl mx-auto text-center reveal relative z-10">
            <p class="font-serif text-prana tracking-[0.3em] uppercase mb-6 text-sm">A Philosophical Research Web-Document</p>
            <h1 class="font-serif text-5xl md:text-7xl mb-8 leading-tight font-medium text-gray-100">
                Understanding Consciousness<br>
                <span class="text-3xl md:text-5xl text-ash italic">in Ancient Indian Knowledge Systems</span>
            </h1>
            <div class="h-px w-24 bg-prana mx-auto my-10 opacity-50"></div>
            <p class="text-xl md:text-2xl text-ash max-w-2xl mx-auto font-light italic">
                "We are not human beings having a spiritual experience. We are spiritual beings having a human experience."
            </p>
            
            <a href="#introduction" class="inline-block mt-16 text-prana animate-bounce">
                <svg class="w-6 h-6 mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M19 14l-7 7m0 0l-7-7m7 7V3"></path></svg>
            </a>
        </div>
    </header>

    <!-- Main Content Container -->
    <main class="max-w-5xl mx-auto px-6 pb-32">

        <!-- 1. Introduction -->
        <section id="introduction" class="py-20 reveal">
            <div class="grid lg:grid-cols-2 gap-12 items-center">
                <div>
                    <h2 class="font-serif text-3xl text-prana mb-8 uppercase tracking-widest border-b border-gray-800 pb-4">Introduction</h2>
                    <p class="drop-cap">
                        The inquiry into the nature of consciousness is perhaps the most profound endeavor of human thought. While modern cognitive science often approaches consciousness as an emergent property of complex neural networks, Ancient Indian Knowledge Systems (IKS)—spanning the Vedas, Upanishads, and classical Darshanas (philosophical schools) like Samkhya and Yoga—offer a radically different paradigm. Here, consciousness is not a byproduct of matter, but the fundamental ground of reality itself.
                    </p>
                    <p>
                        This research explores the nuanced cognitive models developed thousands of years ago in the Indian subcontinent. By dissecting the ancient framework of the inner instrument (<i>Antahkarana</i>), we can gain profound insights into the subjective nature of experience, bridging the gap between ancient contemplative traditions and contemporary empirical sciences.
                    </p>
                </div>
                <div class="img-wrap h-96 lg:h-[450px] reveal delay-200">
                    <img src="https://images.unsplash.com/photo-1544367567-0f2fcb009e0b?auto=format&fit=crop&q=80&w=1000" alt="Meditation Silhouette" class="opacity-80 hover:opacity-100 transition-opacity duration-700">
                </div>
            </div>
        </section>

        <!-- 2. Objectives -->
        <section id="objectives" class="py-16 reveal max-w-3xl mx-auto">
            <h2 class="font-serif text-2xl text-prana mb-6 uppercase tracking-widest">Objectives</h2>
            <div class="glass-panel p-8 rounded-lg">
                <ul class="space-y-4 list-none text-ash">
                    <li class="flex items-start">
                        <span class="text-prana mr-4 font-serif">I.</span>
                        <span>To decode the hierarchical model of the mind as presented in texts like Patanjali's Yoga Sutras and Vedanta treatises.</span>
                    </li>
                    <li class="flex items-start">
                        <span class="text-prana mr-4 font-serif">II.</span>
                        <span>To clearly differentiate between the ancient concepts of Manas (Mind), Buddhi (Intellect), Chitta (Memory), and Ahamkara (Ego).</span>
                    </li>
                    <li class="flex items-start">
                        <span class="text-prana mr-4 font-serif">III.</span>
                        <span>To draw comparative parallels between these ancient frameworks and modern psychological and neuroscientific theories.</span>
                    </li>
                </ul>
            </div>
        </section>

        <!-- 3. Methodology -->
        <section id="methodology" class="py-16 reveal max-w-3xl mx-auto">
            <h2 class="font-serif text-2xl text-prana mb-6 uppercase tracking-widest">Methodology</h2>
            <p>
                This study adopts a qualitative, comparative methodology. It relies heavily on textual analysis of primary Sanskrit literature—specifically the Upanishads, the Bhagavad Gita, and the Yoga Sutras—translated and interpreted through authoritative commentaries. Furthermore, the research employs a cross-disciplinary approach, placing these classical epistemological models in dialogue with peer-reviewed literature from modern cognitive psychology, consciousness studies, and phenomenology.
            </p>
        </section>

        <!-- 4. Literature Review -->
        <section id="literature" class="py-16 reveal max-w-3xl mx-auto">
            <h2 class="font-serif text-2xl text-prana mb-6 uppercase tracking-widest">Literature Review</h2>
            <p>
                The literature surrounding ancient Indian psychology has seen a renaissance. Early translations by scholars like Max Müller introduced these concepts to the West, often framing them purely as theology. However, recent scholars such as Jon Kabat-Zinn, Evan Thompson, and B. Alan Wallace have repositioned these texts as rigorous, empirical maps of first-person subjective experience. 
            </p>
            <p>
                Modern contemplative science relies heavily on the phenomenological accounts found in Buddhist and Vedantic literature. While Western psychology historically focused on pathology, the literature of IKS focuses predominantly on human potential, states of flow, and the systematic cessation of mental fluctuations (<i>Chitta Vritti Nirodha</i>) to realize pure awareness.
            </p>
        </section>

        <!-- 5. Core Concepts (Antahkarana) -->
        <section id="concepts" class="py-24 max-w-5xl mx-auto">
            <div class="max-w-3xl mx-auto text-center mb-16 reveal">
                <h2 class="font-serif text-3xl text-prana mb-8 uppercase tracking-widest border-b border-gray-800 pb-4 inline-block">The Architecture of Inner Experience</h2>
                <p>
                    Ancient Indian philosophy models the human cognitive apparatus not as the ultimate perceiver, but as a four-fold instrument—the <i>Antahkarana Chatushtaya</i>. This inner instrument is illuminated by the light of pure, localized consciousness (the <i>Atman</i> or <i>Purusha</i>). 
                </p>
            </div>

            <!-- Manas -->
            <div class="grid md:grid-cols-2 gap-10 items-center mb-20 reveal">
                <div class="img-wrap h-64 md:h-80 order-2 md:order-1">
                    <img src="https://images.unsplash.com/photo-1518002054494-3a6f94352e9d?auto=format&fit=crop&q=80&w=800" alt="Water Ripples representing Manas">
                </div>
                <div class="border-l-2 border-prana pl-6 order-1 md:order-2">
                    <h3 class="font-serif text-2xl text-gray-100 mb-4 flex items-center">
                        <span class="text-prana mr-3 text-sm">01.</span> Manas <span class="text-ash text-lg ml-2 italic">(The Sensory Mind)</span>
                    </h3>
                    <p>
                        <i>Manas</i> is the lower, oscillating mind. It acts as the interface between the external world (accessed via the five senses) and the inner cognitive framework. Manas is characterized by <i>Sankalpa</i> (desire/intention) and <i>Vikalpa</i> (doubt/indecision).
                    </p>
                    <p>
                        It is the processor of raw sensory data. When you hear a sound, it is Manas that registers it. However, Manas lacks the capacity for profound judgment; it simply presents the sensory data and reacts based on immediate attraction or aversion. It is likened to the reins of a chariot, constantly pulled by the wild horses of the senses.
                    </p>
                </div>
            </div>

            <!-- Buddhi -->
            <div class="grid md:grid-cols-2 gap-10 items-center mb-20 reveal">
                <div class="border-l-2 border-prana pl-6 md:border-l-0 md:border-r-2 md:pr-6 md:pl-0 md:text-right">
                    <h3 class="font-serif text-2xl text-gray-100 mb-4 flex items-center md:justify-end">
                        <span class="text-prana mr-3 text-sm md:hidden">02.</span> 
                        Buddhi <span class="text-ash text-lg mx-2 italic">(The Intellect)</span>
                        <span class="text-prana ml-3 text-sm hidden md:inline">.02</span>
                    </h3>
                    <p>
                        Above Manas sits <i>Buddhi</i>, the faculty of intellect, reason, and decisive judgment. If Manas is the reins, Buddhi is the charioteer. It is the analytical engine that categorizes, discriminates (<i>Viveka</i>), and decides.
                    </p>
                    <p>
                        When Manas is confused by conflicting sensory inputs, Buddhi is the faculty that steps in to make a rational choice based on deeper logic, ethics, and past learning. A sharpened Buddhi is considered crucial for spiritual and psychological evolution, as it allows one to detach from immediate emotional reactions and act with clarity.
                    </p>
                </div>
                <div class="img-wrap h-64 md:h-80">
                    <img src="https://images.unsplash.com/photo-1509023464722-18d996393ca8?auto=format&fit=crop&q=80&w=800" alt="Light illuminating darkness representing Buddhi">
                </div>
            </div>

            <!-- Chitta -->
            <div class="grid md:grid-cols-2 gap-10 items-center mb-20 reveal">
                <div class="img-wrap h-64 md:h-80 order-2 md:order-1">
                    <img src="https://images.unsplash.com/photo-1464802686167-b939a6910659?auto=format&fit=crop&q=80&w=800" alt="Deep cosmos representing Chitta">
                </div>
                <div class="border-l-2 border-prana pl-6 order-1 md:order-2">
                    <h3 class="font-serif text-2xl text-gray-100 mb-4 flex items-center">
                        <span class="text-prana mr-3 text-sm">03.</span> Chitta <span class="text-ash text-lg ml-2 italic">(The Mind-Stuff / Memory)</span>
                    </h3>
                    <p>
                        <i>Chitta</i> is the deepest layer of the cognitive apparatus. It is often translated as the subconscious or the memory bank. It is the vast ocean where all past impressions, memories, and latent behavioral tendencies (<i>Samskaras</i>) are stored. 
                    </p>
                    <p>
                        According to Patanjali, Chitta is the fundamental "mind-stuff" that takes the shape of whatever it perceives. Every thought, action, and unfulfilled desire leaves an imprint on the Chitta. The ultimate goal of Yoga is to calm the turbulent waves (<i>Vrittis</i>) of the Chitta, allowing the true self to reflect perfectly.
                    </p>
                </div>
            </div>

            <!-- Ahamkara (NEW SECTION) -->
            <div class="grid md:grid-cols-2 gap-10 items-center mb-16 reveal">
                <div class="border-l-2 border-prana pl-6 md:border-l-0 md:border-r-2 md:pr-6 md:pl-0 md:text-right">
                    <h3 class="font-serif text-2xl text-gray-100 mb-4 flex items-center md:justify-end">
                        <span class="text-prana mr-3 text-sm md:hidden">04.</span> 
                        Ahamkara <span class="text-ash text-lg mx-2 italic">(The Ego / I-Maker)</span>
                        <span class="text-prana ml-3 text-sm hidden md:inline">.04</span>
                    </h3>
                    <p>
                        <i>Ahamkara</i> directly translates to the "I-maker". It is the faculty of ego or the sense of individual identity. It appropriates the experiences of Manas, the decisions of Buddhi, and the memories of Chitta, stamping them with "I", "me", and "mine".
                    </p>
                    <p>
                        When Buddhi makes a decision to read a book, it is Ahamkara that creates the feeling "I am reading." While necessary for navigating the physical world and maintaining self-preservation, an overactive Ahamkara creates an illusion of separation from the rest of existence, which ancient systems identify as the root of human suffering (<i>Kleshas</i>).
                    </p>
                </div>
                <div class="img-wrap h-64 md:h-80">
                    <img src="https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?auto=format&fit=crop&q=80&w=800" alt="Abstract geometric prism representing fragmented ego">
                </div>
            </div>
        </section>

        <!-- Aesthetic Divider -->
        <div class="py-6 reveal max-w-5xl mx-auto">
            <div class="h-px w-full bg-gradient-to-r from-transparent via-gray-800 to-transparent"></div>
        </div>

        <!-- 6. States of Consciousness (NEW SECTION) -->
        <section id="states" class="py-20 reveal max-w-5xl mx-auto">
            <div class="text-center mb-16">
                <h2 class="font-serif text-3xl text-prana mb-4 uppercase tracking-widest">The Four States of Experience</h2>
                <p class="text-ash max-w-2xl mx-auto">
                    The <i>Mandukya Upanishad</i> outlines a phenomenological map of consciousness divided into four distinct states (Avasthatraya), providing a framework that transcends mere wakefulness.
                </p>
            </div>

            <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
                <!-- State 1 -->
                <div class="glass-panel p-6 rounded-lg state-card border-t-2 border-transparent">
                    <div class="text-prana font-serif text-xl mb-2">Jagrat</div>
                    <div class="text-white text-sm font-medium mb-4 uppercase tracking-wider">The Waking State</div>
                    <p class="text-xs text-ash">
                        Consciousness is directed outward. The mind operates through the physical senses, interacting with gross material objects. The ego (Ahamkara) is fully active and dominant.
                    </p>
                </div>
                <!-- State 2 -->
                <div class="glass-panel p-6 rounded-lg state-card border-t-2 border-transparent">
                    <div class="text-prana font-serif text-xl mb-2">Svapna</div>
                    <div class="text-white text-sm font-medium mb-4 uppercase tracking-wider">The Dream State</div>
                    <p class="text-xs text-ash">
                        Consciousness is directed inward. The physical senses are dormant, but the mind actively creates and experiences subtle worlds built from the impressions (Samskaras) stored in the Chitta.
                    </p>
                </div>
                <!-- State 3 -->
                <div class="glass-panel p-6 rounded-lg state-card border-t-2 border-transparent">
                    <div class="text-prana font-serif text-xl mb-2">Sushupti</div>
                    <div class="text-white text-sm font-medium mb-4 uppercase tracking-wider">Deep Sleep</div>
                    <p class="text-xs text-ash">
                        A state of complete cognitive rest. There are no dreams, no desires, and no active ego. It is a state of undifferentiated bliss, though the experiencer remains unaware of it until waking ("I slept well").
                    </p>
                </div>
                <!-- State 4 -->
                <div class="glass-panel p-6 rounded-lg state-card border-t-2 border-transparent relative overflow-hidden">
                    <div class="absolute inset-0 bg-prana opacity-5"></div>
                    <div class="text-prana font-serif text-xl mb-2 relative z-10">Turiya</div>
                    <div class="text-white text-sm font-medium mb-4 uppercase tracking-wider relative z-10">The Fourth</div>
                    <p class="text-xs text-ash relative z-10">
                        Not exactly a "state," but the underlying pure awareness that witnesses the other three states. It is the eternal, unchanging background of consciousness—the true Self.
                    </p>
                </div>
            </div>
        </section>

        <!-- 7. Comparison with Modern Psychology -->
        <section id="comparison" class="py-16 reveal max-w-4xl mx-auto mt-10">
            <h2 class="font-serif text-3xl text-prana mb-8 uppercase tracking-widest border-b border-gray-800 pb-4">Comparison with Modern Sciences</h2>
            
            <div class="grid md:grid-cols-2 gap-8 mt-8">
                <div class="glass-panel p-6 rounded-lg">
                    <h4 class="font-serif text-xl text-white mb-4">Western / Modern View</h4>
                    <p class="text-sm">
                        Historically treats consciousness as an epiphenomenon—a byproduct of complex neurobiological processes. Focuses on the "Hard Problem" (how matter creates subjective experience). Mind, intellect, and memory are viewed as interconnected brain functions rather than distinct hierarchical entities. Primarily aims to move individuals from dysfunction to functional normalcy.
                    </p>
                </div>
                <div class="glass-panel p-6 rounded-lg">
                    <h4 class="font-serif text-xl text-white mb-4">Ancient Indian View</h4>
                    <p class="text-sm">
                        Postulates that pure Consciousness (Purusha/Brahman) is fundamental and non-material. The brain and cognitive faculties (Manas, Buddhi) are instruments that channel this pre-existing consciousness. Provides a highly granular, first-person subjective map of mental states. Aims to move individuals from functional normalcy to supreme self-actualization and liberation (Moksha).
                    </p>
                </div>
            </div>
            
            <p class="mt-8">
                Interestingly, modern therapies like Cognitive Behavioral Therapy (CBT) mirror the relationship between Manas and Buddhi. CBT teaches patients to use their rational intellect (Buddhi) to recognize and override the immediate, anxiety-driven oscillating thoughts of the lower mind (Manas) and the fragile ego (Ahamkara).
            </p>
        </section>

        <!-- 8. Applications Today -->
        <section id="applications" class="py-16 reveal max-w-3xl mx-auto">
            <h2 class="font-serif text-2xl text-prana mb-6 uppercase tracking-widest">Applications Today</h2>
            <p>
                The ancient Indian framework of consciousness is profoundly relevant to modern society. 
            </p>
            <ul class="space-y-6 mt-8">
                <li class="pl-4 border-l border-gray-700">
                    <strong class="text-gray-200 block mb-1">Mental Health & Well-being</strong>
                    <span class="text-ash">By understanding the mechanics of Chitta (subconscious impressions), modern psychiatry can better understand trauma. Mindfulness practices, derived directly from these systems, train the Buddhi to observe the Manas without judgment, reducing clinical anxiety and depression.</span>
                </li>
                <li class="pl-4 border-l border-gray-700">
                    <strong class="text-gray-200 block mb-1">Artificial Intelligence</strong>
                    <span class="text-ash">As AI mimics human intellect (Buddhi) and sensory processing (Manas), ancient frameworks remind us of the missing element: pure subjective awareness (Turiya) and the ego-construct (Ahamkara). It helps frame ethical debates about whether a machine can ever truly "feel" or merely process.</span>
                </li>
                <li class="pl-4 border-l border-gray-700">
                    <strong class="text-gray-200 block mb-1">Neuroplasticity</strong>
                    <span class="text-ash">The concept of altering one's <i>Samskaras</i> (deep impressions) through disciplined practice perfectly aligns with modern discoveries in neuroplasticity—the brain's ability to rewire itself through focused attention and habit.</span>
                </li>
            </ul>
        </section>

        <!-- 9. Key References (NEW SECTION) -->
        <section id="references" class="py-16 reveal max-w-3xl mx-auto">
            <h2 class="font-serif text-2xl text-prana mb-6 uppercase tracking-widest border-b border-gray-800 pb-4">Key Texts & Further Reading</h2>
            <div class="glass-panel p-6 rounded-lg text-sm text-ash space-y-4">
                <p><span class="text-white font-medium">1. The Yoga Sutras of Patanjali</span> — The foundational text detailing the mechanics of Chitta and the methods for its mastery (Samadhi).</p>
                <p><span class="text-white font-medium">2. Mandukya Upanishad</span> — A brief but profoundly dense philosophical text analyzing the four states of consciousness (Avasthatraya).</p>
                <p><span class="text-white font-medium">3. Samkhya Karika by Ishvarakrishna</span> — The definitive text on the dualistic framework separating pure consciousness (Purusha) from material nature (Prakriti).</p>
                <p><span class="text-white font-medium">4. "Waking, Dreaming, Being" by Evan Thompson</span> — A modern philosophical work bridging Indian contemplative traditions with contemporary neuroscience.</p>
            </div>
        </section>

        <!-- Aesthetic Divider -->
        <div class="py-12 reveal max-w-5xl mx-auto">
            <div class="img-wrap h-48 w-full opacity-60">
                <img src="https://images.unsplash.com/photo-1501139083538-0139583c060f?auto=format&fit=crop&q=80&w=2000" alt="Calm Abstract Wave">
            </div>
        </div>

        <!-- 10. Conclusion -->
        <section id="conclusion" class="py-16 reveal text-center max-w-3xl mx-auto">
            <h2 class="font-serif text-3xl text-prana mb-8 uppercase tracking-widest">Conclusion</h2>
            <p class="max-w-2xl mx-auto italic text-lg text-gray-300">
                The ancient Indian models of consciousness do not contradict modern empirical science; rather, they complete it. 
            </p>
            <p class="max-w-2xl mx-auto mt-6">
                While neuroscience brilliantly maps the hardware of the brain from a third-person perspective, ancient traditions like Yoga and Vedanta offer a rigorously tested, first-person software manual for the human experience. By distinguishing between the sensory mind (Manas), the discerning intellect (Buddhi), the ego (Ahamkara), the deep memory bank (Chitta), and the ultimate observer, these knowledge systems provide a timeless roadmap to psychological resilience, ethical clarity, and profound inner peace.
            </p>
            <div class="mt-16 text-prana opacity-50">
                ❦
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="border-t border-gray-900 glass-panel py-10 text-center">
        <p class="text-ash text-sm tracking-widest uppercase font-serif">
            A philosophical inquiry into the nature of being.
        </p>
        <p class="text-gray-600 text-xs mt-2">
            Designed for contemplation and academic review.
        </p>
    </footer>

    <!-- Scripts for Interaction and Animation -->
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            // Scroll Reveal Logic
            const revealElements = document.querySelectorAll('.reveal');
            
            const revealOptions = {
                threshold: 0.15,
                rootMargin: "0px 0px -50px 0px"
            };

            const revealOnScroll = new IntersectionObserver(function(entries, observer) {
                entries.forEach(entry => {
                    if (!entry.isIntersecting) {
                        return;
                    } else {
                        entry.target.classList.add('active');
                        observer.unobserve(entry.target);
                    }
                });
            }, revealOptions);

            revealElements.forEach(el => {
                revealOnScroll.observe(el);
            });

            // Trigger reveal for elements already in viewport on load
            setTimeout(() => {
                revealElements.forEach(el => {
                    const rect = el.getBoundingClientRect();
                    if(rect.top < window.innerHeight) {
                        el.classList.add('active');
                    }
                });
            }, 100);

            // Mobile Menu Toggle
            const mobileBtn = document.getElementById('mobile-menu-btn');
            const mobileMenu = document.getElementById('mobile-menu');
            const mobileLinks = document.querySelectorAll('.mobile-link');

            mobileBtn.addEventListener('click', () => {
                mobileMenu.classList.toggle('hidden');
            });

            mobileLinks.forEach(link => {
                link.addEventListener('click', () => {
                    mobileMenu.classList.add('hidden');
                });
            });

            // Navbar background effect on scroll
            const navbar = document.getElementById('navbar');
            window.addEventListener('scroll', () => {
                if (window.scrollY > 50) {
                    navbar.classList.add('shadow-lg');
                    navbar.style.background = 'rgba(10, 10, 12, 0.9)';
                } else {
                    navbar.classList.remove('shadow-lg');
                    navbar.style.background = 'rgba(18, 20, 28, 0.6)';
                }
            });
        });
    </script>
</body>
</html>
