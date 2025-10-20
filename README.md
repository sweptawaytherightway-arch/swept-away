import React, { useEffect } from "react";
import { HashRouter, Routes, Route, Link, useLocation } from "react-router-dom";
import { CheckCircle2, PiggyBank, ShieldCheck, Sparkles, Clock, ChevronRight, Phone, Mail, MapPin } from "lucide-react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Textarea } from "@/components/ui/textarea";
import { motion } from "framer-motion";

export default function App() {
  return (
    <HashRouter>
      <ScrollToTop />
      <Layout>
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/whyus" element={<WhyUs />} />
          <Route path="/pricing" element={<Pricing />} />
          <Route path="/contact" element={<Contact />} />
        </Routes>
      </Layout>
    </HashRouter>
  );
}

function ScrollToTop() {
  const { pathname } = useLocation();
  useEffect(() => { window.scrollTo(0, 0); }, [pathname]);
  return null;
}

function Layout({ children }: { children: React.ReactNode }) {
  return (
    <div className="min-h-screen w-full bg-white text-gray-900">
      <header className="sticky top-0 z-40 backdrop-blur bg-white/80 border-b">
        <div className="max-w-6xl mx-auto px-4 py-3 flex items-center justify-between">
          <div className="flex items-center gap-3">
            <span className="inline-flex h-9 w-9 items-center justify-center rounded-2xl bg-gray-900 text-white text-lg">🧼</span>
            <span className="font-semibold text-lg tracking-tight">Swept Away Facilities</span>
          </div>
          <nav className="hidden md:flex items-center gap-6 text-sm">
            <NavLink to="/">Home</NavLink>
            <NavLink to="/whyus">Why Us</NavLink>
            <NavLink to="/pricing">Pricing</NavLink>
            <NavLink to="/contact">Contact</NavLink>
          </nav>
          <div className="flex items-center gap-2">
            <Link to="/contact"><Button className="rounded-2xl">Get a Quote</Button></Link>
          </div>
        </div>
      </header>
      {children}
    </div>
  );
}

function NavLink({ to, children }: { to: string, children: React.ReactNode }) {
  const { pathname } = useLocation();
  const active = pathname === to;
  return <Link to={to} className={`hover:text-gray-600 ${active ? 'text-gray-900 font-semibold' : ''}`}>{children}</Link>;
}

// ---------------- HOME ----------------
function Home() {
  return (
    <section className="relative overflow-hidden">
      <div className="absolute inset-0 bg-[radial-gradient(ellipse_at_top,rgba(24,24,27,0.06),transparent_60%)]" />
      <div className="max-w-6xl mx-auto px-4 py-16 md:py-24 grid md:grid-cols-2 gap-10 items-center">
        <motion.div initial={{ opacity: 0, y: 12 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.5 }}>
          <h1 className="text-4xl md:text-5xl font-bold leading-tight tracking-tight">
            Premium office & winery cleaning, <span className="bg-yellow-200 px-2 -rotate-1 inline-block rounded">for less</span>
          </h1>
          <p className="mt-5 text-lg text-gray-600 max-w-prose">
            We help managers replace underperforming crews with a reliable, audit-ready service that saves money and raises your standard. Month-to-month, no lock-in.
          </p>
          <ul className="mt-6 space-y-3 text-gray-700">
            <li className="flex items-start gap-2"><CheckCircle2 className="h-5 w-5 mt-0.5"/>Average client saves 12–18% vs current contract</li>
            <li className="flex items-start gap-2"><CheckCircle2 className="h-5 w-5 mt-0.5"/>24-hour issue resolution SLA, photo proof in your inbox</li>
            <li className="flex items-start gap-2"><CheckCircle2 className="h-5 w-5 mt-0.5"/>Insured, background-checked pros, GMP-aware for production areas</li>
          </ul>
          <div className="mt-7 flex flex-col sm:flex-row gap-3">
            <Link to="/contact"><Button size="lg" className="rounded-2xl">Get a same-day quote</Button></Link>
            <Link to="/pricing" className="inline-flex items-center gap-2 text-gray-800 font-medium hover:underline">See pricing <ChevronRight className="h-4 w-4"/></Link>
          </div>
          <p className="mt-3 text-sm text-gray-500">Serving Napa, Sonoma, American Canyon, and surrounding areas.</p>
        </motion.div>

        <motion.div initial={{ opacity: 0, y: 12 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.6, delay: 0.1 }}>
          <Card className="rounded-3xl shadow-xl">
            <CardContent className="p-6">
              <div className="grid grid-cols-2 gap-4 text-sm">
                <Stat icon={<PiggyBank className="h-5 w-5"/>} label="Avg Savings" value="12–18%"/>
                <Stat icon={<ShieldCheck className="h-5 w-5"/>} label="Insured" value="$2M"/>
                <Stat icon={<Clock className="h-5 w-5"/>} label="Response" value="<24 hrs"/>
                <Stat icon={<Sparkles className="h-5 w-5"/>} label="Quality Score" value="4.9/5"/>
              </div>
              <div className="mt-6 p-4 rounded-2xl bg-gray-50">
                <p className="text-xs uppercase tracking-wide text-gray-500">Quick estimator</p>
                <EstimatorForm />
              </div>
            </CardContent>
          </Card>
        </motion.div>
      </div>
    </section>
  );
}

