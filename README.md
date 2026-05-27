<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Future Tense Practice - Will/Shall Exercises</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }
        
        .container {
            max-width: 900px;
            margin: 0 auto;
            background: white;
            border-radius: 15px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            overflow: hidden;
        }
        
        .header {
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            color: white;
            padding: 30px;
            text-align: center;
        }
        
        .header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }
        
        .header p {
            font-size: 1.2em;
            opacity: 0.9;
        }
        
        .slide-container {
            padding: 30px;
        }
        
        .slide {
            display: none;
            animation: fadeIn 0.5s ease-in-out;
        }
        
        .slide.active {
            display: block;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .slide-header {
            background: #4a6fa5;
            color: white;
            padding: 15px 20px;
            border-radius: 10px 10px 0 0;
            margin: -30px -30px 20px -30px;
        }
        
        .slide-header h2 {
            font-size: 1.5em;
        }
        
        .content {
            padding: 20px;
            background: #f8f9fa;
            border-radius: 10px;
            min-height: 400px;
        }
        
        .explanation {
            background: white;
            padding: 20px;
            border-radius: 10px;
            margin-bottom: 20px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        
        .explanation h3 {
            color: #4a6fa5;
            margin-bottom: 15px;
            border-bottom: 2px solid #4a6fa5;
            padding-bottom: 10px;
        }
        
        .explanation ul {
            line-height: 1.8;
            color: #333;
        }
        
        .explanation li {
            margin-bottom: 10px;
        }
        
        .formula {
            background: #e8f4f8;
            padding: 15px;
            border-left: 4px solid #4a6fa5;
            margin: 15px 0;
            font-family: monospace;
            font-size: 1.1em;
        }
        
        .exercise {
            margin-bottom: 25px;
            padding: 20px;
            background: white;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        
        .exercise h3 {
            color: #2c3e50;
            margin-bottom: 15px;
        }
        
        .exercise p {
            margin-bottom: 15px;
            color: #555;
            line-height: 1.6;
        }
        
        .multiple-choice {
            margin: 15px 0;
        }
        
        .multiple-choice label {
            display: block;
            margin: 10px 0;
            padding: 12px;
            background: #f8f9fa;
            border: 2px solid #ddd;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.3s;
            font-weight: 500;
        }
        
        .multiple-choice label:hover {
            background: #e8f4f8;
            border-color: #4a6fa5;
        }
        
        .multiple-choice input[type="radio"] {
            display: none;
        }
        
        .multiple-choice input[type="radio"]:checked + label {
            background: #4a6fa5;
            color: white;
            border-color: #4a6fa5;
        }
        
        .fill-blank {
            display: flex;
            align-items: center;
            gap: 10px;
            margin: 10px 0;
            flex-wrap: wrap;
        }
        
        .fill-blank input {
            padding: 8px 12px;
            border: 2px solid #ddd;
            border-radius: 6px;
            font-size: 1em;
            min-width: 120px;
            transition: border-color 0.3s;
        }
        
        .fill-blank input:focus {
            outline: none;
            border-color: #4a6fa5;
        }
        
        .sentence-transform {
            background: #fff9e6;
            padding: 15px;
            border-radius: 8px;
            margin: 10px 0;
        }
        
        .sentence-transform input {
            width: 100%;
            padding: 10px;
            border: 2px solid #ddd;
            border-radius: 6px;
            font-size: 1em;
            margin: 5px 0;
        }
        
        .matching {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            margin: 20px 0;
        }
        
        .matching-column {
            background: #f8f9fa;
            padding: 15px;
            border-radius: 8px;
        }
        
        .matching-column h4 {
            color: #4a6fa5;
            margin-bottom: 10px;
        }
        
        .match-item {
            padding: 10px;
            margin: 8px 0;
            background: white;
            border: 2px solid #ddd;
            border-radius: 6px;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .match-item:hover {
            background: #e8f4f8;
            border-color: #4a6fa5;
        }
        
        .match-item.selected {
            background: #4a6fa5;
            color: white;
            border-color: #4a6fa5;
        }
        
        .btn {
            display: inline-block;
            padding: 12px 24px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-size: 1em;
            font-weight: 600;
            transition: all 0.3s;
            margin: 5px;
        }
        
        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
        }
        
        .btn:active {
            transform: translateY(0);
        }
        
        .btn-primary {
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
        }
        
        .btn-success {
            background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
        }
        
        .btn-danger {
            background: linear-gradient(135deg, #fa709a 0%, #fee140 100%);
        }
        
        .navigation {
            display: flex;
            justify-content: space-between;
            margin-top: 30px;
            padding: 20px 0;
            border-top: 2px solid #eee;
        }
        
        .feedback {
            margin-top: 20px;
            padding: 15px;
            border-radius: 8px;
            display: none;
        }
        
        .feedback.correct {
            background: #d4edda;
            color: #155724;
            border: 2px solid #c3e6cb;
            display: block;
        }
        
        .feedback.incorrect {
            background: #f8d7da;
            color: #721c24;
            border: 2px solid #f5c6cb;
            display: block;
        }
        
        .score {
            font-size: 1.2em;
            font-weight: bold;
            color: #4a6fa5;
            margin: 10px 0;
        }
        
        .progress {
            display: flex;
            justify-content: center;
            margin: 20px 0;
            gap: 10px;
        }
        
        .progress-dot {
            width: 12px;
            height: 12px;
            border-radius: 50%;
            background: #ddd;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .progress-dot.active {
            background: #4a6fa5;
            transform: scale(1.2);
        }
        
        .progress-dot.completed {
            background: #28a745;
        }
        
        .example {
            background: #e7f3ff;
            padding: 15px;
            border-left: 4px solid #4a6fa5;
            margin: 15px 0;
            border-radius: 0 8px 8px 0;
        }
        
        .example strong {
            color: #4a6fa5;
        }
        
        .grid-2 {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }
        
        @media (max-width: 768px) {
            .grid-2, .matching {
                grid-template-columns: 1fr;
            }
            
            .header h1 {
                font-size: 1.8em;
            }
            
            .content {
                padding: 15px;
            }
        }
        
        .hidden {
            display: none;
        }
        
        .table-container {
            overflow-x: auto;
        }
        
        table {
            width: 100%;
            border-collapse: collapse;
            margin: 20px 0;
        }
        
        th, td {
            padding: 12px;
            text-align: left;
            border-bottom: 1px solid #ddd;
        }
        
        th {
            background: #4a6fa5;
            color: white;
            font-weight: 600;
        }
        
        tr:hover {
            background: #f8f9fa;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>📚 Future Tense Practice</h1>
            <p>Interactive Exercises - Will & Shall</p>
        </div>
        
        <div class="slide-container">
            <!-- Slide 1: Introduction -->
            <div class="slide active" id="slide-1">
                <div class="slide-header">
                    <h2>🎯 Introduction to Future Tense</h2>
                </div>
                <div class="content">
                    <div class="explanation">
                        <h3>How to Form the Future Simple Tense</h3>
                        <p>The future simple tense is used to talk about actions that will happen in the future.</p>
                        
                        <div class="formula">
                            <strong>Subject + will + base verb + object/complement</strong>
                        </div>
                        
                        <h4>Key Points:</h4>
                        <ul>
                            <li><strong>Affirmative:</strong> I/You/He/She/It/We/They + will + verb</li>
                            <li><strong>Negative:</strong> I/You/He/She/It/We/They + will not (won't) + verb</li>
                            <li><strong>Questions:</strong> Will + subject + verb?</li>
                            <li><strong>Short forms:</strong> I'll, you'll, he'll, she'll, it'll, we'll, they'll, won't</li>
                        </ul>
                        
                        <h4>Examples:</h4>
                        <div class="example">
                            <p><strong>Affirmative:</strong> She <strong>will be</strong> at work tomorrow.</p>
                            <p><strong>Negative:</strong> I <strong>won't be</strong> here tomorrow.</p>
                            <p><strong>Question:</strong> <strong>Will</strong> you <strong>eat</strong> with us?</p>
                        </div>
                    </div>
                    
                    <div class="navigation">
                        <button class="btn btn-primary" onclick="nextSlide()">Start Exercises →</button>
                    </div>
                </div>
            </div>
            
            <!-- Slide 2: Multiple Choice Exercise -->
            <div class="slide" id="slide-2">
                <div class="slide-header">
                    <h2>✅ Exercise 1: Multiple Choice</h2>
                </div>
                <div class="content">
                    <div class="exercise">
                        <h3>Choose the correct future form</h3>
                        <p>Select the correct answer for each sentence.</p>
                        
                        <div class="multiple-choice">
                            <p><strong>1. Sarah ______ at work tomorrow.</strong></p>
                            <input type="radio" id="q1a" name="q1" value="a">
                            <label for="q1a">a) is</label>
                            <input type="radio" id="q1b" name="q1" value="b">
                            <label for="q1b">b) will be</label>
                            <input type="radio" id="q1c" name="q1" value="c">
                            <label for="q1c">c) was</label>
                        </div>
                        
                        <div class="multiple-choice">
                            <p><strong>2. We ______ probably go out this evening.</strong></p>
                            <input type="radio" id="q2a" name="q2" value="a">
                            <label for="q2a">a) will</label>
                            <input type="radio" id="q2b" name="q2" value="b">
                            <label for="q2b">b) are</label>
                            <input type="radio" id="q2c" name="q2" value="c">
                            <label for="q2c">c) were</label>
                        </div>
                        
                        <div class="multiple-choice">
                            <p><strong>3. ______ you be at home this evening?</strong></p>
                            <input type="radio" id="q3a" name="q3" value="a">
                            <label for="q3a">a) Will</label>
                            <input type="radio" id="q3b" name="q3" value="b">
                            <label for="q3b">b) Are</label>
                            <input type="radio" id="q3c" name="q3" value="c">
                            <label for="q3c">c) Do</label>
                        </div>
                        
                        <div class="multiple-choice">
                            <p><strong>4. I think Kelly ______ the exam.</strong></p>
                            <input type="radio" id="q4a" name="q4" value="a">
                            <label for="q4a">a) will pass</label>
                            <input type="radio" id="q4b" name="q4" value="b">
                            <label for="q4b">b) passes</label>
                            <input type="radio" id="q4c" name="q4" value="c">
                            <label for="q4c">c) pass</label>
                        </div>
                        
                        <div class="multiple-choice">
                            <p><strong>5. The birds ______ it.</strong></p>
                            <input type="radio" id="q5a" name="q5" value="a">
                            <label for="q5a">a) will eat</label>
                            <input type="radio" id="q5b" name="q5" value="b">
                            <label for="q5b">b) eat</label>
                            <input type="radio" id="q5c" name="q5" value="c">
                            <label for="q5c">c) eats</label>
                        </div>
                        
                        <button class="btn btn-success" onclick="checkMultipleChoice()">Check Answers</button>
                        <div class="feedback" id="mc-feedback"></div>
                    </div>
                    
                    <div class="navigation">
                        <button class="btn" onclick="prevSlide()">← Back</button>
                        <button class="btn" onclick="nextSlide()">Next →</button>
                    </div>
                </div>
            </div>
            
            <!-- Slide 3: Fill in the Blanks -->
            <div class="slide" id="slide-3">
                <div class="slide-header">
                    <h2>📝 Exercise 2: Fill in the Blanks</h2>
                </div>
                <div class="content">
                    <div class="exercise">
                        <h3>Complete the sentences with the correct future form</h3>
                        <p>Use 'will' or 'won't' + base verb. Use contractions where possible.</p>
                        
                        <div class="fill-blank">
                            <span>1. Tomorrow she</span>
                            <input type="text" id="blank1">
                            <span>in Rome.</span>
                        </div>
                        
                        <div class="fill-blank">
                            <span>2. I</span>
                            <input type="text" id="blank2">
                            <span>here tomorrow.</span>
                        </div>
                        
                        <div class="fill-blank">
                            <span>3. You</span>
                            <input type="text" id="blank3">
                            <span>me this evening.</span>
                        </div>
                        
                        <div class="fill-blank">
                            <span>4. The birds</span>
                            <input type="text" id="blank4">
                            <span>it.</span>
                        </div>
                        
                        <div class="fill-blank">
                            <span>5. We</span>
                            <input type="text" id="blank5">
                            <span>out this evening.</span>
                        </div>
                        
                        <div class="fill-blank">
                            <span>6. She</span>
                            <input type="text" id="blank6">
                            <span>at work at 11 o'clock.</span>
                        </div>
                        
                        <div class="fill-blank">
                            <span>7.</span>
                            <input type="text" id="blank7">
                            <span>sleep if you drink coffee?</span>
                        </div>
                        
                        <button class="btn btn-success" onclick="checkFillBlanks()">Check Answers</button>
                        <div class="feedback" id="fb-feedback"></div>
                    </div>
                    
                    <div class="navigation">
                        <button class="btn" onclick="prevSlide()">← Back</button>
                        <button class="btn" onclick="nextSlide()">Next →</button>
                    </div>
                </div>
            </div>
            
            <!-- Slide 4: Negative Forms -->
            <div class="slide" id="slide-4">
                <div class="slide-header">
                    <h2>❌ Exercise 3: Negative Forms</h2>
                </div>
                <div class="content">
                    <div class="exercise">
                        <h3>Write the negative form of each sentence</h3>
                        <p>Transform the affirmative sentences into negative ones.</p>
                        
                        <div class="sentence-transform">
                            <p><strong>Example:</strong> I will be here tomorrow. → I <em>won't be</em> here tomorrow.</p>
                        </div>
                        
                        <div class="sentence-transform">
                            <p><strong>1. She will pass the exam.</strong></p>
                            <input type="text" id="neg1">
                        </div>
                        
                        <div class="sentence-transform">
                            <p><strong>2. We will go to the cinema.</strong></p>
                            <input type="text" id="neg2">
                        </div>
                        
                        <div class="sentence-transform">
                            <p><strong>3. I will be at home this evening.</strong></p>
                            <input type="text" id="neg3">
                        </div>
                        
                        <div class="sentence-transform">
                            <p><strong>4. They will eat dinner at 7 PM.</strong></p>
                            <input type="text" id="neg4">
                        </div>
                        
                        <div class="sentence-transform">
                            <p><strong>5. He will call you later.</strong></p>
                            <input type="text" id="neg5">
                        </div>
                        
                        <button class="btn btn-success" onclick="checkNegatives()">Check Answers</button>
                        <div class="feedback" id="neg-feedback"></div>
                    </div>
                    
                    <div class="navigation">
                        <button class="btn" onclick="prevSlide()">← Back</button>
                        <button class="btn" onclick="nextSlide()">Next →</button>
                    </div>
                </div>
            </div>
            
            <!-- Slide 5: Questions -->
            <div class="slide" id="slide-5">
                <div class="slide-header">
                    <h2>❓ Exercise 4: Forming Questions</h2>
                </div>
                <div class="content">
                    <div class="exercise">
                        <h3>Create questions using 'will'</h3>
                        <p>Form questions from the given statements.</p>
                        
                        <div class="example">
                            <p><strong>Example:</strong> You will be at home. → <em>Will you be at home?</em></p>
                        </div>
                        
                        <div class="grid-2">
                            <div>
                                <div class="sentence-transform">
                                    <p><strong>1. She will come to the party.</strong></p>
                                    <input type="text" id="q1">
                                </div>
                                
                                <div class="sentence-transform">
                                    <p><strong>2. They will finish the project.</strong></p>
                                    <input type="text" id="q2">
                                </div>
                                
                                <div class="sentence-transform">
                                    <p><strong>3. He will help you.</strong></p>
                                    <input type="text" id="q3">
                                </div>
                            </div>
                            
                            <div>
                                <div class="sentence-transform">
                                    <p><strong>4. You will understand the lesson.</strong></p>
                                    <input type="text" id="q4">
                                </div>
                                
                                <div class="sentence-transform">
                                    <p><strong>5. It will rain tomorrow.</strong></p>
                                    <input type="text" id="q5">
                                </div>
                                
                                <div class="sentence-transform">
                                    <p><strong>6. We will be late.</strong></p>
                                    <input type="text" id="q6">
                                </div>
                            </div>
                        </div>
                        
                        <button class="btn btn-success" onclick="checkQuestions()">Check Answers</button>
                        <div class="feedback" id="q-feedback"></div>
                    </div>
                    
                    <div class="navigation">
                        <button class="btn" onclick="prevSlide()">← Back</button>
                        <button class="btn" onclick="nextSlide()">Next →</button>
                    </div>
                </div>
            </div>
            
            <!-- Slide 6: Matching Exercise -->
            <div class="slide" id="slide-6">
                <div class="slide-header">
                    <h2>🔗 Exercise 5: Matching</h2>
                </div>
                <div class="content">
                    <div class="exercise">
                        <h3>Match the sentences with their future forms</h3>
                        <p>Click to select two items to match them.</p>
                        
                        <div class="matching">
                            <div class="matching-column">
                                <h4>Present/Future Statements</h4>
                                <div class="match-item" onclick="selectItem(this, 'left')">She is at work now.</div>
                                <div class="match-item" onclick="selectItem(this, 'left')">We go to the cinema.</div>
                                <div class="match-item" onclick="selectItem(this, 'left')">I am at home.</div>
                                <div class="match-item" onclick="selectItem(this, 'left')">They eat dinner.</div>
                                <div class="match-item" onclick="selectItem(this, 'left')">He calls me.</div>
                            </div>
                            
                            <div class="matching-column">
                                <h4>Future Forms</h4>
                                <div class="match-item" onclick="selectItem(this, 'right')">She will be at work tomorrow.</div>
                                <div class="match-item" onclick="selectItem(this, 'right')">We will go to the cinema on Saturday.</div>
                                <div class="match-item" onclick="selectItem(this, 'right')">I will be at home this evening.</div>
                                <div class="match-item" onclick="selectItem(this, 'right')">They will eat dinner at 8 PM.</div>
                                <div class="match-item" onclick="selectItem(this, 'right')">He will call me later.</div>
                            </div>
                        </div>
                        
                        <button class="btn btn-success" onclick="checkMatching()">Check Matches</button>
                        <button class="btn btn-danger" onclick="resetMatching()">Reset</button>
                        <div class="feedback" id="match-feedback"></div>
                    </div>
                    
                    <div class="navigation">
                        <button class="btn" onclick="prevSlide()">← Back</button>
                        <button class="btn" onclick="nextSlide()">Next →</button>
                    </div>
                </div>
            </div>
            
            <!-- Slide 7: Sentence Transformation -->
            <div class="slide" id="slide-7">
                <div class="slide-header">
                    <h2>🔄 Exercise 6: Sentence Transformation</h2>
                </div>
                <div class="content">
                    <div class="exercise">
                        <h3>Transform sentences using future tense</h3>
                        <p>Rewrite the sentences using the future simple tense.</p>
                        
                        <div class="sentence-transform">
                            <p><strong>1. (I / think / it / rain / tomorrow)</strong></p>
                            <input type="text" id="trans1">
                        </div>
                        
                        <div class="sentence-transform">
                            <p><strong>2. (She / not / be / here / next week)</strong></p>
                            <input type="text" id="trans2">
                        </div>
                        
                        <div class="sentence-transform">
                            <p><strong>3. (you / finish / your homework / tonight?)</strong></p>
                            <input type="text" id="trans3">
                        </div>
                        
                        <div class="sentence-transform">
                            <p><strong>4. (They / travel / to Japan / next year)</strong></p>
                            <input type="text" id="trans4">
                        </div>
                        
                        <div class="sentence-transform">
                            <p><strong>5. (He / not / pass / the test)</strong></p>
                            <input type="text" id="trans5">
                        </div>
                        
                        <button class="btn btn-success" onclick="checkTransformations()">Check Answers</button>
                        <div class="feedback" id="trans-feedback"></div>
                    </div>
                    
                    <div class="navigation">
                        <button class="btn" onclick="prevSlide()">← Back</button>
                        <button class="btn" onclick="nextSlide()">Next →</button>
                    </div>
                </div>
            </div>
            
            <!-- Slide 8: Mixed Practice -->
            <div class="slide" id="slide-8">
                <div class="slide-header">
                    <h2>🎲 Exercise 7: Mixed Practice</h2>
                </div>
                <div class="content">
                    <div class="exercise">
                        <h3>Complete the conversation</h3>
                        <p>Fill in the blanks in the following dialogue using the correct future form.</p>
                        
                        <div style="background: white; padding: 20px; border-radius: 10px; margin: 20px 0;">
                            <p><strong>A:</strong> What <input type="text" id="mix1" style="width: 100px;"> this weekend?</p>
                            <p><strong>B:</strong> I <input type="text" id="mix2" style="width: 100px;"> my grandparents.</p>
                            <p><strong>A:</strong> That sounds nice! <input type="text" id="mix3" style="width: 100px;"> stay there long?</p>
                            <p><strong>B:</strong> No, I <input type="text" id="mix4" style="width: 100px;"> long. Just for a day.</p>
                            <p><strong>A:</strong> I think it <input type="text" id="mix5" style="width: 100px;"> a great time!</p>
                            <p><strong>B:</strong> Yes, and they <input type="text" id="mix6" style="width: 100px;"> happy to see me.</p>
                        </div>
                        
                        <button class="btn btn-success" onclick="checkMixed()">Check Conversation</button>
                        <div class="feedback" id="mix-feedback"></div>
                    </div>
                    
                    <div class="navigation">
                        <button class="btn" onclick="prevSlide()">← Back</button>
                        <button class="btn" onclick="nextSlide()">Next →</button>
                    </div>
                </div>
            </div>
            
            <!-- Slide 9: Review and Summary -->
            <div class="slide" id="slide-9">
                <div class="slide-header">
                    <h2>📊 Review & Summary</h2>
                </div>
                <div class="content">
                    <div class="explanation">
                        <h3>Future Simple Tense Summary</h3>
                        
                        <table>
                            <tr>
                                <th>Form</th>
                                <th>Structure</th>
                                <th>Example</th>
                            </tr>
                            <tr>
                                <td><strong>Affirmative</strong></td>
                                <td>Subject + will + base verb</td>
                                <td>She will come tomorrow.</td>
                            </tr>
                            <tr>
                                <td><strong>Negative</strong></td>
                                <td>Subject + will not/won't + base verb</td>
                                <td>He won't be here.</td>
                            </tr>
                            <tr>
                                <td><strong>Question</strong></td>
                                <td>Will + subject + base verb?</td>
                                <td>Will you help me?</td>
                            </tr>
                            <tr>
                                <td><strong>Short Answers</strong></td>
                                <td>Yes, I will. / No, I won't.</td>
                                <td>Yes, she will.</td>
                            </tr>
                        </table>
                        
                        <h4>Common Uses:</h4>
                        <ul>
                            <li>Predictions: <em>It will rain tomorrow.</em></li>
                            <li>Spontaneous decisions: <em>I'll help you!</em></li>
                            <li>Promises: <em>I'll call you later.</em></li>
                            <li>Offers: <em>I'll carry that for you.</em></li>
                            <li>Future facts: <em>She'll be 18 next month.</em></li>
                        </ul>
                    </div>
                    
                    <div class="exercise">
                        <h3>Your Progress</h3>
                        <div class="score" id="final-score">Exercises completed: <span id="completed-count">0</span>/7</div>
                        <div class="progress" id="final-progress"></div>
                    </div>
                    
                    <div class="navigation">
                        <button class="btn" onclick="prevSlide()">← Back</button>
                        <button class="btn btn-primary" onclick="restartQuiz()">Restart All Exercises</button>
                    </div>
                </div>
            </div>
        </div>
        
        <div class="progress" id="main-progress"></div>
    </div>
    
    <script>
        let currentSlide = 1;
        const totalSlides = 9;
        let completedExercises = new Set();
        
        // Initialize progress dots
        function initProgress() {
            const progressContainer = document.getElementById('main-progress');
            progressContainer.innerHTML = '';
            for (let i = 1; i <= totalSlides - 1; i++) {
                const dot = document.createElement('div');
                dot.className = 'progress-dot';
                dot.onclick = () => goToSlide(i);
                progressContainer.appendChild(dot);
            }
            updateProgress();
        }
        
        // Update progress visualization
        function updateProgress() {
            const dots = document.querySelectorAll('.progress-dot');
            dots.forEach((dot, index) => {
                dot.classList.remove('active', 'completed');
                if (index + 1 === currentSlide - 1) {
                    dot.classList.add('active');
                }
                if (completedExercises.has(index + 1)) {
                    dot.classList.add('completed');
                }
            });
            
            document.getElementById('completed-count').textContent = completedExercises.size;
        }
        
        // Navigation functions
        function nextSlide() {
            if (currentSlide < totalSlides) {
                document.getElementById(`slide-${currentSlide}`).classList.remove('active');
                currentSlide++;
                document.getElementById(`slide-${currentSlide}`).classList.add('active');
                updateProgress();
            }
        }
        
        function prevSlide() {
            if (currentSlide > 1) {
                document.getElementById(`slide-${currentSlide}`).classList.remove('active');
                currentSlide--;
                document.getElementById(`slide-${currentSlide}`).classList.add('active');
                updateProgress();
            }
        }
        
        function goToSlide(slideNum) {
            document.getElementById(`slide-${currentSlide}`).classList.remove('active');
            currentSlide = slideNum + 1;
            document.getElementById(`slide-${currentSlide}`).classList.add('active');
            updateProgress();
        }
        
        // Exercise 1: Multiple Choice
        function checkMultipleChoice() {
            const answers = {
                q1: 'b',
                q2: 'a',
                q3: 'a',
                q4: 'a',
                q5: 'a'
            };
            
            let allCorrect = true;
            let score = 0;
            
            for (let q in answers) {
                const selected = document.querySelector(`input[name="${q}"]:checked`);
                if (!selected || selected.value !== answers[q]) {
                    allCorrect = false;
                } else {
                    score++;
                }
            }
            
            const feedback = document.getElementById('mc-feedback');
            if (allCorrect) {
                feedback.className = 'feedback correct';
                feedback.innerHTML = `✅ Perfect! All answers are correct! (${score}/5)`;
                completedExercises.add(1);
            } else {
                feedback.className = 'feedback incorrect';
                feedback.innerHTML = `❌ Some answers are incorrect. You got ${score}/5 correct.`;
            }
            updateProgress();
        }
        
        // Exercise 2: Fill in the Blanks
        function checkFillBlanks() {
            const answers = {
                blank1: "will be",
                blank2: "won't be",
                blank3: "will call",
                blank4: "will eat",
                blank5: "won't go",
                blank6: "will be",
                blank7: "Will you"
            };
            
            let allCorrect = true;
            let score = 0;
            
            for (let id in answers) {
                const input = document.getElementById(id);
                if (!input || input.value.toLowerCase().trim() !== answers[id].toLowerCase()) {
                    allCorrect = false;
                    input.style.borderColor = '#f5576c';
                } else {
                    score++;
                    input.style.borderColor = '#28a745';
                }
            }
            
            const feedback = document.getElementById('fb-feedback');
            if (allCorrect) {
                feedback.className = 'feedback correct';
                feedback.innerHTML = `✅ Excellent! All blanks are filled correctly! (${score}/7)`;
                completedExercises.add(2);
            } else {
                feedback.className = 'feedback incorrect';
                feedback.innerHTML = `❌ Some answers are incorrect. You got ${score}/7 correct.`;
            }
            updateProgress();
        }
        
        // Exercise 3: Negative Forms
        function checkNegatives() {
            const answers = {
                neg1: "She won't pass the exam.",
                neg2: "We won't go to the cinema.",
                neg3: "I won't be at home this evening.",
                neg4: "They won't eat dinner at 7 PM.",
                neg5: "He won't call you later."
            };
            
            let allCorrect = true;
            let score = 0;
            
            for (let id in answers) {
                const input = document.getElementById(id);
                if (!input || input.value.trim().toLowerCase() !== answers[id].toLowerCase()) {
                    allCorrect = false;
                    input.style.borderColor = '#f5576c';
                } else {
                    score++;
                    input.style.borderColor = '#28a745';
                }
            }
            
            const feedback = document.getElementById('neg-feedback');
            if (allCorrect) {
                feedback.className = 'feedback correct';
                feedback.innerHTML = `✅ Perfect! All negative forms are correct! (${score}/5)`;
                completedExercises.add(3);
            } else {
                feedback.className = 'feedback incorrect';
                feedback.innerHTML = `❌ Some answers are incorrect. You got ${score}/5 correct.`;
            }
            updateProgress();
        }
        
        // Exercise 4: Questions
        function checkQuestions() {
            const answers = {
                q1: "Will she come to the party?",
                q2: "Will they finish the project?",
                q3: "Will he help you?",
                q4: "Will you understand the lesson?",
                q5: "Will it rain tomorrow?",
                q6: "Will we be late?"
            };
            
            let allCorrect = true;
            let score = 0;
            
            for (let id in answers) {
                const input = document.getElementById(id);
                if (!input || input.value.trim().toLowerCase() !== answers[id].toLowerCase()) {
                    allCorrect = false;
                    input.style.borderColor = '#f5576c';
                } else {
                    score++;
                    input.style.borderColor = '#28a745';
                }
            }
            
            const feedback = document.getElementById('q-feedback');
            if (allCorrect) {
                feedback.className = 'feedback correct';
                feedback.innerHTML = `✅ Excellent! All questions are correctly formed! (${score}/6)`;
                completedExercises.add(4);
            } else {
                feedback.className = 'feedback incorrect';
                feedback.innerHTML = `❌ Some answers are incorrect. You got ${score}/6 correct.`;
            }
            updateProgress();
        }
        
        // Exercise 5: Matching
        let selectedItems = [];
        
        function selectItem(element, side) {
            if (element.classList.contains('selected')) {
                element.classList.remove('selected');
                selectedItems = selectedItems.filter(item => item.element !== element);
            } else {
                if (selectedItems.length >= 2) {
                    selectedItems[0].element.classList.remove('selected');
                    selectedItems = selectedItems.slice(1);
                }
                element.classList.add('selected');
                selectedItems.push({ element, side });
                
                if (selectedItems.length === 2) {
                    const leftText = selectedItems.find(i => i.side === 'left').element.textContent;
                    const rightText = selectedItems.find(i => i.side === 'right').element.textContent;
                    
                    const matches = {
                        "She is at work now.": "She will be at work tomorrow.",
                        "We go to the cinema.": "We will go to the cinema on Saturday.",
                        "I am at home.": "I will be at home this evening.",
                        "They eat dinner.": "They will eat dinner at 8 PM.",
                        "He calls me.": "He will call me later."
                    };
                    
                    if (matches[leftText] === rightText) {
                        selectedItems[0].element.style.background = '#28a745';
                        selectedItems[0].element.style.color = 'white';
                        selectedItems[1].element.style.background = '#28a745';
                        selectedItems[1].element.style.color = 'white';
                        selectedItems = [];
                    } else {
                        setTimeout(() => {
                            selectedItems.forEach(item => item.element.classList.remove('selected'));
                            selectedItems = [];
                        }, 500);
                    }
                }
            }
        }
        
        function checkMatching() {
            const correctMatches = 5;
            const matchedItems = document.querySelectorAll('.match-item[style*="background: rgb(40, 167, 69)"]');
            
            const feedback = document.getElementById('match-feedback');
            if (matchedItems.length === correctMatches * 2) {
                feedback.className = 'feedback correct';
                feedback.innerHTML = `✅ Perfect! All matches are correct! (${correctMatches}/${correctMatches})`;
                completedExercises.add(5);
            } else {
                feedback.className = 'feedback incorrect';
                feedback.innerHTML = `❌ You have ${matchedItems.length/2}/${correctMatches} correct matches.`;
            }
            updateProgress();
        }
        
        function resetMatching() {
            document.querySelectorAll('.match-item').forEach(item => {
                item.classList.remove('selected');
                item.style.background = '';
                item.style.color = '';
            });
            selectedItems = [];
            document.getElementById('match-feedback').classList.add('hidden');
        }
        
        // Exercise 6: Sentence Transformation
        function checkTransformations() {
            const answers = {
                trans1: "I think it will rain tomorrow.",
                trans2: "She won't be here next week.",
                trans3: "Will you finish your homework tonight?",
                trans4: "They will travel to Japan next year.",
                trans5: "He won't pass the test."
            };
            
            let allCorrect = true;
            let score = 0;
            
            for (let id in answers) {
                const input = document.getElementById(id);
                if (!input || input.value.trim().toLowerCase() !== answers[id].toLowerCase()) {
                    allCorrect = false;
                    input.style.borderColor = '#f5576c';
                } else {
                    score++;
                    input.style.borderColor = '#28a745';
                }
            }
            
            const feedback = document.getElementById('trans-feedback');
            if (allCorrect) {
                feedback.className = 'feedback correct';
                feedback.innerHTML = `✅ Excellent! All transformations are correct! (${score}/5)`;
                completedExercises.add(6);
            } else {
                feedback.className = 'feedback incorrect';
                feedback.innerHTML = `❌ Some answers are incorrect. You got ${score}/5 correct.`;
            }
            updateProgress();
        }
        
        // Exercise 7: Mixed Practice
        function checkMixed() {
            const answers = {
                mix1: "will you do",
                mix2: "will visit",
                mix3: "Will you",
                mix4: "won't stay",
                mix5: "will be",
                mix6: "will be"
            };
            
            let allCorrect = true;
            let score = 0;
            
            for (let id in answers) {
                const input = document.getElementById(id);
                if (!input || input.value.toLowerCase().trim() !== answers[id].toLowerCase()) {
                    allCorrect = false;
                    input.style.borderColor = '#f5576c';
                } else {
                    score++;
                    input.style.borderColor = '#28a745';
                }
            }
            
            const feedback = document.getElementById('mix-feedback');
            if (allCorrect) {
                feedback.className = 'feedback correct';
                feedback.innerHTML = `✅ Perfect! The conversation is complete! (${score}/6)`;
                completedExercises.add(7);
            } else {
                feedback.className = 'feedback incorrect';
                feedback.innerHTML = `❌ Some answers are incorrect. You got ${score}/6 correct.`;
            }
            updateProgress();
        }
        
        // Restart quiz
        function restartQuiz() {
            completedExercises.clear();
            currentSlide = 1;
            
            document.querySelectorAll('.slide').forEach(slide => {
                slide.classList.remove('active');
            });
            
            document.getElementById('slide-1').classList.add('active');
            
            document.querySelectorAll('input[type="text"]').forEach(input => {
                input.value = '';
                input.style.borderColor = '#ddd';
            });
            
            document.querySelectorAll('input[type="radio"]').forEach(radio => {
                radio.checked = false;
            });
            
            resetMatching();
            
            document.querySelectorAll('.feedback').forEach(fb => {
                fb.classList.add('hidden');
                fb.className = 'feedback';
            });
            
            updateProgress();
        }
        
        // Initialize on load
        window.onload = function() {
            initProgress();
        };
        
        // Add keyboard navigation
        document.addEventListener('keydown', function(e) {
            if (e.key === 'ArrowRight') {
                nextSlide();
            } else if (e.key === 'ArrowLeft') {
                prevSlide();
            }
        });
    </script>
</body>
</html>
