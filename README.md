[INDEX (2).html](https://github.com/user-attachments/files/25744820/INDEX.2.html)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AgriConnect Uganda - Smart Farming Platform</title>
    <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
    <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@400;600;700;800;900&display=swap" rel="stylesheet">
    <style>
        body {
            margin: 0;
            padding: 0;
            font-family: 'Outfit', sans-serif;
        }
        html {
            scroll-behavior: smooth;
        }
        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        @keyframes slideInLeft {
            from {
                opacity: 0;
                transform: translateX(-50px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }
        @keyframes slideInRight {
            from {
                opacity: 0;
                transform: translateX(50px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }
        @keyframes pulse {
            0%, 100% {
                opacity: 1;
            }
            50% {
                opacity: 0.5;
            }
        }
        .animate-fadeIn {
            animation: fadeIn 0.8s ease-out forwards;
        }
        .animate-slideInLeft {
            animation: slideInLeft 0.8s ease-out forwards;
        }
        .animate-slideInRight {
            animation: slideInRight 0.8s ease-out forwards;
        }
        .animate-pulse {
            animation: pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite;
        }
        .modal {
            display: none;
            position: fixed;
            z-index: 1000;
            left: 0;
            top: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0,0,0,0.8);
            animation: fadeIn 0.3s ease-out;
        }
        .modal.active {
            display: flex;
            align-items: center;
            justify-content: center;
        }
        .modal-content {
            background: white;
            padding: 2rem;
            border-radius: 1rem;
            max-width: 500px;
            width: 90%;
            animation: slideInLeft 0.3s ease-out;
        }
    </style>
</head>
<body>
    <div id="root"></div>

    <script type="text/babel">
        const { useState } = React;

        // Icon Components
        const Sprout = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1" />
            </svg>
        );

        const Calendar = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
            </svg>
        );

        const CloudRain = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M3 15a4 4 0 004 4h9a5 5 0 10-.1-9.999 5.002 5.002 0 10-9.78 2.096A4.001 4.001 0 003 15z" />
            </svg>
        );

        const DollarSign = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
            </svg>
        );

        const BookOpen = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
            </svg>
        );

        const Leaf = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4" />
            </svg>
        );

        const Users = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197M13 7a4 4 0 11-8 0 4 4 0 018 0z" />
            </svg>
        );

        const Menu = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M4 6h16M4 12h16M4 18h16" />
            </svg>
        );

        const X = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M6 18L18 6M6 6l12 12" />
            </svg>
        );

        const Phone = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
            </svg>
        );

        const Mail = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
            </svg>
        );

        const MapPin = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
            </svg>
        );

        const ChevronRight = ({ className }) => (
            <svg className={className} fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M9 5l7 7-7 7" />
            </svg>
        );

        function AgriConnectUganda() {
            const [mobileMenuOpen, setMobileMenuOpen] = useState(false);
            const [activeService, setActiveService] = useState(0);
            const [showJoinModal, setShowJoinModal] = useState(false);
            const [showContactModal, setShowContactModal] = useState(false);
            const [showCalendarModal, setShowCalendarModal] = useState(false);

            const services = [
                {
                    icon: <Calendar className="w-8 h-8" />,
                    title: "Smart Calendar",
                    description: "Weather-integrated farming calendar. Know exactly when to prepare land, plant, weed, harvest, and market.",
                    color: "from-indigo-500 to-purple-400",
                    details: "Get personalized farming calendar based on your location and crops. Weather-triggered alerts for optimal timing."
                },
                {
                    icon: <CloudRain className="w-8 h-8" />,
                    title: "Weather Insights",
                    description: "Real-time weather forecasts for Ugandan regions. Plan your planting and harvesting with confidence.",
                    color: "from-blue-500 to-cyan-400",
                    details: "7-day forecasts, rainfall predictions, and seasonal planning for all West Nile districts."
                },
                {
                    icon: <DollarSign className="w-8 h-8" />,
                    title: "Market Prices",
                    description: "Live prices from Kampala, Nebbi, Arua, Gulu, and other major markets across Uganda.",
                    color: "from-green-500 to-emerald-400",
                    details: "Daily updates on crop prices, market trends, and best selling opportunities."
                },
                {
                    icon: <BookOpen className="w-8 h-8" />,
                    title: "Farming Tips",
                    description: "Expert advice on crops, horticulture, animal husbandry, and poultry in multiple languages.",
                    color: "from-amber-500 to-yellow-400",
                    details: "Available in English, Luganda, Alur, Lugbara, and Swahili."
                },
                {
                    icon: <Leaf className="w-8 h-8" />,
                    title: "Horticulture (47+ Crops)",
                    description: "Complete guides for vegetables, fruits, herbs - tomatoes, onions, ginger, strawberries, and more.",
                    color: "from-lime-500 to-green-400",
                    details: "Planting calendars, pest management, expected yields, and market prices for all crops."
                },
                {
                    icon: <Sprout className="w-8 h-8" />,
                    title: "Livestock & Poultry",
                    description: "Dairy, goats, pigs, layers, broilers - Complete management guides with profit calculations.",
                    color: "from-orange-500 to-red-400",
                    details: "Breeding, feeding, disease management, and profitability analysis for all livestock."
                },
                {
                    icon: <Users className="w-8 h-8" />,
                    title: "Community Forum",
                    description: "Connect with farmers across Uganda, share experiences, and learn from each other.",
                    color: "from-purple-500 to-pink-400",
                    details: "Join local farming groups, ask questions, share success stories, and network."
                }
            ];

            const handleJoinFree = () => {
                setShowJoinModal(true);
                setMobileMenuOpen(false);
            };

            const handleContact = () => {
                setShowContactModal(true);
            };

            const handleViewCalendar = () => {
                setShowCalendarModal(true);
            };

            const handleCall = () => {
                window.location.href = 'tel:+256755710757';
            };

            const handleEmail = () => {
                window.location.href = 'mailto:hello@agriconnect.ug';
            };

            const scrollToSection = (sectionId) => {
                const element = document.getElementById(sectionId);
                if (element) {
                    element.scrollIntoView({ behavior: 'smooth' });
                }
                setMobileMenuOpen(false);
            };

            return (
                <div className="min-h-screen bg-gradient-to-br from-green-50 via-yellow-50 to-green-50">
                    {/* Header */}
                    <header className="bg-gradient-to-r from-green-800 via-green-700 to-green-900 text-white shadow-2xl sticky top-0 z-50">
                        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                            <div className="flex justify-between items-center py-5">
                                <div className="flex items-center space-x-3 cursor-pointer" onClick={() => window.scrollTo({top: 0, behavior: 'smooth'})}>
                                    <div className="bg-gradient-to-br from-yellow-400 to-orange-500 p-3 rounded-2xl shadow-lg hover:rotate-12 transition-transform duration-300">
                                        <Sprout className="w-8 h-8 text-green-900" />
                                    </div>
                                    <div>
                                        <h1 className="text-3xl font-black tracking-tight">
                                            Agri<span className="text-yellow-300">Connect</span>
                                        </h1>
                                        <p className="text-xs text-green-200 font-medium">Uganda's Farming Partner</p>
                                    </div>
                                </div>

                                <nav className="hidden md:flex items-center space-x-8">
                                    <button onClick={() => scrollToSection('services')} className="hover:text-yellow-300 transition-colors font-semibold">
                                        Services
                                    </button>
                                    <button onClick={() => scrollToSection('calendar')} className="hover:text-yellow-300 transition-colors font-semibold">
                                        Calendar
                                    </button>
                                    <button onClick={() => scrollToSection('contact')} className="hover:text-yellow-300 transition-colors font-semibold">
                                        Contact
                                    </button>
                                    <button 
                                        onClick={handleJoinFree}
                                        className="bg-gradient-to-r from-yellow-400 to-orange-500 text-green-900 px-6 py-2.5 rounded-full font-bold hover:shadow-xl hover:scale-105 transition-all"
                                    >
                                        Join Free
                                    </button>
                                </nav>

                                <button 
                                    onClick={() => setMobileMenuOpen(!mobileMenuOpen)}
                                    className="md:hidden p-2 rounded-lg hover:bg-green-700 transition-colors"
                                >
                                    {mobileMenuOpen ? <X className="w-6 h-6" /> : <Menu className="w-6 h-6" />}
                                </button>
                            </div>

                            {mobileMenuOpen && (
                                <div className="md:hidden pb-6 space-y-4 animate-fadeIn">
                                    <button onClick={() => scrollToSection('services')} className="block w-full text-left py-2 hover:text-yellow-300">
                                        Services
                                    </button>
                                    <button onClick={() => scrollToSection('calendar')} className="block w-full text-left py-2 hover:text-yellow-300">
                                        Calendar
                                    </button>
                                    <button onClick={() => scrollToSection('contact')} className="block w-full text-left py-2 hover:text-yellow-300">
                                        Contact
                                    </button>
                                    <button 
                                        onClick={handleJoinFree}
                                        className="w-full bg-gradient-to-r from-yellow-400 to-orange-500 text-green-900 px-6 py-3 rounded-full font-bold"
                                    >
                                        Join Free
                                    </button>
                                </div>
                            )}
                        </div>
                    </header>

                    {/* Hero */}
                    <section className="py-20 px-4">
                        <div className="max-w-7xl mx-auto text-center space-y-8 animate-fadeIn">
                            <div className="inline-flex items-center gap-2 bg-white/80 px-5 py-2 rounded-full shadow-lg">
                                <Calendar className="w-5 h-5 text-indigo-600" />
                                <span className="text-sm font-bold text-green-800">Weather-Integrated Farming Calendar</span>
                            </div>
                            
                            <h2 className="text-5xl md:text-6xl font-black text-green-900 leading-tight">
                                Know Exactly<br />
                                <span className="text-transparent bg-clip-text bg-gradient-to-r from-green-600 to-yellow-600">
                                    When to Plant
                                </span>
                            </h2>
                            
                            <p className="text-xl text-gray-700 max-w-3xl mx-auto">
                                Smart agricultural calendar for West Nile Uganda. Perfect timing for land prep, planting, weeding, harvesting, and marketing based on weather patterns.
                            </p>

                            <div className="flex flex-col sm:flex-row gap-4 justify-center">
                                <button 
                                    onClick={handleViewCalendar}
                                    className="group bg-gradient-to-r from-green-600 to-green-700 text-white px-10 py-5 rounded-2xl font-bold text-lg shadow-xl hover:shadow-2xl hover:scale-105 transition-all flex items-center justify-center gap-2"
                                >
                                    View Calendar
                                    <ChevronRight className="w-5 h-5 group-hover:translate-x-1 transition-transform" />
                                </button>
                                <button 
                                    onClick={handleContact}
                                    className="bg-white text-green-800 px-10 py-5 rounded-2xl font-bold text-lg shadow-lg hover:shadow-xl hover:scale-105 transition-all border-2 border-green-200"
                                >
                                    Contact Us
                                </button>
                            </div>

                            <div className="grid grid-cols-2 md:grid-cols-4 gap-6 max-w-4xl mx-auto pt-8">
                                <div className="text-center">
                                    <div className="text-3xl font-black text-green-800">50K+</div>
                                    <div className="text-sm text-gray-600 font-medium">Active Farmers</div>
                                </div>
                                <div className="text-center">
                                    <div className="text-3xl font-black text-green-800">10</div>
                                    <div className="text-sm text-gray-600 font-medium">West Nile Districts</div>
                                </div>
                                <div className="text-center">
                                    <div className="text-3xl font-black text-green-800">47+</div>
                                    <div className="text-sm text-gray-600 font-medium">Crops Covered</div>
                                </div>
                                <div className="text-center">
                                    <div className="text-3xl font-black text-green-800">4.8★</div>
                                    <div className="text-sm text-gray-600 font-medium">User Rating</div>
                                </div>
                            </div>
                        </div>
                    </section>

                    {/* Calendar Section */}
                    <section id="calendar" className="py-20 px-4 bg-gradient-to-r from-indigo-50 to-purple-50">
                        <div className="max-w-7xl mx-auto">
                            <div className="text-center mb-12">
                                <h3 className="text-4xl md:text-5xl font-black text-gray-900 mb-4">
                                    Farming Calendar
                                </h3>
                                <p className="text-xl text-gray-600">
                                    Month-by-month activities for successful farming
                                </p>
                            </div>

                            <div className="grid md:grid-cols-2 gap-6 max-w-4xl mx-auto">
                                {[
                                    { month: "March", activity: "Planting Season", icon: "🌱", desc: "Plant maize, beans, tobacco after first rains" },
                                    { month: "April", activity: "First Weeding", icon: "🌿", desc: "Weed and apply fertilizer" },
                                    { month: "July", activity: "Harvest Period", icon: "🌾", desc: "Harvest maize, beans, tobacco" },
                                    { month: "August", activity: "Marketing Peak", icon: "💰", desc: "Best prices for stored crops" }
                                ].map((item, idx) => (
                                    <div key={idx} className="bg-white p-6 rounded-2xl shadow-lg hover:shadow-xl transition-shadow cursor-pointer">
                                        <div className="flex items-center gap-4">
                                            <div className="text-5xl">{item.icon}</div>
                                            <div className="flex-1">
                                                <div className="font-bold text-xl text-gray-800">{item.month}</div>
                                                <div className="text-indigo-600 font-semibold">{item.activity}</div>
                                                <div className="text-sm text-gray-600 mt-1">{item.desc}</div>
                                            </div>
                                        </div>
                                    </div>
                                ))}
                            </div>

                            <div className="text-center mt-8">
                                <button 
                                    onClick={handleViewCalendar}
                                    className="bg-gradient-to-r from-indigo-600 to-purple-600 text-white px-8 py-4 rounded-2xl font-bold hover:shadow-xl hover:scale-105 transition-all"
                                >
                                    View Complete Calendar
                                </button>
                            </div>
                        </div>
                    </section>

                    {/* Services */}
                    <section id="services" className="py-20 px-4 bg-white">
                        <div className="max-w-7xl mx-auto">
                            <div className="text-center mb-16">
                                <h3 className="text-4xl md:text-5xl font-black text-green-900 mb-4">
                                    Everything You Need to Succeed
                                </h3>
                                <p className="text-xl text-gray-600">
                                    Comprehensive tools for Ugandan farmers
                                </p>
                            </div>

                            <div className="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
                                {services.map((service, idx) => (
                                    <div
                                        key={idx}
                                        onClick={() => setActiveService(idx)}
                                        className={`cursor-pointer bg-gradient-to-br ${
                                            activeService === idx ? service.color : 'from-gray-50 to-gray-100'
                                        } p-8 rounded-3xl shadow-lg hover:shadow-2xl transition-all duration-500 transform hover:scale-105`}
                                    >
                                        <div className={`${
                                            activeService === idx ? 'text-white' : 'text-gray-700'
                                        } transition-colors duration-500`}>
                                            <div className="mb-6 transform hover:scale-110 transition-transform">{service.icon}</div>
                                            <h4 className="text-2xl font-bold mb-3">{service.title}</h4>
                                            <p className={`${activeService === idx ? 'text-white/90' : 'text-gray-600'} mb-3`}>
                                                {service.description}
                                            </p>
                                            {activeService === idx && (
                                                <p className="text-sm text-white/80 mt-4 animate-fadeIn">
                                                    {service.details}
                                                </p>
                                            )}
                                        </div>
                                    </div>
                                ))}
                            </div>
                        </div>
                    </section>

                    {/* CTA */}
                    <section className="py-20 px-4 bg-gradient-to-r from-green-700 via-green-600 to-green-800 text-white">
                        <div className="max-w-4xl mx-auto text-center space-y-8">
                            <h3 className="text-4xl md:text-5xl font-black">
                                Ready to Transform Your Farm?
                            </h3>
                            <p className="text-xl text-green-100">
                                Join AgriConnect today and never miss the perfect moment to plant, weed, harvest, or sell.
                            </p>
                            <div className="flex flex-col sm:flex-row gap-4 justify-center">
                                <button 
                                    onClick={handleJoinFree}
                                    className="bg-white text-green-800 px-10 py-5 rounded-2xl font-bold text-lg shadow-xl hover:shadow-2xl hover:scale-105 transition-all"
                                >
                                    Create Free Account
                                </button>
                                <button 
                                    onClick={handleCall}
                                    className="border-2 border-white text-white px-10 py-5 rounded-2xl font-bold text-lg hover:bg-white hover:text-green-800 transition-all"
                                >
                                    Call Us Now
                                </button>
                            </div>
                        </div>
                    </section>

                    {/* Footer */}
                    <footer id="contact" className="bg-gradient-to-b from-green-900 to-green-950 text-white py-16 px-4">
                        <div className="max-w-7xl mx-auto">
                            <div className="grid md:grid-cols-3 gap-12 mb-12">
                                <div>
                                    <div className="flex items-center space-x-3 mb-4">
                                        <div className="bg-gradient-to-br from-yellow-400 to-orange-500 p-3 rounded-2xl">
                                            <Sprout className="w-6 h-6 text-green-900" />
                                        </div>
                                        <h4 className="text-2xl font-black">
                                            Agri<span className="text-yellow-300">Connect</span>
                                        </h4>
                                    </div>
                                    <p className="text-green-300 text-sm leading-relaxed">
                                        Empowering Ugandan farmers with technology, knowledge, and community support.
                                    </p>
                                </div>

                                <div>
                                    <h5 className="text-lg font-bold mb-4 text-yellow-300">Quick Links</h5>
                                    <ul className="space-y-3 text-green-200 text-sm">
                                        <li>
                                            <button onClick={() => scrollToSection('services')} className="hover:text-yellow-300 transition-colors">
                                                • All Services
                                            </button>
                                        </li>
                                        <li>
                                            <button onClick={handleViewCalendar} className="hover:text-yellow-300 transition-colors">
                                                • Farming Calendar
                                            </button>
                                        </li>
                                        <li>
                                            <button onClick={handleJoinFree} className="hover:text-yellow-300 transition-colors">
                                                • Join Free
                                            </button>
                                        </li>
                                        <li>
                                            <button onClick={handleContact} className="hover:text-yellow-300 transition-colors">
                                                • Contact Us
                                            </button>
                                        </li>
                                    </ul>
                                </div>

                                <div>
                                    <h5 className="text-lg font-bold mb-4 text-yellow-300">Contact</h5>
                                    <ul className="space-y-4 text-green-200">
                                        <li className="flex items-start gap-3">
                                            <MapPin className="w-5 h-5 text-yellow-400 flex-shrink-0 mt-1" />
                                            <span className="text-sm">Ibra Graphics Centre<br />Nebbi, West Nile, Uganda</span>
                                        </li>
                                        <li>
                                            <button 
                                                onClick={handleCall}
                                                className="flex items-center gap-3 hover:text-yellow-300 transition-colors"
                                            >
                                                <Phone className="w-5 h-5 text-yellow-400" />
                                                <span className="text-sm">+256 755 710 757</span>
                                            </button>
                                        </li>
                                        <li>
                                            <button 
                                                onClick={handleEmail}
                                                className="flex items-center gap-3 hover:text-yellow-300 transition-colors"
                                            >
                                                <Mail className="w-5 h-5 text-yellow-400" />
                                                <span className="text-sm">hello@agriconnect.ug</span>
                                            </button>
                                        </li>
                                    </ul>
                                </div>
                            </div>

                            <div className="border-t border-green-800 pt-8 text-center">
                                <p className="text-green-400 text-sm">
                                    © 2026 AgriConnect Uganda by Ibra Graphics Centre. All rights reserved.
                                </p>
                                <p className="text-green-400 text-sm mt-4 flex items-center justify-center gap-2">
                                    Made with <span className="text-red-500 animate-pulse">❤️</span> for Ugandan Farmers
                                </p>
                            </div>
                        </div>
                    </footer>

                    {/* Join Modal */}
                    <div className={`modal ${showJoinModal ? 'active' : ''}`} onClick={() => setShowJoinModal(false)}>
                        <div className="modal-content" onClick={(e) => e.stopPropagation()}>
                            <div className="flex justify-between items-center mb-6">
                                <h3 className="text-2xl font-bold text-green-900">Join AgriConnect Free</h3>
                                <button onClick={() => setShowJoinModal(false)} className="text-gray-500 hover:text-gray-700">
                                    <X className="w-6 h-6" />
                                </button>
                            </div>
                            <div className="space-y-4 text-gray-700">
                                <p className="text-lg">Get started with AgriConnect today!</p>
                                <div className="space-y-3">
                                    <div className="flex items-center gap-2">
                                        <span className="text-green-600">✓</span>
                                        <span>Weather-integrated farming calendar</span>
                                    </div>
                                    <div className="flex items-center gap-2">
                                        <span className="text-green-600">✓</span>
                                        <span>Real-time market prices</span>
                                    </div>
                                    <div className="flex items-center gap-2">
                                        <span className="text-green-600">✓</span>
                                        <span>Expert farming tips</span>
                                    </div>
                                    <div className="flex items-center gap-2">
                                        <span className="text-green-600">✓</span>
                                        <span>47+ crop guides</span>
                                    </div>
                                </div>
                                <div className="pt-4 space-y-3">
                                    <button 
                                        onClick={handleCall}
                                        className="w-full bg-gradient-to-r from-green-600 to-green-700 text-white px-6 py-4 rounded-xl font-bold hover:shadow-lg transition-all flex items-center justify-center gap-2"
                                    >
                                        <Phone className="w-5 h-5" />
                                        Call: +256 755 710 757
                                    </button>
                                    <button 
                                        onClick={handleEmail}
                                        className="w-full bg-gray-100 text-green-800 px-6 py-4 rounded-xl font-bold hover:bg-gray-200 transition-all flex items-center justify-center gap-2"
                                    >
                                        <Mail className="w-5 h-5" />
                                        Email Us
                                    </button>
                                </div>
                            </div>
                        </div>
                    </div>

                    {/* Contact Modal */}
                    <div className={`modal ${showContactModal ? 'active' : ''}`} onClick={() => setShowContactModal(false)}>
                        <div className="modal-content" onClick={(e) => e.stopPropagation()}>
                            <div className="flex justify-between items-center mb-6">
                                <h3 className="text-2xl font-bold text-green-900">Contact Us</h3>
                                <button onClick={() => setShowContactModal(false)} className="text-gray-500 hover:text-gray-700">
                                    <X className="w-6 h-6" />
                                </button>
                            </div>
                            <div className="space-y-4">
                                <div className="text-center py-4">
                                    <p className="text-lg font-semibold text-gray-800 mb-2">Ibra Graphics Centre</p>
                                    <p className="text-gray-600 mb-4">Nebbi, West Nile, Uganda</p>
                                </div>
                                <button 
                                    onClick={handleCall}
                                    className="w-full bg-gradient-to-r from-green-600 to-green-700 text-white px-6 py-4 rounded-xl font-bold hover:shadow-lg transition-all flex items-center justify-center gap-2"
                                >
                                    <Phone className="w-5 h-5" />
                                    Call: +256 755 710 757
                                </button>
                                <button 
                                    onClick={handleEmail}
                                    className="w-full bg-gradient-to-r from-blue-600 to-blue-700 text-white px-6 py-4 rounded-xl font-bold hover:shadow-lg transition-all flex items-center justify-center gap-2"
                                >
                                    <Mail className="w-5 h-5" />
                                    Email: hello@agriconnect.ug
                                </button>
                                <div className="text-sm text-gray-600 text-center pt-2">
                                    Available: Mon-Sat, 8am-6pm
                                </div>
                            </div>
                        </div>
                    </div>

                    {/* Calendar Modal */}
                    <div className={`modal ${showCalendarModal ? 'active' : ''}`} onClick={() => setShowCalendarModal(false)}>
                        <div className="modal-content" onClick={(e) => e.stopPropagation()}>
                            <div className="flex justify-between items-center mb-6">
                                <h3 className="text-2xl font-bold text-green-900">Farming Calendar</h3>
                                <button onClick={() => setShowCalendarModal(false)} className="text-gray-500 hover:text-gray-700">
                                    <X className="w-6 h-6" />
                                </button>
                            </div>
                            <div className="space-y-4 text-gray-700 max-h-96 overflow-y-auto">
                                <div className="space-y-3">
                                    {[
                                        { month: "January-February", activities: "Land preparation, nursery beds" },
                                        { month: "March", activities: "Main planting season - maize, beans, tobacco" },
                                        { month: "April", activities: "First weeding, fertilizer application" },
                                        { month: "May", activities: "Pest management, second weeding" },
                                        { month: "June", activities: "Pre-harvest preparations" },
                                        { month: "July", activities: "Main harvest - maize, beans, tobacco" },
                                        { month: "August", activities: "Second season planting" },
                                        { month: "September", activities: "Weeding, crop monitoring" },
                                        { month: "October", activities: "Pest control, maintenance" },
                                        { month: "November", activities: "Harvest preparation" },
                                        { month: "December", activities: "Second harvest, festive marketing" }
                                    ].map((item, idx) => (
                                        <div key={idx} className="p-3 bg-green-50 rounded-lg">
                                            <div className="font-bold text-green-800">{item.month}</div>
                                            <div className="text-sm text-gray-600">{item.activities}</div>
                                        </div>
                                    ))}
                                </div>
                                <div className="pt-4">
                                    <button 
                                        onClick={handleJoinFree}
                                        className="w-full bg-gradient-to-r from-green-600 to-green-700 text-white px-6 py-3 rounded-xl font-bold hover:shadow-lg transition-all"
                                    >
                                        Get Your Personalized Calendar
                                    </button>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            );
        }

        const root = ReactDOM.createRoot(document.getElementById('root'));
        root.render(<AgriConnectUganda />);
    </script>
</body>
</html>
