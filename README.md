# capex-landing-page
import React from "react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Sparkles, ShieldCheck, Globe, Wallet } from "lucide-react";
import { motion } from "framer-motion";

const features = [
  {
    icon: Sparkles,
    title: "AI Smart Matchmaking",
    description:
      "Our AI engine connects verified users with smart contracts tailored to their investment preferences and goals.",
    iconColor: "text-purple-400",
  },
  {
    icon: Globe,
    title: "Live Data Feeds",
    description:
      "Real-time market data and contract performance tracking through integrated oracles and feeds.",
    iconColor: "text-green-400",
  },
  {
    icon: ShieldCheck,
    title: "Genesis Identity Blockchain",
    description:
      "All users are issued a Genesis Identity stored on-chain, signed with private keys and validated across contracts.",
    iconColor: "text-blue-400",
  },
  {
    icon: Wallet,
    title: "Wallet & Smart Contract Signing",
    description:
      "Secure MetaMask wallet integration, on-chain signing, and contract interaction capabilities.",
    iconColor: "text-yellow-400",
  },
];

const FeatureCard = ({ icon: Icon, title, description, iconColor }) => (
  <Card className="bg-white/5 backdrop-blur-md border border-white/10 rounded-2xl shadow-2xl">
    <CardContent className="p-6">
      <Icon className={`w-10 h-10 ${iconColor} mb-4`} />
      <h2 className="text-xl font-semibold mb-2">{title}</h2>
      <p className="text-sm text-gray-300">{description}</p>
    </CardContent>
  </Card>
);

export default function HomePage() {
  return (
    <div className="min-h-screen bg-gradient-to-br from-black via-slate-900 to-zinc-800 text-white p-6">
      
      {/* Header / Navbar */}
      <header className="flex justify-between items-center mb-8">
        <h1 className="text-2xl font-bold text-white">CAPEX</h1>
        <nav className="space-x-6 text-gray-300 text-sm">
          <a href="#features" className="hover:text-white">Features</a>
          <a href="#vision" className="hover:text-white">Vision</a>
          <a href="#contact" className="hover:text-white">Contact</a>
        </nav>
      </header>

      {/* Hero Title */}
      <motion.h1
        initial={{ opacity: 0, y: -50 }}
        animate={{ opacity: 1, y: 0 }}
        transition={{ duration: 1 }}
        className="text-5xl font-extrabold text-center mb-4 bg-gradient-to-r from-purple-400 via-pink-500 to-red-500 text-transparent bg-clip-text"
      >
        CAPEX GLOBAL EXCHANGE
      </motion.h1>
      <p className="text-center text-gray-400 mt-4 text-lg max-w-2xl mx-auto">
        AI-powered global contract exchange platform connecting smart investors with verified ventures.
      </p>

      {/* Feature Cards */}
      <section id="features" className="mt-14 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        {features.map((feature, idx) => (
          <FeatureCard key={idx} {...feature} />
        ))}
      </section>

      {/* Launch Demo Button */}
      <div className="text-center mt-10">
        <Button size="lg" className="bg-gradient-to-r from-pink-500 via-red-500 to-yellow-500 text-white text-lg px-10 py-6 rounded-full shadow-lg hover:scale-105 transition-transform">
          Launch Exchange Demo
        </Button>
      </div>

      {/* Vision Section */}
      <section id="vision" className="mt-20 text-center max-w-3xl mx-auto">
        <h2 className="text-3xl font-bold mb-4 text-white">Our Vision</h2>
        <p className="text-gray-400 text-lg">
          Capex is building a decentralized future where smart contracts, identity, and capital meet in a secure, AI-driven ecosystem. 
          We aim to enable global equity participation with zero friction and full transparency.
        </p>
      </section>

      {/* CTA / Contact Section */}
      <section id="contact" className="text-center mt-16">
        <p className="text-gray-400 text-sm mb-4">Want to learn more or get involved?</p>
        <Button size="lg" className="bg-white text-black font-bold px-6 py-4 rounded-full hover:bg-gray-200 transition-all">
          Request Investor Deck
        </Button>
        <p className="text-sm mt-4 text-gray-400">Email us at <a href="mailto:invest@capex.global" className="underline hover:text-white">invest@capex.global</a></p>
      </section>

      {/* Footer */}
      <footer className="mt-20 text-center text-gray-500 text-sm">
        &copy; {new Date().getFullYear()} Capex Global Exchange. All rights reserved.
      </footer>
    </div>
  );
}
