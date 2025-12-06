# nothing888
1st project
import React, { useState, useEffect, useRef } from 'react';
import { Cpu, Wifi, Activity, Globe, Terminal, ShieldAlert, Battery, Zap, Lock, Fingerprint, Eye, Clock, Mic, MapPin, RefreshCw, Play, Volume2, User, Power, BookOpen, Languages, Server, Database, Ghost, Grid, Layers, GitMerge, Radio, Waves, ZapOff, Aperture, Search, RotateCw, Network, Keyboard, X, AlertTriangle, MessageSquare, Radar, Scan, Droplets, Flame, Smile } from 'lucide-react';

// --- FIREBASE IMPORTS ---
import { initializeApp } from 'firebase/app';
import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from 'firebase/auth';
import { getFirestore, collection, addDoc, query, orderBy, limit, getDocs, serverTimestamp, deleteDoc, doc, onSnapshot, where } from 'firebase/firestore';

// ==============================================================================
// 🔑 HYDRA KEY SYSTEM (Massive Vault)
// ==============================================================================

const API_VAULT = {
  GEMINI: [
    "AIzaSyCVuDSb0rEyEhZmxu_biwXtL1CRwFtDmG8", 
    "AIzaSyCOQDe-P8IpEVQpOQOedPtscolqotSP_0Y",
    "AIzaSyBbRNySuJQjLm-QFHNiEsSPeJgs7_pRcX0",
    "AIzaSyAd7-a_fzrzuHf8poZUEDfmHBbNuTttx4E",
    "AIzaSyBbRNySuJQjLm-QFHNiEsSPeJgs7_pRcX0",
    "AIzaSyD_oWolLh3XVOqdAJTHtBeaPhw1rVh6Vts"
  ],
 
  DEEPSEEK: ["sk-6017ae17f090426a962d4163c5a96e1a", "sk-869bee28cdd74d5c9dee92ca790961cd", "sk-deepseek-PLACEHOLDER-3", "", "sk-bfcdf943b3de4b099e139a7c4e8ecaa7"]
};

const getKey = (provider) => {
  const keys = API_VAULT[provider];
  const validKeys = keys.filter(k => !k.includes("PLACEHOLDER"));
  if (validKeys.length === 0) return keys[0]; 
  return validKeys[Math.floor(Math.random() * validKeys.length)];
};

// ==============================================================================
// 🔥 FIREBASE SETUP
// ==============================================================================

const firebaseConfig = JSON.parse(__firebase_config);
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';

