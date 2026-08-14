import React, { useState, useEffect } from 'react';
import { motion, AnimatePresence } from 'framer-motion';
import { 
  Terminal, Sparkles, Flame, Volume2, Cpu, Code2, Paintbrush, 
  Layers, ChevronRight, Copy, Check, ExternalLink, RefreshCw, 
  Play, Zap, ShieldAlert, Radio, Award, Heart, Disc, Keyboard
} from 'lucide-react';

// Color Constants
const WINE_RED = '#4A0814';
const WINE_ACCENT = '#7A1A2C';
const CHAMPAGNE = '#F5E6CA';
const GOLDEN = '#D4AF37';

export default function App() {
  const [activeTab, setActiveTab] = useState('overview');
  const [soundType, setSoundType] = useState('buckling');
  const [pressedKey, setPressedKey] = useState(null);
  const [keyLog, setKeyLog] = useState(['W', 'O', 'R', 'K', 'Z']);
  const [replCode, setReplCode] = useState('let mut vision = "InventZa";\nprintln!("Errors faced: {}", 1024);\nvision.run();');
  const [replOutput, setReplOutput] = useState('');
  const [isCompiling, setIsCompiling] = useState(false);
  const [copied, setCopied] = useState(false);

  // Keyboard Sound FX Simulator trigger
  const handleVirtualKeyPress = (key) => {
    setPressedKey(key);
    setKeyLog((prev) => [...prev.slice(-12), key]);
    setTimeout(() => setPressedKey(null), 150);
  };

  const runRustRepl = () => {
    setIsCompiling(true);
    setReplOutput('Parsing AST & Tokenizing source...');
    setTimeout(() => {
      setIsCompiling(false);
      setReplOutput(`[InventZa Core] Compiled successfully in 0.042s!\n> Output: "InventZa running with 1024 errors embraced."\n> AST Depth: 4 | Memory Allocated: 12.4 KB`);
    }, 700);
  };

  return (
    <div className="min-h-screen bg-[#220309] text-[#F5E6CA] font-sans selection:bg-[#D4AF37] selection:text-[#220309] overflow-x-hidden relative">
      
      {/* Background Ambient Radial Glows */}
      <div className="fixed inset-0 pointer-events-none overflow-hidden z-0">
        <div className="absolute -top-40 -left-40 w-[600px] h-[600px] bg-[#7A1A2C]/30 rounded-full blur-[140px]" />
        <div className="absolute top-1/2 -right-40 w-[500px] h-[500px] bg-[#D4AF37]/15 rounded-full blur-[160px]" />
        <div className="absolute -bottom-40 left-1/3 w-[700px] h-[700px] bg-[#4A0814]/50 rounded-full blur-[180px]" />
      </div>

      <div className="relative z-10 max-w-6xl mx-auto px-4 py-10 sm:px-8">
        
        {/* Navigation Bar / Header Status */}
        <header className="flex flex-col sm:flex-row items-center justify-between gap-4 mb-12 p-4 rounded-3xl bg-[#4A0814]/30 backdrop-blur-xl border border-[#F5E6CA]/15 shadow-[8px_8px_24px_rgba(20,1,5,0.6),-8px_-8px_24px_rgba(110,24,40,0.2)]">
          <div className="flex items-center gap-3">
            <div className="relative flex items-center justify-center w-12 h-12 rounded-2xl bg-gradient-to-br from-[#D4AF37] to-[#7A1A2C] p-[2px] shadow-lg">
              <div className="w-full h-full bg-[#220309] rounded-[14px] flex items-center justify-center font-black text-xl text-[#D4AF37]">
                IZ
              </div>
            </div>
            <div>
              <h1 className="font-extrabold text-lg tracking-wide text-[#F5E6CA] flex items-center gap-2">
                InventZa <span className="text-xs px-2 py-0.5 rounded-full bg-[#D4AF37]/20 border border-[#D4AF37]/40 text-[#D4AF37]">Founder & CEO</span>
              </h1>
              <p className="text-xs text-[#F5E6CA]/70">Open Source Architect & Creative Engineer</p>
            </div>
          </div>

          {/* Quick Stats Badges */}
          <div className="flex items-center gap-2 text-xs">
            <div className="px-3 py-1.5 rounded-xl bg-[#4A0814]/60 border border-[#F5E6CA]/10 flex items-center gap-1.5 text-[#F5E6CA]">
              <Flame className="w-3.5 h-3.5 text-[#D4AF37]" />
              <span>1000+ Errors Embraced</span>
            </div>
            <div className="px-3 py-1.5 rounded-xl bg-[#4A0814]/60 border border-[#F5E6CA]/10 flex items-center gap-1.5 text-[#F5E6CA]">
              <Paintbrush className="w-3.5 h-3.5 text-[#D4AF37]" />
              <span>Artist Mindset</span>
            </div>
          </div>
        </header>

        {/* Hero Banner with Claymorphic & Glassmorphic Elements */}
        <div className="relative mb-14 p-8 sm:p-12 rounded-[36px] bg-gradient-to-br from-[#4A0814]/70 via-[#36050E]/80 to-[#220309]/90 backdrop-blur-2xl border border-[#F5E6CA]/20 shadow-[16px_16px_40px_rgba(15,0,4,0.8),-12px_-12px_32px_rgba(122,26,44,0.25)] overflow-hidden">
          
          {/* Glassmorphic Aesthetic Ribbon */}
          <div className="absolute -right-12 -top-12 w-48 h-48 bg-gradient-to-br from-[#D4AF37]/20 to-transparent rounded-full blur-2xl pointer-events-none" />

          <div className="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            
            {/* Left Column: Intro Details */}
            <div className="lg:col-span-7 space-y-6">
              <motion.div 
                initial={{ opacity: 0, y: 15 }}
                animate={{ opacity: 1, y: 0 }}
                transition={{ duration: 0.5 }}
                className="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-[#7A1A2C]/40 border border-[#D4AF37]/30 text-xs font-semibold text-[#D4AF37]"
              >
                <Sparkles className="w-3.5 h-3.5" /> Building Next-Gen Systems & Tools
              </motion.div>

              <motion.h2 
                initial={{ opacity: 0, y: 15 }}
                animate={{ opacity: 1, y: 0 }}
                transition={{ duration: 0.5, delay: 0.1 }}
                className="text-3xl sm:text-5xl font-black tracking-tight text-[#F5E6CA] leading-tight"
              >
                Crafting code with an <span className="text-transparent bg-clip-text bg-gradient-to-r from-[#D4AF37] via-[#F5E6CA] to-[#D4AF37]">artist's precision.</span>
              </motion.h2>

              <motion.p 
                initial={{ opacity: 0, y: 15 }}
                animate={{ opacity: 1, y: 0 }}
                transition={{ duration: 0.5, delay: 0.2 }}
                className="text-sm sm:text-base text-[#F5E6CA]/80 leading-relaxed font-light"
              >
                Former fine artist turned systems builder. Founder at <strong>InventZa</strong>, creator of <strong>Keyz</strong>, and currently designing an independent interpreted programming language written in <strong>Rust</strong>.
              </motion.p>

              {/* Action Buttons */}
              <motion.div 
                initial={{ opacity: 0, y: 15 }}
                animate={{ opacity: 1, y: 0 }}
                transition={{ duration: 0.5, delay: 0.3 }}
                className="flex flex-wrap items-center gap-4 pt-2"
              >
                <button 
                  onClick={() => setActiveTab('keyz')}
                  className="px-6 py-3 rounded-2xl bg-gradient-to-r from-[#D4AF37] to-[#C59B27] text-[#220309] font-bold text-sm shadow-[4px_6px_16px_rgba(212,175,55,0.3)] hover:shadow-[6px_8px_20px_rgba(212,175,55,0.5)] transition-all flex items-center gap-2 transform active:scale-95"
                >
                  <Keyboard className="w-4 h-4" /> Try 'Keyz' Sound FX
                </button>
                <button 
                  onClick={() => setActiveTab('rust')}
                  className="px-6 py-3 rounded-2xl bg-[#4A0814]/80 border border-[#F5E6CA]/20 text-[#F5E6CA] font-semibold text-sm hover:bg-[#7A1A2C]/60 transition-all flex items-center gap-2 transform active:scale-95 shadow-[6px_6px_16px_rgba(20,1,5,0.5)]"
                >
                  <Cpu className="w-4 h-4 text-[#D4AF37]" /> Rust Language Engine
                </button>
              </motion.div>
            </div>

            {/* Right Column: Claymorphic Art Specimen Card */}
            <div className="lg:col-span-5 flex justify-center">
              <ClaymorphicCard />
            </div>

          </div>
        </div>

        {/* Tab Navigation */}
        <div className="flex items-center gap-2 mb-8 border-b border-[#F5E6CA]/10 pb-4 overflow-x-auto">
          {[
            { id: 'overview', label: 'Overview & Philosophy', icon: Sparkles },
            { id: 'keyz', label: 'Keyz Engine (Sound FX)', icon: Keyboard },
            { id: 'rust', label: 'Rust Language REPL', icon: Cpu },
            { id: 'stack', label: 'Tech Matrix', icon: Layers },
          ].map((tab) => (
            <button
              key={tab.id}
              onClick={() => setActiveTab(tab.id)}
              className={`px-5 py-2.5 rounded-2xl text-xs sm:text-sm font-semibold transition-all flex items-center gap-2 whitespace-nowrap ${
                activeTab === tab.id
                  ? 'bg-gradient-to-r from-[#7A1A2C] to-[#4A0814] text-[#D4AF37] border border-[#D4AF37]/40 shadow-[4px_4px_12px_rgba(0,0,0,0.4)]'
                  : 'text-[#F5E6CA]/60 hover:text-[#F5E6CA] hover:bg-[#4A0814]/30'
              }`}
            >
              <tab.icon className="w-4 h-4" />
              {tab.label}
            </button>
          ))}
        </div>

        {/* Tab Content Display */}
        <AnimatePresence mode="wait">
          {activeTab === 'overview' && (
            <motion.div 
              key="overview"
              initial={{ opacity: 0, y: 10 }}
              animate={{ opacity: 1, y: 0 }}
              exit={{ opacity: 0, y: -10 }}
              transition={{ duration: 0.3 }}
              className="grid grid-cols-1 md:grid-cols-3 gap-6"
            >
              {/* Feature 1: InventZa */}
              <div className="p-6 rounded-3xl bg-[#4A0814]/40 border border-[#F5E6CA]/15 backdrop-blur-xl shadow-[8px_8px_20px_rgba(15,0,4,0.6)] space-y-3">
                <div className="w-10 h-10 rounded-2xl bg-[#7A1A2C] flex items-center justify-center text-[#D4AF37] border border-[#D4AF37]/30">
                  <Award className="w-5 h-5" />
                </div>
                <h3 className="font-bold text-lg text-[#F5E6CA]">InventZa</h3>
                <p className="text-xs text-[#F5E6CA]/70 leading-relaxed">
                  Founder & CEO. Innovation studio focused on building software tools, open source experiments, and developer utilities with high aesthetic flair.
                </p>
              </div>

              {/* Feature 2: Keyz Project */}
              <div className="p-6 rounded-3xl bg-[#4A0814]/40 border border-[#F5E6CA]/15 backdrop-blur-xl shadow-[8px_8px_20px_rgba(15,0,4,0.6)] space-y-3">
                <div className="w-10 h-10 rounded-2xl bg-[#7A1A2C] flex items-center justify-center text-[#D4AF37] border border-[#D4AF37]/30">
                  <Volume2 className="w-5 h-5" />
                </div>
                <h3 className="font-bold text-lg text-[#F5E6CA]">Keyz (Open Source)</h3>
                <p className="text-xs text-[#F5E6CA]/70 leading-relaxed">
                  Brings rich mechanical keyboard tactile audio profiles into laptop environments without external hardware.
                </p>
              </div>

              {/* Feature 3: Rust Language */}
              <div className="p-6 rounded-3xl bg-[#4A0814]/40 border border-[#F5E6CA]/15 backdrop-blur-xl shadow-[8px_8px_20px_rgba(15,0,4,0.6)] space-y-3">
                <div className="w-10 h-10 rounded-2xl bg-[#7A1A2C] flex items-center justify-center text-[#D4AF37] border border-[#D4AF37]/30">
                  <Code2 className="w-5 h-5" />
                </div>
                <h3 className="font-bold text-lg text-[#F5E6CA]">Interpreted Language</h3>
                <p className="text-xs text-[#F5E6CA]/70 leading-relaxed">
                  Developing a custom interpreted language engine from scratch in Rust, featuring custom tokenizers, AST parsers, and evaluation pipelines.
                </p>
              </div>

              {/* Artist Mindset Narrative Banner */}
              <div className="md:col-span-3 p-8 rounded-3xl bg-gradient-to-r from-[#4A0814]/80 via-[#36050E]/80 to-[#4A0814]/80 border border-[#D4AF37]/30 backdrop-blur-xl flex flex-col md:flex-row items-center gap-6">
                <div className="w-16 h-16 rounded-3xl bg-[#D4AF37]/10 border border-[#D4AF37]/40 flex items-center justify-center shrink-0">
                  <Paintbrush className="w-8 h-8 text-[#D4AF37]" />
                </div>
                <div className="space-y-2 text-center md:text-left">
                  <h4 className="font-bold text-lg text-[#D4AF37]">From Canvas & Acrylics to Compilers & Runtime Systems</h4>
                  <p className="text-xs sm:text-sm text-[#F5E6CA]/80 leading-relaxed max-w-3xl">
                    "As a former painting artist, I view software architecture as a dynamic canvas. Bugs and compilation errors aren't failures—they are paint strokes guiding the final masterpiece. Embracing 1000+ errors is just part of the creative process."
                  </p>
                </div>
              </div>
            </motion.div>
          )}

          {activeTab === 'keyz' && (
            <motion.div 
              key="keyz"
              initial={{ opacity: 0, y: 10 }}
              animate={{ opacity: 1, y: 0 }}
              exit={{ opacity: 0, y: -10 }}
              transition={{ duration: 0.3 }}
              className="p-8 rounded-3xl bg-[#4A0814]/40 border border-[#F5E6CA]/15 backdrop-blur-xl space-y-6"
            >
              <div className="flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4">
                <div>
                  <h3 className="text-xl font-black text-[#F5E6CA] flex items-center gap-2">
                    <Keyboard className="text-[#D4AF37]" /> Keyz Audio Simulator
                  </h3>
                  <p className="text-xs text-[#F5E6CA]/70">Simulating mechanical keyboard acoustic profiles inside software.</p>
                </div>

                {/* Profile Selector */}
                <div className="flex items-center gap-2 bg-[#220309] p-1.5 rounded-2xl border border-[#F5E6CA]/10">
                  {['buckling', 'cherry_blue', 'thock_red'].map((type) => (
                    <button
                      key={type}
                      onClick={() => setSoundType(type)}
                      className={`px-3 py-1.5 rounded-xl text-xs font-bold transition-all ${
                        soundType === type 
                          ? 'bg-[#7A1A2C] text-[#D4AF37] border border-[#D4AF37]/40' 
                          : 'text-[#F5E6CA]/50 hover:text-[#F5E6CA]'
                      }`}
                    >
                      {type.replace('_', ' ').toUpperCase()}
                    </button>
                  ))}
                </div>
              </div>

              {/* Interactive Virtual Keyboard Row */}
              <div className="p-6 rounded-2xl bg-[#220309]/80 border border-[#F5E6CA]/10 space-y-4">
                <div className="text-xs text-[#D4AF37] font-semibold uppercase tracking-wider flex items-center justify-between">
                  <span>Interactive Keypad (Click or Type below)</span>
                  <span className="text-slate-400 font-normal">Active Profile: {soundType}</span>
                </div>

                <div className="flex flex-wrap justify-center gap-2 py-4">
                  {['Q','W','E','R','T','Y','U','I','O','P'].map((char) => (
                    <button
                      key={char}
                      onClick={() => handleVirtualKeyPress(char)}
                      className={`w-12 h-14 rounded-xl font-black text-base flex flex-col items-center justify-center transition-all transform active:scale-90 ${
                        pressedKey === char 
                          ? 'bg-[#D4AF37] text-[#220309] shadow-[0_0_20px_rgba(212,175,55,0.8)] -translate-y-1' 
                          : 'bg-[#4A0814] text-[#F5E6CA] border border-[#F5E6CA]/20 shadow-[4px_4px_8px_rgba(0,0,0,0.6),-2px_-2px_6px_rgba(122,26,44,0.3)]'
                      }`}
                    >
                      <span>{char}</span>
                      <span className="text-[9px] font-normal opacity-50">switch</span>
                    </button>
                  ))}
                </div>

                {/* Key Log Buffer Stream */}
                <div className="p-3 rounded-xl bg-[#140205] border border-[#F5E6CA]/10 font-mono text-xs flex items-center gap-2">
                  <span className="text-[#D4AF37]">$</span>
                  <span className="text-[#F5E6CA]/50">Audio Buffer Stream:</span>
                  <div className="flex gap-1.5 overflow-x-auto text-[#F5E6CA]">
                    {keyLog.map((k, idx) => (
                      <span key={idx} className="px-1.5 py-0.5 rounded bg-[#7A1A2C]/50 border border-[#F5E6CA]/20">{k}</span>
                    ))}
                  </div>
                </div>
              </div>
            </motion.div>
          )}

          {activeTab === 'rust' && (
            <motion.div 
              key="rust"
              initial={{ opacity: 0, y: 10 }}
              animate={{ opacity: 1, y: 0 }}
              exit={{ opacity: 0, y: -10 }}
              transition={{ duration: 0.3 }}
              className="p-8 rounded-3xl bg-[#4A0814]/40 border border-[#F5E6CA]/15 backdrop-blur-xl space-y-4"
            >
              <div className="flex items-center justify-between">
                <div>
                  <h3 className="text-xl font-black text-[#F5E6CA] flex items-center gap-2">
                    <Terminal className="text-[#D4AF37]" /> Independent Rust Interpreter REPL
                  </h3>
                  <p className="text-xs text-[#F5E6CA]/70">Testing execution pipelines, AST nodes, and memory allocations.</p>
                </div>
                <button 
                  onClick={runRustRepl}
                  disabled={isCompiling}
                  className="px-5 py-2 rounded-xl bg-[#D4AF37] text-[#220309] font-bold text-xs flex items-center gap-2 hover:bg-[#c59e2b] transition-all disabled:opacity-50"
                >
                  {isCompiling ? <RefreshCw className="w-3.5 h-3.5 animate-spin" /> : <Play className="w-3.5 h-3.5 fill-current" />}
                  {isCompiling ? 'Evaluating...' : 'Run Interpreter'}
                </button>
              </div>

              <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                {/* Editor input */}
                <div className="space-y-2">
                  <span className="text-xs font-semibold text-[#D4AF37] uppercase tracking-wider">Source Code</span>
                  <textarea 
                    value={replCode}
                    onChange={(e) => setReplCode(e.target.value)}
                    rows={6}
                    className="w-full p-4 rounded-2xl bg-[#140205] border border-[#F5E6CA]/15 font-mono text-xs text-[#F5E6CA] focus:outline-none focus:border-[#D4AF37] transition-all resize-none"
                  />
                </div>

                {/* Output console */}
                <div className="space-y-2">
                  <span className="text-xs font-semibold text-[#D4AF37] uppercase tracking-wider">Interpreter Evaluation</span>
                  <div className="w-full h-[142px] p-4 rounded-2xl bg-[#0F0103] border border-[#F5E6CA]/15 font-mono text-xs text-[#D4AF37] overflow-y-auto whitespace-pre-wrap">
                    {replOutput || '// Click "Run Interpreter" to execute code via the Rust AST runner...'}
                  </div>
                </div>
              </div>
            </motion.div>
          )}

          {activeTab === 'stack' && (
            <motion.div 
              key="stack"
              initial={{ opacity: 0, y: 10 }}
              animate={{ opacity: 1, y: 0 }}
              exit={{ opacity: 0, y: -10 }}
              transition={{ duration: 0.3 }}
              className="grid grid-cols-2 sm:grid-cols-4 gap-4"
            >
              {[
                { name: 'Rust', level: 'Core Language Engine', desc: 'Used for language design & high perf systems', icon: '🦀' },
                { name: 'Node.js', level: 'Backend & Tooling', desc: 'Asynchronous event loops & CLI tools', icon: '🟢' },
                { name: 'React / JSX', level: 'Frontend UI/UX', desc: 'Interactive dashboards & web apps', icon: '⚛️' },
                { name: 'Tailwind CSS', level: 'Design Systems', desc: 'Glassmorphism & Claymorphism layouts', icon: '🎨' },
              ].map((tech) => (
                <div key={tech.name} className="p-5 rounded-2xl bg-[#4A0814]/40 border border-[#F5E6CA]/15 backdrop-blur-xl space-y-2">
                  <div className="text-2xl">{tech.icon}</div>
                  <h4 className="font-bold text-base text-[#F5E6CA]">{tech.name}</h4>
                  <div className="text-[10px] font-bold text-[#D4AF37] uppercase tracking-wider">{tech.level}</div>
                  <p className="text-xs text-[#F5E6CA]/60 leading-relaxed">{tech.desc}</p>
                </div>
              ))}
            </motion.div>
          )}
        </AnimatePresence>

        {/* Footer info */}
        <footer className="mt-16 pt-6 border-t border-[#F5E6CA]/10 text-center text-xs text-[#F5E6CA]/50 flex flex-col sm:flex-row items-center justify-between gap-4">
          <p>© {new Date().getFullYear()} InventZa • Open Source Architecture with Passion</p>
          <div className="flex items-center gap-4 text-[#D4AF37]">
            <a href="https://github.com" target="_blank" rel="noreferrer" className="hover:underline flex items-center gap-1">
              GitHub Profile <ExternalLink className="w-3 h-3" />
            </a>
          </div>
        </footer>

      </div>
    </div>
  );
}