function Stat({ icon, label, value }: { icon: React.ReactNode, label: string, value: string }) {
  return (
    <div className="flex items-center gap-3 p-3 rounded-2xl border">
      <div className="shrink-0 inline-flex h-10 w-10 items-center justify-center rounded-xl bg-gray-100">{icon}</div>
      <div>
        <p className="text-xs uppercase tracking-wide text-gray-500">{label}</p>
        <p className="font-semibold">{value}</p>
      </div>
    </div>
  );
}

function EstimatorForm() {
  return (
    <form className="grid gap-3 text-sm">
      <div className="grid grid-cols-2 gap-3">
        <Input placeholder="Sq ft (approx)" className="rounded-xl" />
        <Input placeholder="Visits / week" className="rounded-xl" />
      </div>
      <div className="grid grid-cols-1 gap-3">
        <Input placeholder="City" className="rounded-xl" />
      </div>
      <Button className="rounded-2xl" type="button">Estimate</Button>
      <p className="text-xs text-gray-500">Exact pricing after a free site walk.</p>
    </form>
  );
}

// ---------------- WHY US ----------------
function WhyUs() {
  return (
    <>
      <section className="max-w-6xl mx-auto px-4 py-20">
        <motion.div initial={{ opacity: 0, y: 10 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.5 }}>
          <h1 className="text-4xl md:text-5xl font-bold tracking-tight">Why Choose Swept Away?</h1>
          <p className="mt-5 text-lg text-gray-600 max-w-2xl">
            We’re not your typical cleaning company. We combine premium service, fair pricing, and complete accountability — all built to save you time, money, and stress.
          </p>
        </motion.div>
      </section>

      <section className="bg-gray-50 py-16">
        <div className="max-w-6xl mx-auto px-4 grid md:grid-cols-2 gap-10 items-center">
          <motion.div initial={{ opacity: 0, y: 10 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.5 }}>
            <h2 className="text-3xl font-bold tracking-tight">Our Story</h2>
            <p className="mt-5 text-gray-700 leading-relaxed">
              Swept Away began as a small family business run by the Bellerose family cleaning local homes, driven by a simple goal — to make spaces shine and clients happy. Over time, our reputation for reliability and quality grew, allowing us to expand into offices, retail, and industrial facilities. With over <strong>15 years of hands-on experience</strong>, we’ve perfected our craft and built a trusted team that takes pride in every job. Now, we’re taking the next step — serving large companies and commercial clients with the same care and attention that started it all.
            </p>
          </motion.div>
          <motion.div initial={{ opacity: 0, y: 10 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.6, delay: 0.1 }}>
            <Card className="rounded-3xl shadow-xl">
              <CardContent className="p-6">
                <h3 className="font-semibold text-lg mb-3">Built on Hard Work</h3>
                <p className="text-gray-600 leading-relaxed">
                  What started as weekend house cleanings turned into a full-service operation trusted by businesses across the region. Every new contract reminds us of our journey — and why we’ll never stop striving for excellence.
                </p>
              </CardContent>
            </Card>
          </motion.div>
        </div>
      </section>

      <section className="max-w-6xl mx-auto px-4 py-10 grid md:grid-cols-3 gap-6">
        <Benefit icon={<PiggyBank className="h-6 w-6" />} title="Real Cost Savings" desc="On average, our clients save 12–18% by switching to our optimized route system without sacrificing quality." />
        <Benefit icon={<ShieldCheck className="h-6 w-6" />} title="Insured & Verified" desc="We carry $2M in liability insurance, workers comp, and every crew member is background-checked for your safety." />
        <Benefit icon={<Sparkles className="h-6 w-6" />} title="Proven Quality" desc="With 4.9/5 average quality ratings, we send photo proof after each visit — you’ll never wonder if it was cleaned right." />
      </section>

      <section className="bg-gray-50 py-16">
        <div className="max-w-6xl mx-auto px-4 grid md:grid-cols-2 gap-10 items-center">
          <motion.div initial={{ opacity: 0, y: 10 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.5 }}>
            <h2 className="text-3xl font-bold tracking-tight">We Raise the Standard</h2>
            <ul className="mt-5 space-y-3 text-gray-700">
              <li className="flex items-start gap-2"><CheckCircle2 className="h-5 w-5 mt-0.5"/>24-hour issue resolution policy</li>
              <li className="flex items-start gap-2"><CheckCircle2 className="h-5 w-5 mt-0.5"/>Detailed cleaning checklists</li>
              <li className="flex items-start gap-2"><CheckCircle2 className="h-5 w-5 mt-0.5"/>Time-stamped photo reports</li>
              <li className="flex items-start gap-2"><CheckCircle2 className="h-5 w-5 mt-0.5"/>GMP-aware procedures for wineries & offices</li>
            </ul>
          </motion.div>
          <motion.div initial={{ opacity: 0, y: 10 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.6, delay: 0.1 }}>
            <Card className="rounded-3xl shadow-xl">
              <CardContent className="p-6">
                <h3 className="font-semibold text-lg mb-3">Our Promise</h3>
                <p className="text-gray-600 leading-relaxed">
                  If your facility isn’t spotless, we’ll make it right within 24 hours — no questions asked. Our service guarantee is built to earn your trust every day.
                </p>
              </CardContent>
            </Card>
          </motion.div>
        </div>
      </section>

      <section className="max-w-6xl mx-auto px-4 py-20 text-center">
        <h2 className="text-3xl font-bold tracking-tight">See the difference yourself</h2>
        <p className="text-gray-600 mt-3">Schedule a free walkthrough and get a same-day quote tailored to your space.</p>
        <Link to="/contact" className="inline-block mt-6">
          <button className="bg-gray-900 text-white px-8 py-3 rounded-2xl text-sm font-medium hover:bg-gray-800 transition">Request a Quote</button>
        </Link>
      </section>
    </>
  );
}