// ==============================================================================
// 🧹 TEXT CLEANER
// ==============================================================================
const cleanTextForSpeech = (text) => {
    if (!text) return "";
    return text.replace(/[*#_`~-]/g, "").replace(/\[.*?\]/g, "").replace(/\(.*?\)/g, "").trim();
};

// ==============================================================================
// 🦇 TACTICAL BAT EMBLEM
// ==============================================================================
const BatLogo = ({ size, color, glow }) => (
    <svg width={size} height={size * 0.4} viewBox="0 0 500 200" className="transition-all duration-300 drop-shadow-2xl z-20 relative" style={{ filter: `drop-shadow(0 0 ${glow}px ${color}) drop-shadow(0 0 ${glow/2}px white)` }}>
        <path fill={color} d="M 250 178 C 180 160, 110 120, 20 70 L 20 40 L 70 60 C 80 65, 85 55, 90 40 L 100 20 L 120 50 L 130 30 L 150 60 C 160 70, 180 60, 190 50 L 210 20 L 220 50 L 230 20 L 240 50 L 250 40 L 260 50 L 270 20 L 280 50 L 300 20 L 310 50 C 320 60, 340 70, 350 60 L 370 30 L 380 50 L 400 20 L 410 40 C 415 55, 420 65, 430 60 L 480 40 L 480 70 C 390 120, 320 160, 250 178 Z"/>
        <path fill="none" stroke="white" strokeWidth="3" opacity="0.6" strokeDasharray="4 2" d="M 20 40 L 250 178 L 480 40 M 120 50 L 150 60 M 350 60 L 380 50"/>
    </svg>
);

// ==============================================================================
// 🧠 SUZI CORE
// ==============================================================================

const SuziOmniScientific = () => {
  // Core State
  const [status, setStatus] = useState('idle'); 
  const [displayText, setDisplayText] = useState('SYSTEM CHECK'); 
  const [audioLevel, setAudioLevel] = useState(10); 
  const [rgbHue, setRgbHue] = useState(200); 
  const [mousePos, setMousePos] = useState({ x: 0, y: 0 });
  const [indiaTime, setIndiaTime] = useState("");
  const [audioUnlocked, setAudioUnlocked] = useState(false);
  const [availableVoices, setAvailableVoices] = useState([]);
  
  // Advanced Features
  const [weather, setWeather] = useState({ temp: '--', condition: 'SCANNING' });
  const [protocol, setProtocol] = useState('BAT-OMNI'); 
  const [user, setUser] = useState(null);
  const [isLooping, setIsLooping] = useState(false); 
  const [micError, setMicError] = useState(false);
  const [isTerminalOpen, setIsTerminalOpen] = useState(false);
  const [terminalInput, setTerminalInput] = useState("");
  const [isStealth, setIsStealth] = useState(false);
  const [detectedLang, setDetectedLang] = useState('ENG'); 
  
  // NEW FEATURES STATE
  const [isOverclocked, setIsOverclocked] = useState(false);
  const [isMatrixMode, setIsMatrixMode] = useState(true);
  
  // Omni-Mind State
  const [hiveStatus, setHiveStatus] = useState({ gemini: false, openai: false, deepseek: false });
  const [isPredicting, setIsPredicting] = useState(false);

  // Refs
  const recognitionRef = useRef(null);
  const synthRef = useRef(null);
  const animationRef = useRef(null);
  const canvasRef = useRef(null);
  const audioCtxRef = useRef(null);
  const silenceTimer = useRef(null);
  const videoRef = useRef(null);
  const showCamera = useRef(false); 
  const particlesRef = useRef([]);
  const matrixRef = useRef([]); 
  const remindersRef = useRef([]); // Store active reminders

  // --- 1. INITIALIZATION ---
  useEffect(() => {
    const initAuth = async () => {
        try {
            if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                await signInWithCustomToken(auth, __initial_auth_token);
            } else {
                await signInAnonymously(auth);
            }
        } catch(e) {}
    };
    initAuth();
    onAuthStateChanged(auth, (u) => {
        setUser(u);
        if(u) startReminderCheck(u.uid); // Start checking reminders
    });

    audioCtxRef.current = new (window.AudioContext || window.webkitAudioContext)();

    const updateTime = () => {
        const now = new Date();
        setIndiaTime(now.toLocaleTimeString('en-US', { timeZone: 'Asia/Kolkata', hour: '2-digit', minute: '2-digit', hour12: true }));
    };
    const timer = setInterval(updateTime, 1000);
    updateTime();

    const handleMouseMove = (e) => {
        setMousePos({ x: (e.clientX - window.innerWidth/2)/50, y: (e.clientY - window.innerHeight/2)/50 });
    };
    window.addEventListener('mousemove', handleMouseMove);

    if ('speechSynthesis' in window) {
        synthRef.current = window.speechSynthesis;
        const loadVoices = () => {
            const v = synthRef.current.getVoices();
            if (v.length > 0) setAvailableVoices(v);
        };
        synthRef.current.onvoiceschanged = loadVoices;
        loadVoices();
    }

    if ('webkitSpeechRecognition' in window || 'SpeechRecognition' in window) {
      const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
      recognitionRef.current = new SpeechRecognition();
      recognitionRef.current.continuous = false; 
      recognitionRef.current.interimResults = true;
      recognitionRef.current.lang = 'en-IN'; 

      recognitionRef.current.onstart = () => {
        setStatus('listening');
        setDisplayText('LISTENING');
        setMicError(false);
      };

      recognitionRef.current.onend = () => {
          if (status === 'listening' && !synthRef.current.speaking) {
              if (isLooping) {
                  setTimeout(() => {
                      if (status !== 'speaking' && isLooping) recognitionRef.current.start();
                  }, 500);
              } else {
                  setStatus('idle');
                  setDisplayText('STANDBY');
              }
          }
      };

      recognitionRef.current.onerror = (e) => {
          if (e.error === 'no-speech' && isLooping) return; 
          setStatus('idle');
          setDisplayText("MIC_FAIL");
          setMicError(true);
          setIsTerminalOpen(true);
          setIsLooping(false);
      };

      recognitionRef.current.onresult = (e) => {
        const transcript = e.results[e.resultIndex][0].transcript;
        if (silenceTimer.current) clearTimeout(silenceTimer.current);
        silenceTimer.current = setTimeout(() => {
            if (recognitionRef.current) recognitionRef.current.stop();
            handleAIInput(transcript);
        }, 1500); 
      };
    } else {
        setMicError(true);
    }

    initParticles();
    initMatrix();
    startVisualizer();

    return () => {
      clearInterval(timer);
      cancelAnimationFrame(animationRef.current);
      window.removeEventListener('mousemove', handleMouseMove);
    };
  }, [isLooping, status]); 

  // --- 2. REMINDER & TASK SYSTEM (BACKGROUND LOGIC) ---
  
  const startReminderCheck = (uid) => {
      // Listen for reminders in real-time
      const q = query(collection(db, 'artifacts', appId, 'users', uid, 'reminders'), where('status', '==', 'pending'));
      onSnapshot(q, (snapshot) => {
          remindersRef.current = snapshot.docs.map(d => ({ id: d.id, ...d.data() }));
      });

      // Check every 5 seconds
      setInterval(() => {
          const now = Date.now();
          remindersRef.current.forEach(async (r) => {
              if (r.targetTime <= now) {
                  // Trigger Reminder
                  speak(`Reminder Alert: ${r.action}`);
                  setDisplayText(`REMINDER: ${r.action.toUpperCase()}`);
                  
                  // Mark as done
                  await deleteDoc(doc(db, 'artifacts', appId, 'users', uid, 'reminders', r.id));
              }
          });
      }, 5000);
  };

  const handleReminderCommand = async (text) => {
      // Regex to parse "Remind me to [action] in [time] [unit]"
      const regex = /remind me to (.+) in (\d+) (second|minute|hour|day)s?/i;
      const match = text.match(regex);
      
      if (match && user) {
          const action = match[1];
          const value = parseInt(match[2]);
          const unit = match[3].toLowerCase();
          
          let ms = 0;
          if (unit.startsWith('second')) ms = value * 1000;
          if (unit.startsWith('minute')) ms = value * 60000;
          if (unit.startsWith('hour')) ms = value * 3600000;
          
          const targetTime = Date.now() + ms;
          
          await addDoc(collection(db, 'artifacts', appId, 'users', user.uid, 'reminders'), {
              action,
              targetTime,
              status: 'pending'
          });
          
          const msg = `Reminder set: ${action} in ${value} ${unit}s.`;
          speak(msg);
          setDisplayText("REMINDER SET");
          return true;
      }
      return false;
  };

  const handleTaskCommand = async (text) => {
      // Add Task
      if ((text.toLowerCase().includes("add") || text.toLowerCase().includes("note")) && (text.toLowerCase().includes("task") || text.toLowerCase().includes("list"))) {
          const task = text.replace(/add/i, "").replace(/task/i, "").replace(/to my list/i, "").replace(/note down/i, "").trim();
          if (user && task) {
              await addDoc(collection(db, 'artifacts', appId, 'users', user.uid, 'tasks'), {
                  text: task,
                  timestamp: serverTimestamp()
              });
              speak(`Added ${task} to your task list.`);
              return true;
          }
      }
      
      // Read Tasks
      if (text.toLowerCase().includes("read") && (text.toLowerCase().includes("task") || text.toLowerCase().includes("list"))) {
          if (user) {
              const q = query(collection(db, 'artifacts', appId, 'users', user.uid, 'tasks'), orderBy('timestamp', 'desc'), limit(5));
              const snap = await getDocs(q);
              if (snap.empty) {
                  speak("You have no pending tasks.");
              } else {
                  const tasks = snap.docs.map(d => d.data().text).join(", ");
                  speak(`Here are your recent tasks: ${tasks}`);
              }
              return true;
          }
      }
      return false;
  };

  // --- 3. CORE FUNCTIONS ---

  const unlockAudio = () => {
      if (audioCtxRef.current && audioCtxRef.current.state === 'suspended') audioCtxRef.current.resume();
      setAudioUnlocked(true);
      speak("Hey there! I'm Suzi. I'm online and ready to help!", true);
  };

  const toggleListen = () => {
      if (!recognitionRef.current) return;
      if (status === 'listening') {
          recognitionRef.current.stop();
          setIsLooping(false); 
          setDisplayText("PAUSED");
      } else {
          if (synthRef.current.speaking) synthRef.current.cancel();
          setIsLooping(true); 
          try {
              recognitionRef.current.start();
          } catch(e) {
              setMicError(true);
              setIsTerminalOpen(true);
          }
      }
  };

  // --- 4. COMMAND CENTER & OMNI-MIND ---

  const callProvider = async (provider, prompt) => {
      const key = getKey(provider);
      if (!key) return null; 

      try {
          if (provider === 'GEMINI') {
              const res = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${key}`, {
                  method: 'POST', headers: {'Content-Type': 'application/json'},
                  body: JSON.stringify({ contents: [{ parts: [{ text: prompt }] }] })
              });
              const d = await res.json();
              return d.candidates?.[0]?.content?.parts?.[0]?.text;
          }
          return null; 
      } catch (e) {
          return null;
      }
  };

  const handleAIInput = async (text) => {
    if (!text || status === 'processing') return;
    setStatus('processing');
    setDisplayText("THINKING...");
    setHiveStatus({ gemini: false, openai: false, deepseek: false });

    const lower = text.toLowerCase();
    
    // --- SPECIAL COMMANDS ---
    // 1. Reminders
    if (await handleReminderCommand(text)) {
        setStatus('idle');
        return;
    }
    // 2. Tasks
    if (await handleTaskCommand(text)) {
        setStatus('idle');
        return;
    }

    // --- WEB COMMANDER (NEW) ---
    if (lower.includes("open youtube")) {
        speak("Opening YouTube.");
        setDisplayText("OPENING YOUTUBE");
        window.open("https://www.youtube.com", "_blank");
        setStatus('idle');
        return;
    }
    if (lower.includes("open google") || lower.includes("open chrome")) {
        speak("Opening Google Chrome.");
        setDisplayText("OPENING CHROME");
        window.open("https://www.google.com", "_blank");
        setStatus('idle');
        return;
    }
    if (lower.startsWith("open ")) {
        const site = text.substring(5).trim();
        speak(`Opening ${site}.`);
        setDisplayText(`OPENING ${site.toUpperCase()}`);
        window.open(`https://www.google.com/search?q=${encodeURIComponent(site)}&btnI=1`, "_blank"); 
        setStatus('idle');
        return;
    }

    // --- LANGUAGE & PREDICTION LOGIC ---
    const isHindi = /[\u0900-\u097F]/.test(text) || lower.includes('tum') || lower.includes('kaise') || lower.includes('kya') || lower.includes('namaste') || lower.includes('bhai') || lower.includes('yaar');
    setDetectedLang(isHindi ? 'HIN' : 'ENG');

    const isPredictionRequest = lower.includes('predict') || lower.includes('simulate') || lower.includes('outcome') || lower.includes('what happens if');
    setIsPredicting(isPredictionRequest);
    if(isPredictionRequest) setDisplayText("SIMULATING");

    if (lower.includes('stop listening') || lower.includes('go to sleep') || lower.includes('chup')) {
        setIsLooping(false);
        speak(isHindi ? "Theek hai, main chup ho jati hoon." : "Okay, going silent mode.");
        setStatus('idle');
        return;
    }

    let history = "";
    if (user) {
        try {
            const q = query(collection(db, 'artifacts', appId, 'users', user.uid, 'memory_logs'), orderBy('timestamp', 'desc'), limit(6));
            const snap = await getDocs(q);
            history = snap.docs.reverse().map(d => `User: ${d.data().user} | AI: ${d.data().ai}`).join('\n');
        } catch(e) {}
    }

    // FRIENDLY & BILINGUAL PROMPTING
    let systemPrompt = `
        You are Suzi, a helpful and friendly AI assistant.
        History: ${history}
        User Input: "${text}"
    `;

    if (isPredictionRequest) {
        systemPrompt += `
        MODE: PREDICTIVE SIMULATION.
        TASK: You are a futuristic simulation engine. The user has asked for a prediction in science, sociology, economics, or general causality.
        1. Analyze the initial conditions provided in the prompt.
        2. Apply scientific principles (physics, chemistry, biology) or logical causality.
        3. Simulate the outcome step-by-step.
        4. Provide the Final Result with a calculated "Probability of Success" percentage.
        Keep the tone analytical yet friendly.
        `;
    } else {
        if (isHindi) {
            systemPrompt += `
            MODE: HINGLISH/HINDI CONVERSATION.
            Style: Friendly, casual, Desi style. Use words like "Yaar", "Buddy", "Dost".
            Keep it natural and warm. Reply in Hinglish (Hindi written in English alphabet) or Hindi script.
            `;
        } else {
            systemPrompt += `
            MODE: CASUAL ENGLISH.
            Style: Warm, friendly, helpful, like a best friend. Keep it concise but chatty.
            `;
        }
    }

    const promises = [
        callProvider('GEMINI', systemPrompt).then(r => { if(r) setHiveStatus(p=>({...p, gemini:true})); return {p:'GEMINI', r}; }),
        callProvider('OPENAI', systemPrompt).then(r => { if(r) setHiveStatus(p=>({...p, openai:true})); return {p:'OPENAI', r}; }),
        callProvider('DEEPSEEK', systemPrompt).then(r => { if(r) setHiveStatus(p=>({...p, deepseek:true})); return {p:'DEEPSEEK', r}; })
    ];

    const results = await Promise.allSettled(promises);
    const validResponses = results.filter(r => r.status === 'fulfilled' && r.value.r).map(r => r.value);

    let finalAnswer = "Brain freeze! Give me a second.";
    if (validResponses.length === 0) {
        finalAnswer = "I can't reach my servers right now. Check my keys!";
        setDisplayText("OFFLINE");
    } else if (validResponses.length === 1) {
        finalAnswer = validResponses[0].r;
    } else {
        setDisplayText("MERGING IDEAS");
        const synthesisPrompt = `
            You are Suzi.
            Query: "${text}"
            Responses received:
            ${validResponses.map(v => `[${v.p}]: ${v.r}`).join('\n')}
            Task: Synthesize the absolute best answer. Keep the friendly tone.
        `;
        const synthRes = await callProvider('GEMINI', synthesisPrompt);
        finalAnswer = synthRes || validResponses[0].r;
    }

    if (finalAnswer.includes("Error") || finalAnswer.includes("danger")) setRgbHue(0); 
    else if (isPredictionRequest) setRgbHue(280); 
    else setRgbHue(200); 

    setDisplayText("SPEAKING"); 
    speak(finalAnswer);
    
    if (user) {
        addDoc(collection(db, 'artifacts', appId, 'users', user.uid, 'memory_logs'), {
            user: text, ai: finalAnswer, timestamp: serverTimestamp()
        });
    }
    setIsPredicting(false);
  };

  const handleTerminalSubmit = (e) => {
      e.preventDefault();
      if(terminalInput.trim()) {
          handleAIInput(terminalInput);
          setTerminalInput("");
      }
  };

  // --- 5. TTS (SMART BILINGUAL) ---
  const speak = (text) => {
      if (!synthRef.current) return;
      synthRef.current.cancel();

      const clean = cleanTextForSpeech(text);
      const utterance = new SpeechSynthesisUtterance(clean);
      
      let voices = availableVoices;
      if (voices.length === 0) voices = synthRef.current.getVoices();

      const isResponseHindi = /[\u0900-\u097F]/.test(text) || text.toLowerCase().includes('hai') || text.toLowerCase().includes('kaisa');
      
      let selectedVoice = null;

      if (isResponseHindi || detectedLang === 'HIN') {
          selectedVoice = voices.find(v => v.lang.includes('hi') || v.name.includes('Hindi') || v.name.includes('Lekha'));
      } 
      
      if (!selectedVoice) {
          selectedVoice = voices.find(v => v.name.includes("Google") && v.lang.includes("en")) || voices[0];
      }

      if (selectedVoice) utterance.voice = selectedVoice;
      
      utterance.rate = isOverclocked ? 1.4 : 1.1; 
      utterance.pitch = 1.0; 

      utterance.onstart = () => {
          setStatus('speaking');
          setDisplayText("SPEAKING");
      };
      
      utterance.onend = () => {
          setStatus('idle');
          setDisplayText("LISTENING");
          if (isLooping) {
              setTimeout(() => {
                  try { recognitionRef.current.start(); } catch(e) {}
              }, 200);
          }
      };

      synthRef.current.speak(utterance);
  };

  // --- 6. VISUALIZER (Advanced) ---
  const startVisualizer = () => {
    const loop = () => {
      if(isOverclocked) setRgbHue(h => (h + 5) % 360); 
      
      setAudioLevel(prev => {
          let target = 5;
          if (status === 'speaking') target = Math.random() * 60 + 20;
          if (status === 'processing') target = 30;
          if (status === 'listening') target = 15 + Math.random() * 10;
          return prev + (target - prev) * 0.15;
      });

      if (canvasRef.current) drawVisuals();
      animationRef.current = requestAnimationFrame(loop);
    };
    loop();
  };

  const initParticles = () => {
      const count = 60;
      const arr = [];
      for(let i=0; i<count; i++) {
          arr.push({
              x: Math.random() * window.innerWidth,
              y: Math.random() * window.innerHeight,
              vx: (Math.random() - 0.5) * 0.5,
              vy: (Math.random() - 0.5) * 0.5,
              size: Math.random() * 2 + 1,
              type: 'neural'
          });
      }
      particlesRef.current = arr;
  };

  const initMatrix = () => {
      const columns = Math.floor(window.innerWidth / 20);
      matrixRef.current = new Array(columns).fill(0);
  };

  const drawVisuals = () => {
      const ctx = canvasRef.current.getContext('2d');
      if (ctx.canvas.width !== window.innerWidth) {
          ctx.canvas.width = window.innerWidth;
          ctx.canvas.height = window.innerHeight;
          initMatrix();
      }
      
      const w = ctx.canvas.width;
      const h = ctx.canvas.height;
      
      ctx.clearRect(0,0, w, h);
      
      const mainHue = isOverclocked ? 0 : rgbHue; 
      const color = `hsla(${mainHue}, 70%, 50%, 0.4)`;
      const lineColor = `hsla(${mainHue}, 70%, 50%, 0.1)`;
      
      if (isMatrixMode) {
          ctx.fillStyle = `hsla(${mainHue}, 100%, 50%, 0.1)`;
          ctx.font = '15px monospace';
          matrixRef.current.forEach((y, index) => {
              const char = String.fromCharCode(0x30A0 + Math.random() * 96);
              const x = index * 20;
              ctx.fillText(char, x, y);
              if (y > h && Math.random() > 0.975) matrixRef.current[index] = 0;
              matrixRef.current[index] = y + 20;
          });
      }

      if (status === 'processing' || isPredicting) {
          const cx = w/2;
          const cy = h/2;
          ctx.fillStyle = isOverclocked ? '#fff' : color;
          for(let i=0; i<10; i++) {
              const angle = Math.random() * Math.PI * 2;
              const r = (Date.now()/5 + i*50) % 400; 
              const x = cx + Math.cos(angle) * (400-r); 
              const y = cy + Math.sin(angle) * (400-r);
              ctx.beginPath();
              ctx.arc(x, y, 2, 0, Math.PI*2);
              ctx.fill();
          }
      }

      ctx.fillStyle = color;
      ctx.strokeStyle = lineColor;
      particlesRef.current.forEach((p, i) => {
          const speedMult = isOverclocked ? 3 : 1;
          p.x += p.vx * speedMult;
          p.y += p.vy * speedMult;

          if(p.x < 0 || p.x > w) p.vx *= -1;
          if(p.y < 0 || p.y > h) p.vy *= -1;

          ctx.beginPath();
          ctx.arc(p.x, p.y, p.size, 0, Math.PI*2);
          ctx.fill();

          for(let j=i+1; j<particlesRef.current.length; j++) {
              const p2 = particlesRef.current[j];
              const dx = p.x - p2.x;
              const dy = p.y - p2.y;
              const dist = Math.sqrt(dx*dx + dy*dy);
              
              if(dist < 100) {
                  ctx.beginPath();
                  ctx.moveTo(p.x, p.y);
                  ctx.lineTo(p2.x, p2.y);
                  ctx.stroke();
              }
          }
      });
      
      const globeX = w - 100;
      const globeY = 100;
      const radius = 40;
      const t = Date.now() * 0.001 * (isOverclocked ? 2 : 1);
      
      ctx.strokeStyle = isOverclocked ? '#ef4444' : `hsl(${mainHue}, 80%, 50%)`;
      ctx.lineWidth = 1;
      
      for (let i = 0; i < 5; i++) {
          ctx.beginPath();
          ctx.ellipse(globeX, globeY, radius, radius * 0.3, 0, 0, Math.PI * 2);
          ctx.stroke();
      }
      for (let i = 0; i < 4; i++) {
          ctx.beginPath();
          const safeRadiusX = Math.abs(radius * Math.cos(t + i));
          ctx.ellipse(globeX, globeY, safeRadiusX, radius, 0, 0, Math.PI * 2);
          ctx.stroke();
      }
      ctx.fillStyle = '#fff';
      ctx.beginPath();
      ctx.arc(globeX + 10, globeY - 10, 3, 0, Math.PI*2);
      ctx.fill();
  };

  const themeColor = isOverclocked ? '#ef4444' : `hsl(${rgbHue}, 100%, 60%)`;

  return (
    <div className={`relative w-full h-screen bg-black overflow-hidden flex flex-col items-center justify-center font-mono select-none text-white`}>
      <canvas ref={canvasRef} className="absolute inset-0 pointer-events-none z-0" />
      
      {/* INITIALIZE OVERLAY */}
      {!audioUnlocked && (
          <div className="absolute inset-0 z-50 bg-black/95 flex flex-col items-center justify-center">
              <button 
                onClick={unlockAudio}
                className="relative group px-16 py-8 border border-cyan-500 rounded-lg hover:bg-cyan-500/10 transition-all shadow-[0_0_50px_cyan]"
              >
                  <div className="flex items-center gap-4 text-cyan-400">
                      <Power size={32} />
                      <span className="text-2xl tracking-[0.4em] font-bold">WAKE UP SUZI</span>
                  </div>
              </button>
          </div>
      )}

      {/* TOP STATUS */}
      <div className={`absolute top-12 w-full flex justify-between px-20 z-20 pointer-events-none transition-opacity duration-500 ${isStealth ? 'opacity-20' : 'opacity-100'}`}>
          <div className="flex flex-col gap-1">
              <span className="text-[10px] tracking-[0.3em] opacity-70" style={{ color: themeColor }}>SYS.VER.7.0</span>
              <span className="text-xs tracking-widest text-white">PROTOCOL: {protocol} {isOverclocked ? '[OC]' : ''}</span>
          </div>
          <div className="flex items-center gap-4 px-6 py-2 border rounded-full bg-black/50 backdrop-blur-sm" style={{ borderColor: themeColor }}>
              {detectedLang === 'HIN' ? <span className="text-xs font-bold text-orange-400">HINDI MODE</span> : <span className="text-xs font-bold text-blue-400">ENGLISH MODE</span>}
              <span className="w-[1px] h-4 bg-gray-600"></span>
              <Activity size={14} className="animate-pulse" style={{ color: themeColor }} />
              <span className="text-xs tracking-widest" style={{ color: themeColor }}>{indiaTime} | IST</span>
          </div>
      </div>

      {/* RIGHT SIDE: ADVANCED CONTROLS */}
      <div className={`absolute right-12 top-1/2 -translate-y-1/2 flex flex-col gap-6 transition-opacity duration-500 ${isStealth ? 'opacity-0' : 'opacity-100'}`}>
          <button 
            onClick={() => setIsOverclocked(!isOverclocked)}
            className={`p-3 rounded-full border transition-all ${isOverclocked ? 'bg-red-500/20 border-red-500 text-red-500 shadow-[0_0_20px_red]' : 'border-gray-700 text-gray-500'}`}
            title="OVERCLOCK SYSTEM"
          >
              <Zap size={20} className={isOverclocked ? 'animate-pulse' : ''} />
          </button>
          
          <button 
            onClick={() => setIsMatrixMode(!isMatrixMode)}
            className={`p-3 rounded-full border transition-all ${isMatrixMode ? 'bg-green-500/20 border-green-500 text-green-500' : 'border-gray-700 text-gray-500'}`}
            title="MATRIX MODE"
          >
              <Terminal size={20} />
          </button>
      </div>

      {/* CENTRAL CORE */}
      <div 
        className="relative z-10 flex flex-col items-center justify-center transition-transform duration-100 ease-out"
        style={{ transform: `rotateX(${-mousePos.y}deg) rotateY(${mousePos.x}deg)` }}
      >
          <button 
            onClick={toggleListen}
            className="relative flex items-center justify-center group cursor-pointer"
          >
              {/* RGB Rings */}
              <div 
                className={`absolute rounded-full border-2 border-dashed ${status === 'processing' ? 'animate-spin' : 'animate-[spin_30s_linear_infinite]'}`}
                style={{ 
                    width: '500px', height: '500px', 
                    animationDuration: (status === 'processing' || isOverclocked) ? '1s' : '30s',
                    borderColor: themeColor, 
                    boxShadow: `0 0 20px -5px ${themeColor}`
                }} 
              />
              <div 
                className="absolute rounded-full border-2 border-dotted animate-[spin_20s_linear_infinite_reverse]"
                style={{ 
                    width: '400px', height: '400px',
                    borderColor: isOverclocked ? '#ef4444' : `hsl(${(rgbHue + 120) % 360}, 100%, 50%)`,
                    animationDuration: isOverclocked ? '5s' : '20s'
                }} 
              />
              <div 
                className="absolute rounded-full border-4"
                style={{ 
                    width: `${250 + audioLevel}px`, 
                    height: `${250 + audioLevel}px`,
                    borderColor: isOverclocked ? '#f59e0b' : `hsl(${(rgbHue + 240) % 360}, 100%, 50%)`,
                    transition: 'all 0.1s ease-out',
                    boxShadow: `inset 0 0 30px ${themeColor}`
                }} 
              />

              {/* BAT SYMBOL */}
              <div className={`transition-all duration-300 z-30 ${status === 'speaking' ? 'scale-110' : 'scale-100'}`}>
                  <BatLogo 
                    size={140} 
                    color={themeColor} 
                    glow={20 + audioLevel} 
                  />
              </div>
              
              {/* Status Text */}
              <div className="absolute -bottom-32 text-center flex flex-col items-center gap-2">
                  <div className="flex items-center gap-2 text-xs tracking-[0.5em] opacity-70" style={{ color: themeColor }}>
                      <div className={`w-2 h-2 rounded-full ${status !== 'idle' ? 'animate-ping' : ''}`} style={{ backgroundColor: themeColor }}></div>
                      {displayText}
                  </div>
                  {isOverclocked && (
                      <div className="text-[10px] text-red-500 tracking-widest animate-pulse">TURBO BOOST ACTIVE</div>
                  )}
              </div>
          </button>
      </div>

      {/* TERMINAL OVERLAY */}
      {isTerminalOpen && (
          <div className="absolute bottom-32 right-12 z-40 bg-black/90 border border-green-500/50 p-4 rounded w-80 shadow-lg font-mono">
              <div className="text-xs text-green-500 mb-2">MANUAL_OVERRIDE</div>
              <form onSubmit={handleTerminalSubmit}>
                  <input 
                    type="text" 
                    value={terminalInput}
                    onChange={(e) => setTerminalInput(e.target.value)}
                    placeholder="ENTER_COMMAND..."
                    className="w-full bg-transparent border-b border-green-500 text-green-400 font-mono text-sm focus:outline-none"
                    autoFocus
                  />
              </form>
          </div>
      )}

      {/* CONTROL BUTTONS */}
      <div className="absolute bottom-8 right-8 z-30 flex gap-4">
          <button 
            onClick={() => setIsStealth(!isStealth)}
            className="p-3 border border-gray-800 rounded-full text-gray-500 hover:text-white hover:border-white transition-all"
            title="Stealth Mode"
          >
              <Ghost size={18} />
          </button>
          <button 
            onClick={() => setIsTerminalOpen(!isTerminalOpen)}
            className={`p-3 border rounded-full transition-all ${isTerminalOpen ? 'border-green-500 text-green-500' : 'border-gray-800 text-gray-500 hover:text-white'}`}
            title="Terminal"
          >
              <Keyboard size={18} />
          </button>
      </div>

    </div>
  );
};

export default SuziOmniScientific;