// Claymorphic Specimen Visual Component
function ClaymorphicCard() {
  return (
    <div className="relative w-64 h-64 sm:w-72 sm:h-72 flex items-center justify-center">
      {/* Inflated Soft Background Shapes */}
      <div className="absolute inset-0 rounded-[48px] bg-gradient-to-br from-[#7A1A2C] to-[#4A0814] shadow-[20px_20px_40px_rgba(10,0,3,0.9),-12px_-12px_28px_rgba(140,30,50,0.4)] border border-[#F5E6CA]/20 transform rotate-3 transition-transform hover:rotate-0 duration-500 flex flex-col items-center justify-center p-6 text-center space-y-3">
        
        {/* Floating Glowing Sphere */}
        <div className="w-20 h-20 rounded-full bg-gradient-to-tr from-[#D4AF37] via-[#F5E6CA] to-[#D4AF37] shadow-[inset_-4px_-4px_12px_rgba(0,0,0,0.5),0_0_25px_rgba(212,175,55,0.6)] flex items-center justify-center text-[#220309] font-black text-2xl">
          <Flame className="w-10 h-10 text-[#220309] animate-pulse" />
        </div>

        <div>
          <h4 className="font-extrabold text-lg text-[#F5E6CA]">1000+ Errors</h4>
          <p className="text-[11px] font-semibold text-[#D4AF37] uppercase tracking-wider">Converted to Expertise</p>
        </div>

        <div className="w-full bg-[#220309]/60 rounded-full h-2 p-0.5 border border-[#F5E6CA]/10">
          <div className="bg-gradient-to-r from-[#D4AF37] to-[#F5E6CA] h-full rounded-full w-[88%]" />
        </div>
      </div>
    </div>
  );
}
