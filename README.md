# Drjongo-demo-landing-page
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Transform Your Body in 90 Days - Dr. Jon Go</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Arial', sans-serif;
            line-height: 1.6;
            color: #333;
            background: #fff;
        }
        
        .container {
            max-width: 800px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        .hero {
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
            color: white;
            padding: 60px 0;
            text-align: center;
        }
        
        .preheader {
            font-size: 14px;
            color: #ffd700;
            font-weight: bold;
            margin-bottom: 20px;
            letter-spacing: 1px;
        }
        
        .hero h1 {
            font-size: 42px;
            font-weight: bold;
            line-height: 1.2;
            margin-bottom: 20px;
        }
        
        .hero .subheader {
            font-size: 22px;
            margin-bottom: 30px;
            color: #e8f4ff;
        }
        
        .vsl-container {
            position: relative;
            margin: 30px 0;
            display: inline-block;
            cursor: pointer;
        }
        
        .vsl-thumbnail {
            width: 400px;
            height: 225px;
            background: linear-gradient(45deg, #667eea 0%, #764ba2 100%);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            box-shadow: 0 8px 25px rgba(0,0,0,0.3);
        }
        
        .play-button {
            width: 80px;
            height: 80px;
            background: rgba(255,255,255,0.9);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            transition: transform 0.3s ease;
        }
        
        .play-button:hover {
            transform: scale(1.1);
        }
        
        .play-button::after {
            content: '';
            width: 0;
            height: 0;
            border-left: 20px solid #2a5298;
            border-top: 12px solid transparent;
            border-bottom: 12px solid transparent;
            margin-left: 6px;
        }
        
        .cta-button {
            background: linear-gradient(45deg, #ff6b6b, #ee5a24);
            color: white;
            padding: 18px 40px;
            font-size: 20px;
            font-weight: bold;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            text-transform: uppercase;
            letter-spacing: 1px;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(238, 90, 36, 0.4);
            margin-top: 20px;
        }
        
        .cta-button:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(238, 90, 36, 0.6);
        }
        
        .section {
            padding: 80px 0;
        }
        
        .section:nth-child(even) {
            background: #f8f9fa;
        }
        
        .section h2 {
            font-size: 36px;
            margin-bottom: 30px;
            color: #2a5298;
            text-align: center;
            font-weight: bold;
        }
        
        .section p {
            font-size: 18px;
            margin-bottom: 20px;
            max-width: 700px;
            margin-left: auto;
            margin-right: auto;
        }
        
        .bold {
            font-weight: bold;
        }
        
        .caps {
            text-transform: uppercase;
            font-weight: bold;
        }
        
        .italic {
            font-style: italic;
        }
        
        .highlight {
            background: #ffd700;
            padding: 2px 6px;
            border-radius: 3px;
            font-weight: bold;
        }
        
        .bullet-list {
            max-width: 700px;
            margin: 40px auto;
        }
        
        .bullet-item {
            background: white;
            padding: 25px;
            margin: 20px 0;
            border-left: 5px solid #2a5298;
            box-shadow: 0 3px 10px rgba(0,0,0,0.1);
            border-radius: 0 8px 8px 0;
        }
        
        .bullet-item h3 {
            color: #2a5298;
            font-size: 20px;
            margin-bottom: 10px;
        }
        
        .testimonial {
            background: white;
            padding: 30px;
            margin: 30px auto;
            max-width: 600px;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            border-left: 5px solid #ffd700;
        }
        
        .testimonial-text {
            font-style: italic;
            font-size: 18px;
            margin-bottom: 15px;
        }
        
        .testimonial-author {
            font-weight: bold;
            color: #2a5298;
        }
        
        .faq-item {
            background: white;
            padding: 25px;
            margin: 15px 0;
            border-radius: 8px;
            box-shadow: 0 3px 10px rgba(0,0,0,0.1);
        }
        
        .faq-question {
            font-weight: bold;
            color: #2a5298;
            font-size: 18px;
            margin-bottom: 10px;
        }
        
        .guarantee-box {
            background: linear-gradient(45deg, #28a745, #20c997);
            color: white;
            padding: 40px;
            border-radius: 15px;
            text-align: center;
            margin: 40px 0;
            box-shadow: 0 8px 25px rgba(40, 167, 69, 0.3);
        }
        
        .guarantee-box h3 {
            font-size: 28px;
            margin-bottom: 20px;
        }
        
        .price-box {
            background: linear-gradient(45deg, #2a5298, #1e3c72);
            color: white;
            padding: 50px;
            border-radius: 15px;
            text-align: center;
            margin: 40px 0;
            box-shadow: 0 8px 25px rgba(42, 82, 152, 0.3);
        }
        
        .urgency-banner {
            background: linear-gradient(45deg, #ff6b6b, #ee5a24);
            color: white;
            padding: 20px;
            text-align: center;
            font-weight: bold;
            font-size: 18px;
            margin: 30px 0;
            border-radius: 8px;
        }
        
        @media (max-width: 768px) {
            .hero h1 {
                font-size: 32px;
            }
            
            .hero .subheader {
                font-size: 18px;
            }
            
            .vsl-thumbnail {
                width: 300px;
                height: 169px;
            }
            
            .section h2 {
                font-size: 28px;
            }
            
            .container {
                padding: 0 15px;
            }
        }
    </style>
</head>
<body>
    <!-- HERO SECTION -->
    <section class="hero">
        <div class="container">
            <div class="preheader">FOR BUSY PROFESSIONALS ONLY</div>
            
            <h1>Transform Your Body In <span class="highlight">90 DAYS</span> Using A Doctor's 30-Minute Daily System</h1>
            
            <div class="subheader">
                Without giving up your favorite foods, without grueling gym sessions, and without sacrificing your career success
            </div>
            
            <div class="vsl-container">
                <div class="vsl-thumbnail">
                    <div class="play-button"></div>
                </div>
            </div>
            
            <div style="margin-top: 30px;">
                <button class="cta-button">Get Started Today</button>
            </div>
        </div>
    </section>

    <!-- PROBLEM IDENTIFICATION -->
    <section class="section">
        <div class="container">
            <h2>You're Drowning In A Sea Of Broken Promises</h2>
            
            <p>Every Monday, you tell yourself <span class="italic">"This is it. This is the week I get my health back."</span></p>
            
            <p>But by Wednesday, you're back to grabbing whatever's fastest between meetings...</p>
            
            <p>Skipping workouts because you're drowning in deadlines...</p>
            
            <p>And feeling like a fraud when colleagues notice you're winded walking up the stairs to the conference room.</p>
            
            <p><span class="bold">You've tried the Instagram fitness influencer programs.</span> They demanded 2 hours at the gym daily. Who has that time when you're managing a team of 20?</p>
            
            <p><span class="bold">You've bought the meal delivery services.</span> $400 a week for bland cardboard that doesn't work with your client dinner schedule.</p>
            
            <p><span class="bold">You've downloaded every fitness app.</span> Perfect for people with predictable 9-to-5s. Useless when your "day" ends at 9 PM.</p>
            
            <p>Meanwhile, your energy crashes at 3 PM...</p>
            
            <p>Your confidence erodes every time you avoid the mirror...</p>
            
            <p>And you're terrified you're becoming that cautionary tale: successful professionally, but failing at everything else.</p>
            
            <p class="bold">But what if I told you there's a different way? A way that actually works for people who live in the real world...</p>
        </div>
    </section>

    <!-- ORIGIN STORY -->
    <section class="section">
        <div class="container">
            <h2>The 80-Hour Work Week That Changed Everything</h2>
            
            <p>Three years ago, I was exactly where you are now.</p>
            
            <p>Surgical resident. <span class="bold caps">EIGHTY-HOUR WORK WEEKS.</span> Living on hospital vending machine food and whatever I could grab between life-or-death situations.</p>
            
            <p>I gained 40 pounds in my first year of residency.</p>
            
            <p>Patients would ask if I was okay. <span class="italic">That's when you know it's bad.</span></p>
            
            <p>The breaking point came during a 30-hour shift. I caught my reflection in the OR window and didn't recognize myself.</p>
            
            <p><span class="bold">Here I was, literally saving lives, but I couldn't save my own health.</span></p>
            
            <p>Every fitness program I tried was designed by people who had never worked a real job. They lived in fantasy land where you could meal prep for 3 hours on Sunday and hit the gym at 6 AM every day.</p>
            
            <p>Their advice was useless when you're pulling consecutive all-nighters, eating whatever's available in a hospital cafeteria, and your "lunch break" is standing over a patient in surgery.</p>
            
            <p>That's when I realized: <span class="highlight">The entire fitness industry was built for people who don't actually work for a living.</span></p>
            
            <p>So I took everything I learned in medical school about human physiology...</p>
            
            <p>Combined it with everything I learned about efficiency in high-pressure situations...</p>
            
            <p>And created a system that actually works for people with <span class="italic">impossible</span> schedules.</p>
        </div>
    </section>

    <!-- SOLUTION REVELATION -->
    <section class="section">
        <div class="container">
            <h2>The Science-Based Professional Transformation System</h2>
            
            <p>Here's what I figured out during those brutal residency years:</p>
            
            <p><span class="bold">Most programs fail because they ignore the #1 constraint of busy professionals: TIME.</span></p>
            
            <p>They pile on complexity when you need simplicity.</p>
            
            <p>They demand perfection when you need flexibility.</p>
            
            <p>They give you theory when you need step-by-step systems.</p>
            
            <p>My approach is the complete opposite...</p>
            
            <p><span class="bold">Maximum results with minimum time investment.</span> 30 minutes per day. That's it.</p>
            
            <p><span class="bold">Built for chaos.</span> Works whether you're traveling, working late, or dealing with crisis mode at the office.</p>
            
            <p><span class="bold">Surgical precision.</span> Every minute is optimized. No wasted effort. No fluff.</p>
            
            <div class="bullet-list">
                <div class="bullet-item">
                    <h3>15-20 Minute Workouts That Outperform Hour-Long Gym Sessions</h3>
                    <p>Using metabolic conditioning principles I learned studying emergency medicine protocols. Your body gets more transformation stimulus in 20 minutes than most people get in 2 hours.</p>
                </div>
                
                <div class="bullet-item">
                    <h3>2-Hour Weekly Meal Prep That Feeds You All Week</h3>
                    <p>Averaging $3 per meal while your colleagues spend $20 on lunch. You'll never stress about "what to eat" again because the decision is already made.</p>
                </div>
                
                <div class="bullet-item">
                    <h3>Restaurant & Travel Strategies That Keep You On Track</h3>
                    <p>So you can handle client dinners, business trips, and social events without derailing your progress. You'll be the person who can eat anywhere and still look better every week.</p>
                </div>
            </div>
            
            <p><span class="bold">This isn't just theory.</span> I've personally maintained a 40-pound weight loss for over 10 years while building a surgical practice.</p>
            
            <p>I've helped over 200 busy professionals get the best results of their lives...</p>
            
            <p>And I did it all while working more hours than 99% of the population.</p>
        </div>
    </section>

    <!-- PRODUCT INTRODUCTION -->
    <section class="section">
        <div class="container">
            <h2>Introducing The Professional Body Transformation Program</h2>
            
            <p>This is the exact system I wish I'd had during my residency.</p>
            
            <p>The one that would've saved me years of frustration, thousands of dollars on failed programs, and the crushing feeling that I had to choose between career success and personal health.</p>
            
            <p><span class="bold">This program is different because it was built by someone who actually lives your life.</span></p>
            
            <p>I know what it's like to work through lunch...</p>
            
            <p>To get home at 9 PM and still need to prep for tomorrow...</p>
            
            <p>To travel 3 weeks out of the month...</p>
            
            <p>To have "networking dinners" that destroy most people's diets...</p>
            
            <p>And to need a system that works even when everything else in your life is falling apart.</p>
            
            <div class="bullet-list">
                <div class="bullet-item">
                    <h3>Phase 1: Diagnostics & Blueprint (Weeks 1-2)</h3>
                    <p>We calculate your exact nutritional needs, design your personalized meal planning system, and optimize your sleep schedule around your work demands. No generic one-size-fits-all approach.</p>
                </div>
                
                <div class="bullet-item">
                    <h3>Phase 2: Transform (Weeks 3-10)</h3>
                    <p>This is where the magic happens. You'll master the 15-20 minute workout sequences, learn my "ingredient hacking" techniques for any restaurant, and build bulletproof habits that stick even during your busiest periods.</p>
                </div>
                
                <div class="bullet-item">
                    <h3>Phase 3: Fine-Tune & Forever (Weeks 11-13+)</h3>
                    <p>We lock in your maintenance strategies, troubleshoot any challenges, and make sure you can sustain these results for the next 10+ years. This is where you become your own health expert.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- OFFER STRUCTURE -->
    <section class="section">
        <div class="container">
            <h2>Everything You Get Inside The Program</h2>
            
            <div class="bullet-list">
                <div class="bullet-item">
                    <h3>Complete 13-Week Transformation System</h3>
                    <p>Step-by-step video modules that walk you through exactly what to do each day. No guesswork. No confusion. Just follow the system and get results.</p>
                </div>
                
                <div class="bullet-item">
                    <h3>Bi-Monthly Personal Zoom Calls With Me</h3>
                    <p>Direct access to troubleshoot challenges, optimize your approach, and make sure you stay on track. This is like having a personal trainer and nutritionist who actually understands your lifestyle.</p>
                </div>
                
                <div class="bullet-item">
                    <h3>AI-Assisted Nutrition Tracking & Planning</h3>
                    <p>Technology that adapts to your schedule, suggests meals based on your preferences, and keeps you accountable without the tedious food logging that makes most people quit.</p>
                </div>
                
                <div class="bullet-item">
                    <h3>Travel & Restaurant Strategy Guides</h3>
                    <p>Specific protocols for maintaining your results during business trips, client dinners, and social events. You'll never have to choose between your career and your health again.</p>
                </div>
                
                <div class="bullet-item">
                    <h3>Emergency Protocol Troubleshooting</h3>
                    <p>What to do when life explodes (and it will). Crisis management strategies that keep you from losing months of progress during stressful periods.</p>
                </div>
            </div>
            
            <div class="guarantee-box">
                <h3>100% Transformation Guarantee</h3>
                <p>Follow the system for 90 days. If you don't see significant improvement in your body composition, energy levels, and confidence, I'll work with you personally until you do - or refund every penny.</p>
                <p><span class="bold">You have nothing to lose except the weight, the fatigue, and the frustration.</span></p>
            </div>
            
            <div class="price-box">
                <p style="font-size: 24px; margin-bottom: 20px;">Complete Program Investment</p>
                <button class="cta-button" style="margin: 20px 0;">Book Your Strategy Call Now</button>
                <p style="font-size: 16px; margin-top: 20px;">Due to the personal attention involved, I only work with 10 new clients per month.</p>
            </div>
            
            <div class="urgency-banner">
                <p>⚠️ SPOTS FILLING FAST: Only 3 positions remaining for January start dates. Program closes when capacity is reached.</p>
            </div>
            
            <div style="text-align: center; margin: 40px 0;">
                <button class="cta-button">Claim Your Spot Before It's Gone</button>
            </div>
        </div>
    </section>

    <!-- FAQ SECTION -->
    <section class="section">
        <div class="container">
            <h2>The Questions Every Smart Professional Asks</h2>
            
            <div class="faq-item">
                <div class="faq-question">Q: "I barely have time to sleep. How can I possibly fit this in?"</div>
                <p>This program was literally designed during 80-hour work weeks. The maximum time commitment is 30 minutes per day - less time than most people spend scrolling social media. Plus, the energy boost you'll get means you'll actually be more productive at work, not less.</p>
            </div>
            
            <div class="faq-item">
                <div class="faq-question">Q: "I travel constantly for work. Will this still work?"</div>
                <p>Absolutely. I have specific protocols for hotel gyms, airport food, client dinners, and time zone changes. Some of my best results have come from executives who travel 75% of the time. The system adapts to you, not the other way around.</p>
            </div>
            
            <div class="faq-item">
                <div class="faq-question">Q: "I've tried everything. How is this different?"</div>
                <p>Everything else was created by people who've never had a real job. This system was built and tested in the most demanding work environment possible - a surgical residency. It's the only program designed specifically for people with impossible schedules and real-world constraints.</p>
            </div>
            
            <div class="faq-item">
                <div class="faq-question">Q: "What if I can't stick to it perfectly?"</div>
                <p>Perfect adherence is not required. This system is built for 80% compliance because that's reality when you have a demanding career. The protocols account for busy weeks, travel, stress, and all the other things that derail typical programs.</p>
            </div>
            
            <div class="faq-item">
                <div class="faq-question">Q: "I'm not tech-savvy. Is this program complicated?"</div>
                <p>Everything is designed for busy professionals, not tech experts. If you can use email and watch videos, you can follow this program. The technology enhances the experience but isn't required for success.</p>
            </div>
            
            <div style="text-align: center; margin: 50px 0;">
                <button class="cta-button">Stop Making Excuses - Transform Your Body Today</button>
            </div>
        </div>
    </section>

    <script>
        // Add click handlers for CTA buttons
        document.querySelectorAll('.cta-button').forEach(button => {
            button.addEventListener('click', function() {
                alert('Redirecting to booking system...');
                // In real implementation, this would redirect to booking/payment system
            });
        });
        
        // Add click handler for VSL
        document.querySelector('.vsl-container').addEventListener('click', function() {
            alert('Video would play here...');
            // In real implementation, this would open video player
        });
    </script>
</body>
</html>