function Benefit({ icon, title, desc }: { icon: React.ReactNode, title: string, desc: string }) {
  return (
    <Card className="rounded-3xl">
      <CardContent className="p-6">
        <div className="inline-flex h-10 w-10 items-center justify-center rounded-xl bg-gray-100 mb-3">{icon}</div>
        <h3 className="font-semibold text-lg">{title}</h3>
        <p className="text-gray-600 mt-1">{desc}</p>
      </CardContent>
    </Card>
  );
}

// ---------------- PRICING ----------------
function Pricing() {
  return (
    <>
      <section className="max-w-6xl mx-auto px-4 py-20 text-center">
        <motion.div initial={{ opacity: 0, y: 10 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.5 }}>
          <h1 className="text-4xl md:text-5xl font-bold tracking-tight">Simple, Transparent Pricing</h1>
          <p className="mt-5 text-lg text-gray-600 max-w-2xl mx-auto">
            Honest rates designed for your facility size and schedule.
          </p>
        </motion.div>
      </section>

      <section className="max-w-6xl mx-auto px-4 pb-12 grid md:grid-cols-3 gap-6">
        <PriceCard
          tier="Starter"
          priceFrom="$450/mo"
          tagline="Perfect for small offices"
          points={["Up to 3,000 sq ft", "2–3 visits / week", "All supplies included", "24-hour response"]}
          subject="Starter Plan Quote"
        />
        <PriceCard
          tier="Standard"
          featured
          priceFrom="Custom Quote"
          tagline="Our most popular plan"
          points={["3,000–10,000 sq ft", "Customizable visits", "Floor care rotation", "Photo report each visit"]}
          subject="Standard Plan Quote"
        />
        <PriceCard
          tier="Premium"
          priceFrom="Custom Quote"
          tagline="For large facilities"
          points={["10,000+ sq ft", "Customizable visits", "Dedicated site manager", "GMP-aware crew"]}
          subject="Premium Plan Quote"
        />
      </section>
    </>
  );
}

