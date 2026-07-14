import React, { useState } from 'react';
import { motion, AnimatePresence } from 'motion/react';
import { Sparkles, Heart, Clock, MapPin, Calendar, BookOpen, Music4, ArrowRight, ShieldCheck, RefreshCw } from 'lucide-react';
import DomainExpansion from './components/DomainExpansion';
import Countdown from './components/Countdown';
import MapSection from './components/MapSection';
import Guestbook from './components/Guestbook';
import MusicPlayer from './components/MusicPlayer';

export default function App() {
  const [isOpen, setIsOpen] = useState(false);
  const [isPlaying, setIsPlaying] = useState(false);

  // Path to our beautifully generated bride illustration
  const brideImageSrc = "/src/assets/images/syifa_gojo_bride_1784034051267.jpg";

  return (
    <div id="wedding-app" className="min-h-screen bg-[#02050a] text-slate-100 selection:bg-[#00e5ff]/30 selection:text-[#00e5ff]">
      
      {/* 1. Domain Expansion Loading Screen & Transition */}
      <AnimatePresence mode="wait">
        {!isOpen && (
          <DomainExpansion
            onComplete={() => {
              setIsOpen(true);
              setIsPlaying(true); // Start background music upon user interaction
            }}
          />
        )}
      </AnimatePresence>
 
      {/* 2. Main Invitation Content */}
      {isOpen && (
        <motion.div
          initial={{ opacity: 0 }}
          animate={{ opacity: 1 }}
          transition={{ duration: 1.5, ease: 'easeOut' }}
          className="relative pb-24"
        >
          {/* Subtle Ambient Nebulae Background */}
          <div className="absolute top-0 inset-x-0 h-[800px] bg-gradient-to-b from-purple-950/20 via-slate-950/5 to-transparent pointer-events-none" />
          <div className="absolute top-[1200px] right-0 w-[500px] h-[500px] bg-purple-900/5 blur-[120px] rounded-full pointer-events-none" />
          <div className="absolute bottom-[1000px] left-0 w-[600px] h-[600px] bg-[#00e5ff]/3 blur-[150px] rounded-full pointer-events-none" />
 
          {/* Fixed Floating Background Music Controller */}
          <MusicPlayer isPlaying={isPlaying} setIsPlaying={setIsPlaying} />
 
          {/* ================= HERO SECTION ================= */}
          <section id="section-hero" className="relative min-h-screen flex flex-col items-center justify-center text-center px-6 overflow-hidden pt-12 md:pt-20">
            {/* Grid overlay for "Limitless" data vibe */}
            <div className="absolute inset-0 bg-[linear-gradient(rgba(0,229,255,0.02)_1px,transparent_1px),linear-gradient(90deg,rgba(0,229,255,0.02)_1px,transparent_1px)] bg-[size:40px_40px] opacity-40 pointer-events-none" />
            <div className="absolute inset-0 bg-gradient-to-t from-[#02050a] via-transparent to-transparent z-10" />
 
            <motion.div
              initial={{ opacity: 0, y: 30 }}
              animate={{ opacity: 1, y: 0 }}
              transition={{ duration: 1.2, delay: 0.2 }}
              className="relative z-20 max-w-2xl mx-auto flex flex-col items-center"
            >
              <div className="w-16 h-16 rounded-full border border-[#00e5ff]/20 flex items-center justify-center bg-purple-950/20 mb-6 shadow-md relative">
                <Heart className="w-6 h-6 text-[#00e5ff] animate-pulse fill-[#00e5ff]/10" />
                <span className="absolute -inset-1 rounded-full border border-dashed border-[#00e5ff]/10 animate-spin [animation-duration:15s]" />
              </div>
 
              <p className="text-[#00e5ff]/80 font-semibold font-mono tracking-[0.4em] text-[10px] md:text-xs uppercase mb-3">
                Walimatul Ursy • Undangan Digital
              </p>
 
              <h1 className="text-4xl sm:text-6xl font-display text-transparent bg-clip-text bg-gradient-to-b from-white via-slate-100 to-[#00e5ff] tracking-[0.2em] font-light leading-none mb-4">
                SYIFA & GOJO
              </h1>
 
              <div className="w-24 h-[1px] bg-gradient-to-r from-transparent via-[#00e5ff]/50 to-transparent my-4" />
 
              {/* Poetic JJK-themed marriage quote */}
              <p className="text-xs sm:text-sm font-serif italic text-slate-300 max-w-lg leading-relaxed mb-10 px-4">
                "Di antara miliaran probabilitas tanpa batas di semesta raya, takdir melipatgandakan ruang dan waktu untuk menyatukan detak jantung kita dalam harmoni tak terhingga."
              </p>
 
              {/* Beautiful Manga Framed Illustration */}
              <motion.div 
                initial={{ opacity: 0, scale: 0.95 }}
                animate={{ opacity: 1, scale: 1 }}
                transition={{ duration: 1.2, delay: 0.6 }}
                className="relative w-72 h-[384px] md:w-80 md:h-[426px] rounded-2xl overflow-hidden border border-[#00e5ff]/20 p-2 bg-slate-950/90 shadow-2xl shadow-black group mb-12"
              >
                <div className="absolute inset-0 bg-gradient-to-tr from-purple-500/10 via-transparent to-[#00e5ff]/5 z-10 pointer-events-none rounded-2xl" />
                {/* Image framing with nice rounded corner */}
                <div className="w-full h-full rounded-xl overflow-hidden relative bg-slate-900 flex items-center justify-center">
                  <img
                    src={brideImageSrc}
                    alt="Syifa & Gojo Satoru"
                    referrerPolicy="no-referrer"
                    className="w-full h-full object-cover grayscale opacity-90 group-hover:grayscale-0 group-hover:opacity-100 transition-all duration-1000 scale-105 group-hover:scale-100"
                  />
                  {/* Glowing Six Eyes blue light over photo */}
                  <div className="absolute inset-0 bg-gradient-to-t from-[#02050a] via-transparent to-[#00e5ff]/10 opacity-60 pointer-events-none" />
                </div>
 
                {/* Subtext overlay inside image */}
                <div className="absolute bottom-5 inset-x-5 z-20 text-left bg-slate-950/90 backdrop-blur-md p-3.5 rounded-xl border border-[#00e5ff]/20">
                  <p className="text-[10px] font-mono text-[#00e5ff] tracking-widest uppercase">The Bride</p>
                  <h4 className="text-sm font-serif text-white tracking-wider">Syifa Mardhiah</h4>
                  <p className="text-[9px] font-mono text-slate-400 mt-1">Satoru's Infinite Peace</p>
                </div>
              </motion.div>
 
              <p className="text-slate-400 font-serif tracking-[0.2em] text-xs sm:text-sm">
                Jumat, 2 Juli 2027 • Ritz-Carlton Jakarta
              </p>
            </motion.div>
          </section>

          {/* ================= MEMPELAI SECTION ================= */}
          <section id="section-mempelai" className="py-24 relative max-w-5xl mx-auto px-6">
            <div className="text-center mb-16">
              <span className="text-[#00e5ff] font-mono tracking-widest text-[10px] uppercase block mb-2">Mempelai Berbahagia</span>
              <h2 className="text-3xl font-serif text-white tracking-widest">Syukuran Pernikahan</h2>
              <p className="text-xs font-mono text-purple-400 tracking-wider mt-1 uppercase">THE BRIDE & THE GROOM</p>
              <div className="w-12 h-[1px] bg-[#00e5ff]/20 mx-auto mt-4" />
            </div>

            <div className="grid grid-cols-1 md:grid-cols-2 gap-12 items-start relative z-10">
              
              {/* Bride profile */}
              <motion.div
                initial={{ opacity: 0, x: -30 }}
                whileInView={{ opacity: 1, x: 0 }}
                viewport={{ once: true }}
                transition={{ duration: 0.8 }}
                className="bg-[#02050a]/60 backdrop-blur-md border border-white/10 p-8 rounded-3xl relative overflow-hidden group hover:border-[#00e5ff]/30 transition-colors text-center flex flex-col items-center shadow-lg shadow-[#00e5ff]/5"
              >
                {/* Visual backdrop design */}
                <div className="absolute top-0 inset-x-0 h-1 bg-gradient-to-r from-transparent via-[#00e5ff]/30 to-transparent" />
                
                {/* Image miniature avatar */}
                <div className="w-24 h-24 rounded-full overflow-hidden border border-[#00e5ff]/20 mb-6 bg-slate-900 shadow-lg">
                  <img
                    src={brideImageSrc}
                    alt="Syifa Portrait"
                    referrerPolicy="no-referrer"
                    className="w-full h-full object-cover object-top filter grayscale contrast-110 group-hover:grayscale-0 transition-all duration-700"
                  />
                </div>

                <h3 className="text-2xl font-serif text-white tracking-wider mb-2">Syifa Mardhiah, S.Pd.</h3>
                <p className="text-xs font-mono text-[#00e5ff] tracking-widest uppercase mb-4">Pengantin Wanita</p>
                <p className="text-xs text-slate-300 font-light leading-relaxed max-w-sm mb-6">
                  Putri tercinta dari keluarga Bapak H. Mardhiah & Ibu Hj. Aminah. Seorang pendidik berhati mulia, penuh kelembutan, dan ketenangan jiwa yang melengkapi segala tak terhingga.
                </p>
                <div className="border border-white/10 bg-slate-900/30 rounded-xl px-4 py-2 font-mono text-[9px] tracking-widest text-[#00e5ff] uppercase">
                  @syifamardhiah
                </div>
              </motion.div>

              {/* Groom profile */}
              <motion.div
                initial={{ opacity: 0, x: 30 }}
                whileInView={{ opacity: 1, x: 0 }}
                viewport={{ once: true }}
                transition={{ duration: 0.8 }}
                className="bg-[#02050a]/60 backdrop-blur-md border border-white/10 p-8 rounded-3xl relative overflow-hidden group hover:border-purple-500/30 transition-colors text-center flex flex-col items-center shadow-lg shadow-purple-500/5"
              >
                {/* Visual backdrop design */}
                <div className="absolute top-0 inset-x-0 h-1 bg-gradient-to-r from-transparent via-purple-500/30 to-transparent" />
                
                {/* Gojo Avatar */}
                <div className="w-24 h-24 rounded-full overflow-hidden border border-purple-500/20 mb-6 bg-slate-900 flex items-center justify-center relative group-hover:border-[#00e5ff]/40 transition-colors shadow-lg">
                  <div className="absolute inset-0 bg-gradient-to-br from-purple-950/20 to-slate-950" />
                  {/* Creative representation of Satoru Gojo - beautiful starry sky inside, with blue eyes icon */}
                  <div className="relative text-center z-10 flex flex-col items-center justify-center">
                    <span className="text-[10px] font-mono tracking-widest text-purple-400 font-bold uppercase mb-1">GOJO</span>
                    <span className="text-xl">🕶️</span>
                  </div>
                </div>

                <h3 className="text-2xl font-serif text-white tracking-wider mb-2">Gojo Satoru</h3>
                <p className="text-xs font-mono text-purple-400 tracking-widest uppercase mb-4">Pengantin Pria</p>
                <p className="text-xs text-slate-300 font-light leading-relaxed max-w-sm mb-6">
                  Putra tunggal dari klan legendaris Gojo, Kyoto. Tokoh terkuat yang akhirnya menyerahkan pertahanannya yang abadi ("Infinity") di hadapan kelembutan senyum tulus Syifa.
                </p>
                <div className="border border-white/10 bg-slate-900/30 rounded-xl px-4 py-2 font-mono text-[9px] tracking-widest text-purple-400 uppercase">
                  @satoru.strongest
                </div>
              </motion.div>

            </div>
          </section>

          {/* ================= BENTO GRAPHIC: LOVE STORY ================= */}
          <section id="section-story" className="py-16 max-w-4xl mx-auto px-6">
            <div className="bg-gradient-to-b from-[#02050a] to-[#02050a]/90 border border-white/10 rounded-3xl p-8 md:p-12 relative overflow-hidden shadow-2xl">
              <div className="absolute top-0 right-0 w-64 h-64 bg-purple-500/5 blur-[80px] rounded-full pointer-events-none" />
              
              <div className="max-w-xl">
                <span className="text-[#00e5ff] font-mono tracking-widest text-[9px] uppercase">Amanat Janji Suci</span>
                <h3 className="text-2xl font-serif text-white tracking-wide mt-2 mb-6">Dua Dunia, Satu Ruang Tak Terbatas</h3>
                
                <p className="text-xs text-slate-300 font-light leading-relaxed mb-6">
                  "Satoru selalu berkata bahwa ia melindungi dunia dengan jarak tanpa batasnya. Namun saat bersamaku, jarak tanpa batas itu runtuh. Kami menyadari bahwa cinta sejati bukanlah tentang menjauh agar tak terluka, melainkan tentang membuka ruang terdalam agar bisa saling mendekap dalam doa yang tulus."
                </p>

                <p className="text-xs text-[#00e5ff]/90 font-mono tracking-widest italic">— Syifa Mardhiah</p>
              </div>

              <div className="mt-8 border-t border-white/5 pt-8 flex items-center justify-between text-xs font-mono text-slate-500">
                <span>RESEP: JUJUTSU KAISEN THEME</span>
                <span>MURYŌKŪSHO © 2027</span>
              </div>
            </div>
          </section>

          {/* ================= COUNTDOWN SECTION ================= */}
          <section id="section-countdown" className="py-12 relative z-10 max-w-4xl mx-auto px-6 text-center">
            <span className="text-[#00e5ff] font-mono tracking-widest text-xs uppercase block mb-2">Menuju Hari Bahagia</span>
            <h2 className="text-3xl font-serif text-white tracking-wide">Hitung Mundur Acara</h2>
            <p className="text-xs text-slate-400 max-w-md mx-auto mt-2 font-light">
              Momen sakral pengikatan sumpah suci yang akan diselenggarakan pada tanggal 2 Juli 2027.
            </p>
            <div className="w-12 h-[1px] bg-[#00e5ff]/20 mx-auto mt-4 mb-8" />

            <Countdown />
          </section>

          {/* ================= MAP & WAKTU SECTION ================= */}
          <section id="section-location" className="py-12 relative z-10">
            <MapSection />
          </section>

          {/* ================= GUESTBOOK SECTION ================= */}
          <section id="section-guestbook" className="py-12 relative z-10">
            <Guestbook />
          </section>

          {/* ================= PROTOCOL & FOOTER ================= */}
          <footer className="text-center py-20 border-t border-white/5 relative z-10">
            <div className="max-w-md mx-auto px-6 space-y-4">
              <span className="text-[#00e5ff] font-mono tracking-widest text-[10px] uppercase">Ucapan Terima Kasih</span>
              <p className="text-xs text-slate-300 font-light leading-relaxed">
                Merupakan suatu kehormatan dan kebahagiaan bagi kami sekeluarga apabila Bapak/Ibu/Saudara/i berkenan hadir memberikan doa restu untuk kedua mempelai.
              </p>
              <p className="text-[10px] font-mono text-slate-500 tracking-widest uppercase pt-6">
                Keluarga Besar Satoru Gojo & H. Mardhiah
              </p>
              <div className="pt-8">
                <span className="font-display text-slate-400 text-lg tracking-[0.3em]">SYIFA & GOJO</span>
                <p className="text-[9px] font-mono text-[#00e5ff]/60 tracking-widest mt-2">DESIGNED WITH ELEGANT MINIMALISM & LIMITLESS LOVE</p>
              </div>
            </div>
          </footer>

        </motion.div>
      )}

    </div>
  );
}