function PriceCard({ tier, priceFrom, tagline, points, featured, subject }: { tier: string, priceFrom: string, tagline: string, points: string[], featured?: boolean, subject?: string }) {
  const mailto = `mailto:sweptawaytherightway@gmail.com?subject=${encodeURIComponent(subject || tier + ' Plan Quote')}`;
  return (
    <Card className={`rounded-3xl relative ${featured ? 'ring-2 ring-gray-900' : ''}`}>
      {featured && <div className="absolute -top-3 right-4 bg-gray-900 text-white text-xs px-2 py-1 rounded-full">Best Value</div>}
      <CardContent className="p-6">
        <h3 className="font-semibold text-lg">{tier}</h3>
        <p className="text-3xl font-bold mt-1">{priceFrom}</p>
        <p className="text-gray-600 text-sm">{tagline}</p>
        <ul className="mt-4 space-y-2 text-sm">
          {points.map((p, i) => (
            <li key={i} className="flex items-start gap-2"><CheckCircle2 className="h-4 w-4 mt-0.5 text-green-600" />{p}</li>
          ))}
        </ul>
        <div className="mt-5 grid grid-cols-2 gap-2">
          <Link to="/contact"><Button className="w-full rounded-2xl">Request Quote</Button></Link>
          <a href={mailto}><Button variant="secondary" className="w-full rounded-2xl">Email Us</Button></a>
        </div>
      </CardContent>
    </Card>
  );
}

// ---------------- CONTACT ----------------
function Contact() {
  return (
    <>
      <section className="max-w-6xl mx-auto px-4 py-20 grid md:grid-cols-2 gap-12 items-center">
        <motion.div initial={{ opacity: 0, y: 10 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.5 }}>
          <h1 className="text-4xl md:text-5xl font-bold tracking-tight">Get in Touch</h1>
          <p className="mt-5 text-lg text-gray-600 max-w-prose">
            Have questions, need a quote, or want to schedule a walkthrough? Our team will respond within 24 hours.
          </p>
          <ul className="mt-6 space-y-3 text-gray-700">
            <li className="flex items-center gap-2"><Phone className="h-5 w-5"/> 707 460 7944</li>
            <li className="flex items-center gap-2"><Mail className="h-5 w-5"/> sweptawaytherightway@gmail.com</li>
            <li className="flex items-center gap-2"><MapPin className="h-5 w-5"/> Napa, Sonoma, American Canyon</li>
          </ul>
          <div className="mt-8 space-y-2 text-sm text-gray-500">
            <p className="flex items-start gap-2"><CheckCircle2 className="h-4 w-4 mt-0.5"/>Fully insured and background-checked</p>
            <p className="flex items-start gap-2"><CheckCircle2 className="h-4 w-4 mt-0.5"/>Free on-site quotes within 48 hours</p>
          </div>
        </motion.div>

        <motion.div initial={{ opacity: 0, y: 10 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.6, delay: 0.1 }}>
          <Card className="rounded-3xl shadow-xl">
            <CardContent className="p-6">
              <form name="contact" method="POST" data-netlify="true" className="space-y-4">
                <input type="hidden" name="form-name" value="contact" />
                <div className="grid md:grid-cols-2 gap-3">
                  <Input required placeholder="Full Name" name="name" className="rounded-xl"/>
                  <Input required type="email" placeholder="Email" name="email" className="rounded-xl"/>
                </div>
                <div className="grid md:grid-cols-2 gap-3">
                  <Input placeholder="Phone Number" name="phone" className="rounded-xl"/>
                  <Input placeholder="Company" name="company" className="rounded-xl"/>
                </div>
                <Textarea required placeholder="Message" name="message" className="rounded-xl"/>
                <Button type="submit" className="w-full rounded-2xl">Send Message</Button>
                <p className="text-xs text-gray-500 mt-2">We’ll reply as soon as possible — usually within 24 hours.</p>
              </form>
            </CardContent>
          </Card>
        </motion.div>
      </section>

      <section className="bg-gray-50 py-16">
        <div className="max-w-6xl mx-auto px-4 text-center">
          <h2 className="text-3xl font-bold tracking-tight">Serving Northern California</h2>
          <p className="mt-3 text-gray-600">From Napa to Sonoma to American Canyon — we’re local and ready to help.</p>
          <div className="mt-8 rounded-3xl overflow-hidden shadow-xl">
            <iframe
              title="Swept Away Map"
              src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3142.781496612898!2d-122.296!3d38.2975!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x8084be7f02000001%3A0x0000000000000000!2sNapa%2C%20CA!5e0!3m2!1sen!2sus!4v1618359042114!5m2!1sen!2sus"
              width="100%"
              height="400"
              style={{ border: 0 }}
              allowFullScreen=""
              loading="lazy"
            ></iframe>
          </div>
        </div>
      </section>
    </>
  );
}
