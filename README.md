import { useState, useEffect, useRef } from "react";

const MAPS_API_KEY = "AIzaSyD-9tSrke72PouQMnMX-a7eZSW0jkFMBWY";

// ─── Mock Data ────────────────────────────────────────────────────────────────
const MOCK_LOANS = [
  { id: 1, name: "Marcus Webb", photo: null, amount: 2500, paid: 800, city: "Toronto", province: "ON", postal: "M5V 2T6", dueDate: "2026-03-15", lat: 43.6426, lng: -79.3871, status: "overdue", payments: [{ date: "2026-01-10", amount: 400 }, { date: "2026-02-10", amount: 400 }], sharedToCommunity: true },
  { id: 2, name: "Priya Nair", photo: null, amount: 1200, paid: 1200, city: "Mississauga", province: "ON", postal: "L5B 3C1", dueDate: "2026-04-01", lat: 43.5890, lng: -79.6441, status: "paid", payments: [{ date: "2026-01-15", amount: 600 }, { date: "2026-02-15", amount: 600 }], sharedToCommunity: false },
  { id: 3, name: "Devon Clarke", photo: null, amount: 3000, paid: 500, city: "Brampton", province: "ON", postal: "L6Y 4S2", dueDate: "2026-04-20", lat: 43.7315, lng: -79.7624, status: "overdue", payments: [{ date: "2026-03-01", amount: 500 }], sharedToCommunity: true },
  { id: 4, name: "Hana Yoshida", photo: null, amount: 800, paid: 400, city: "Vaughan", province: "ON", postal: "L4K 5W5", dueDate: "2026-05-10", lat: 43.8563, lng: -79.5085, status: "active", payments: [{ date: "2026-03-20", amount: 400 }], sharedToCommunity: false },
  { id: 5, name: "Kwame Asante", photo: null, amount: 5000, paid: 0, city: "Scarborough", province: "ON", postal: "M1P 2M1", dueDate: "2026-02-28", lat: 43.7731, lng: -79.2576, status: "overdue", payments: [], sharedToCommunity: false },
];

const COMMUNITY_ALERTS = [
  { id: 101, name: "T. Morrison", city: "Toronto", province: "ON", postal: "M4K 1N6", lat: 43.6778, lng: -79.3506, reportedBy: "A. Chen", reportedAt: "2026-04-10", amountOwed: 1800, daysOverdue: 17, riskLevel: "high", confirmedBy: 3 },
  { id: 102, name: "R. Okafor", city: "Etobicoke", province: "ON", postal: "M8V 1X1", lat: 43.6089, lng: -79.5024, reportedBy: "M. Patel", reportedAt: "2026-04-18", amountOwed: 950, daysOverdue: 9, riskLevel: "medium", confirmedBy: 1 },
  { id: 103, name: "J. Kowalski", city: "North York", province: "ON", postal: "M2N 5S7", lat: 43.7677, lng: -79.4107, reportedBy: "D. Williams", reportedAt: "2026-04-20", amountOwed: 3200, daysOverdue: 7, riskLevel: "high", confirmedBy: 5 },
  { id: 104, name: "S. Bergmann", city: "Scarborough", province: "ON", postal: "M1K 2Z4", lat: 43.7575, lng: -79.2393, reportedBy: "K. Mensah", reportedAt: "2026-04-24", amountOwed: 600, daysOverdue: 3, riskLevel: "low", confirmedBy: 0 },
];

// ─── Helpers ──────────────────────────────────────────────────────────────────
const fmt = (n) => `$${Number(n).toLocaleString("en-CA", { minimumFractionDigits: 2 })}`;
const initials = (name) => name.split(" ").map(w => w[0]).join("").toUpperCase();
const colorFor = (name) => ["#C9A84C","#7B61FF","#E05A5A","#3DA85C","#3B82F6","#F97316"][name.charCodeAt(0) % 6];
const daysUntil = (date) => Math.ceil((new Date(date) - new Date()) / 86400000);
const statusColor = (s) => ({ paid: "#3DA85C", overdue: "#E05A5A", active: "#C9A84C" }[s] || "#888");
const riskColor = (r) => ({ high: "#E05A5A", medium: "#F97316", low: "#C9A84C" }[r] || "#888");

// ─── Google Maps Loader ───────────────────────────────────────────────────────
function useGoogleMaps() {
  const [loaded, setLoaded] = useState(!!window.google);
  useEffect(() => {
    if (window.google) return;
    const existing = document.querySelector('script[data-gmaps]');
    if (existing) { existing.addEventListener('load', () => setLoaded(true)); return; }
    const s = document.createElement("script");
    s.dataset.gmaps = "1";
    s.src = `https://maps.googleapis.com/maps/api/js?key=${MAPS_API_KEY}`;
    s.async = true;
    s.onload = () => setLoaded(true);
    document.head.appendChild(s);
  }, []);
  return loaded;
}

// ─── Live Google Map ──────────────────────────────────────────────────────────
function LiveMap({ markers, onMarkerClick }) {
  const ref = useRef(null);
  const mapRef = useRef(null);
  const mapsLoaded = useGoogleMaps();

  useEffect(() => {
    if (!mapsLoaded || !ref.current || mapRef.current) return;
    mapRef.current = new window.google.maps.Map(ref.current, {
      center: { lat: 43.72, lng: -79.42 },
      zoom: 10,
      disableDefaultUI: true,
      zoomControl: true,
      styles: [
        { elementType: "geometry", stylers: [{ color: "#0d0d0d" }] },
        { elementType: "labels.text.stroke", stylers: [{ color: "#0d0d0d" }] },
        { elementType: "labels.text.fill", stylers: [{ color: "#746855" }] },
        { featureType: "administrative.locality", elementType: "labels.text.fill", stylers: [{ color: "#c9a84c" }] },
        { featureType: "road", elementType: "geometry", stylers: [{ color: "#1a1a1a" }] },
        { featureType: "road.highway", elementType: "geometry", stylers: [{ color: "#2c2c2c" }] },
        { featureType: "road.highway", elementType: "labels.text.fill", stylers: [{ color: "#f3d19c" }] },
        { featureType: "water", elementType: "geometry", stylers: [{ color: "#050a14" }] },
        { featureType: "poi", stylers: [{ visibility: "off" }] },
        { featureType: "transit", stylers: [{ visibility: "off" }] },
      ],
    });
  }, [mapsLoaded]);

  useEffect(() => {
    if (!mapRef.current || !window.google) return;
    mapRef.current._markers?.forEach(m => m.setMap(null));
    mapRef.current._circles?.forEach(c => c.setMap(null));
    mapRef.current._markers = [];
    mapRef.current._circles = [];

    markers.forEach(m => {
      const color = m.type === "community" ? "#F97316" : "#E05A5A";
      const marker = new window.google.maps.Marker({
        position: { lat: m.lat, lng: m.lng },
        map: mapRef.current,
        title: m.name,
        icon: { path: window.google.maps.SymbolPath.CIRCLE, scale: 10, fillColor: color, fillOpacity: 1, strokeColor: "#fff", strokeWeight: 2 },
      });
      const circle = new window.google.maps.Circle({
        map: mapRef.current,
        center: { lat: m.lat, lng: m.lng },
        radius: 1000,
        fillColor: color, fillOpacity: 0.08,
        strokeColor: color, strokeOpacity: 0.3, strokeWeight: 1,
      });
      if (onMarkerClick) marker.addListener("click", () => onMarkerClick(m));
      mapRef.current._markers.push(marker);
      mapRef.current._circles.push(circle);
    });
  }, [markers, mapsLoaded]);

  if (!mapsLoaded) return (
    <div style={{ height: "100%", display: "flex", flexDirection: "column", alignItems: "center", justifyContent: "center", background: "#080808", gap: 12 }}>
      <div style={{ width: 28, height: 28, border: "3px solid #222", borderTopColor: "#C9A84C", borderRadius: "50%", animation: "spin 0.8s linear infinite" }} />
      <div style={{ color: "#444", fontSize: 12 }}>Loading map…</div>
      <style>{`@keyframes spin{to{transform:rotate(360deg)}}`}</style>
    </div>
  );
  return <div ref={ref} style={{ width: "100%", height: "100%" }} />;
}

// ─── Fallback SVG Map (GTA) ───────────────────────────────────────────────────
function FallbackMap({ markers, onMarkerClick }) {
  const [sel, setSel] = useState(null);
  const B = { minLat: 43.55, maxLat: 43.92, minLng: -79.87, maxLng: -79.15 };
  const pos = (lat, lng) => ({
    x: ((lng - B.minLng) / (B.maxLng - B.minLng)) * 100,
    y: 100 - ((lat - B.minLat) / (B.maxLat - B.minLat)) * 100,
  });

  return (
    <div style={{ position: "relative", width: "100%", height: "100%", background: "#050a10", overflow: "hidden" }}>
      <svg style={{ position: "absolute", inset: 0, width: "100%", height: "100%", opacity: 0.08 }}>
        {[...Array(12)].map((_, i) => <line key={`h${i}`} x1="0" y1={`${i*9}%`} x2="100%" y2={`${i*9}%`} stroke="#C9A84C" strokeWidth="0.5" />)}
        {[...Array(12)].map((_, i) => <line key={`v${i}`} x1={`${i*9}%`} y1="0" x2={`${i*9}%`} y2="100%" stroke="#C9A84C" strokeWidth="0.5" />)}
      </svg>
      <div style={{ position: "absolute", bottom: 0, left: 0, right: 0, height: "22%", background: "linear-gradient(0deg,rgba(5,10,20,0.9),transparent)" }} />
      <div style={{ position: "absolute", bottom: 6, left: 10, fontSize: 9, color: "#334", letterSpacing: 1, fontFamily: "monospace" }}>LAKE ONTARIO</div>
      <div style={{ position: "absolute", top: 8, left: 10, fontSize: 9, color: "#333", fontFamily: "monospace" }}>GREATER TORONTO AREA</div>
      <style>{`@keyframes pulse2{0%,100%{transform:translate(-50%,-50%) scale(1);opacity:.5}50%{transform:translate(-50%,-50%) scale(2.2);opacity:0}}`}</style>
      {markers.map(m => {
        const p = pos(m.lat, m.lng);
        const color = m.type === "community" ? "#F97316" : "#E05A5A";
        const isSel = sel?.id === m.id;
        return (
          <div key={m.id} style={{ position: "absolute", left: `${p.x}%`, top: `${p.y}%`, transform: "translate(-50%,-50%)", zIndex: isSel ? 20 : 10 }}>
            <div style={{ position: "absolute", top: "50%", left: "50%", width: 60, height: 60, borderRadius: "50%", background: `${color}0A`, border: `1px dashed ${color}33`, animation: "pulse2 2.5s ease-in-out infinite", pointerEvents: "none" }} />
            <div onClick={() => { const next = isSel ? null : m; setSel(next); if (onMarkerClick) onMarkerClick(next); }}
              style={{ width: 18, height: 18, borderRadius: "50%", background: color, border: "2.5px solid #fff", cursor: "pointer", position: "relative", zIndex: 2, boxShadow: `0 0 14px ${color}99`, transition: "transform .15s" }}
              onMouseEnter={e => e.currentTarget.style.transform = "scale(1.4)"}
              onMouseLeave={e => e.currentTarget.style.transform = "scale(1)"} />
            {isSel && (
              <div style={{ position: "absolute", bottom: "calc(100% + 10px)", left: "50%", transform: "translateX(-50%)", background: "#161616", border: `1px solid ${color}55`, borderRadius: 10, padding: "8px 12px", whiteSpace: "nowrap", fontSize: 11, color: "#fff", zIndex: 30, boxShadow: "0 4px 24px #000a" }}>
                <div style={{ fontWeight: 700 }}>{m.name}</div>
                <div style={{ color: "#555", fontSize: 10, marginTop: 2 }}>{m.city} · ±1km radius</div>
                {m.type === "community" && <div style={{ color: "#F97316", fontSize: 10, marginTop: 2 }}>Community Alert</div>}
              </div>
            )}
          </div>
        );
      })}
      <div style={{ position: "absolute", bottom: 8, right: 8, background: "rgba(13,13,13,0.88)", border: "1px solid #1E1E1E", borderRadius: 8, padding: "5px 10px", fontSize: 9, color: "#444" }}>Tap a pin for details · ±1km radius</div>
    </div>
  );
}

// ─── Shared UI ────────────────────────────────────────────────────────────────
function Avatar({ name, photo, size = 40 }) {
  return (
    <div style={{ width: size, height: size, borderRadius: "50%", background: colorFor(name), display: "flex", alignItems: "center", justifyContent: "center", fontSize: size * .36, fontWeight: 700, color: "#0D0D0D", flexShrink: 0, overflow: "hidden", border: "2px solid rgba(201,168,76,.2)" }}>
      {photo ? <img src={photo} style={{ width: "100%", height: "100%", objectFit: "cover" }} /> : initials(name)}
    </div>
  );
}
function Pill({ status }) {
  return <span style={{ fontSize: 10, fontWeight: 700, letterSpacing: 1, textTransform: "uppercase", padding: "3px 8px", borderRadius: 20, background: statusColor(status) + "22", color: statusColor(status), border: `1px solid ${statusColor(status)}44` }}>{status}</span>;
}
function RiskBadge({ level }) {
  return <span style={{ fontSize: 10, fontWeight: 700, letterSpacing: .5, textTransform: "uppercase", padding: "3px 8px", borderRadius: 20, background: riskColor(level) + "22", color: riskColor(level), border: `1px solid ${riskColor(level)}44` }}>{level} risk</span>;
}

// ─── Login ────────────────────────────────────────────────────────────────────
function LoginScreen({ onLogin }) {
  const [step, setStep] = useState("main");
  const [email, setEmail] = useState(""); const [pass, setPass] = useState("");
  const [phone, setPhone] = useState(""); const [otp, setOtp] = useState(""); const [otpSent, setOtpSent] = useState(false);

  const inp = (val, set, type = "text", placeholder = "") => (
    <input type={type} value={val} onChange={e => set(e.target.value)} placeholder={placeholder}
      style={{ width: "100%", background: "#1A1A1A", border: "1px solid #252525", borderRadius: 10, padding: "12px 14px", color: "#fff", fontSize: 14, fontFamily: "'DM Sans',sans-serif", outline: "none", boxSizing: "border-box", colorScheme: "dark" }} />
  );

  return (
    <div style={{ minHeight: "100vh", background: "#0D0D0D", display: "flex", flexDirection: "column", alignItems: "center", justifyContent: "center", padding: 24, fontFamily: "'DM Sans',sans-serif" }}>
      <div style={{ position: "fixed", top: -100, right: -100, width: 350, height: 350, borderRadius: "50%", background: "radial-gradient(circle,rgba(201,168,76,.1) 0%,transparent 70%)", pointerEvents: "none" }} />
      <div style={{ marginBottom: 40, textAlign: "center" }}>
        <div style={{ fontSize: 44, marginBottom: 8 }}>🔗</div>
        <div style={{ fontSize: 30, fontFamily: "'Playfair Display',serif", fontWeight: 700, color: "#C9A84C", letterSpacing: 2 }}>CuffLink</div>
        <div style={{ color: "#444", fontSize: 11, marginTop: 4, letterSpacing: 2 }}>PRIVATE LENDING · COMMUNITY PROTECTED</div>
      </div>
      <div style={{ width: "100%", maxWidth: 380, background: "#141414", border: "1px solid #1E1E1E", borderRadius: 20, padding: 26 }}>
        {step === "main" && (<>
          <div style={{ color: "#fff", fontSize: 19, fontWeight: 600, marginBottom: 4 }}>Sign in</div>
          <div style={{ color: "#444", fontSize: 13, marginBottom: 22 }}>Choose your method</div>
          {[["🔵","Continue with Google"],["🟣","Continue with Facebook"],["⬛","Continue with Apple ID"]].map(([ic,l]) => (
            <button key={l} onClick={onLogin} style={{ width:"100%", display:"flex", alignItems:"center", gap:12, background:"#1A1A1A", border:"1px solid #252525", borderRadius:12, padding:"13px 16px", cursor:"pointer", marginBottom:10, color:"#fff", fontSize:14, fontFamily:"inherit", transition:"border-color .2s" }}
              onMouseEnter={e=>e.currentTarget.style.borderColor="#C9A84C"} onMouseLeave={e=>e.currentTarget.style.borderColor="#252525"}>
              <span style={{fontSize:18}}>{ic}</span>{l}
            </button>
          ))}
          <div style={{ display:"flex", alignItems:"center", gap:10, margin:"14px 0" }}>
            <div style={{ flex:1, height:1, background:"#1E1E1E" }} /><span style={{color:"#333",fontSize:12}}>or</span><div style={{ flex:1, height:1, background:"#1E1E1E" }} />
          </div>
          {[["📱","Phone Number",()=>setStep("phone")],["✉️","Email",()=>setStep("email")]].map(([ic,l,fn]) => (
            <button key={l} onClick={fn} style={{ width:"100%", display:"flex", alignItems:"center", gap:12, background:"#1A1A1A", border:"1px solid #252525", borderRadius:12, padding:"13px 16px", cursor:"pointer", marginBottom:10, color:"#fff", fontSize:14, fontFamily:"inherit" }}
              onMouseEnter={e=>e.currentTarget.style.borderColor="#C9A84C"} onMouseLeave={e=>e.currentTarget.style.borderColor="#252525"}>
              {ic} Continue with {l}
            </button>
          ))}
        </>)}
        {step === "email" && (<>
          <button onClick={()=>setStep("main")} style={{background:"none",border:"none",color:"#C9A84C",cursor:"pointer",fontSize:13,marginBottom:14,padding:0,fontFamily:"inherit"}}>← Back</button>
          <div style={{color:"#fff",fontSize:18,fontWeight:600,marginBottom:18}}>Sign in with Email</div>
          <div style={{marginBottom:14}}><div style={{color:"#666",fontSize:11,letterSpacing:1,marginBottom:6,textTransform:"uppercase"}}>Email</div>{inp(email,setEmail,"email")}</div>
          <div style={{marginBottom:14}}><div style={{color:"#666",fontSize:11,letterSpacing:1,marginBottom:6,textTransform:"uppercase"}}>Password</div>{inp(pass,setPass,"password")}</div>
          <button onClick={onLogin} style={{width:"100%",background:"#C9A84C",border:"none",borderRadius:12,padding:14,color:"#0D0D0D",fontSize:15,fontWeight:700,cursor:"pointer",fontFamily:"inherit",marginTop:6}}>Sign In</button>
        </>)}
        {step === "phone" && (<>
          <button onClick={()=>setStep("main")} style={{background:"none",border:"none",color:"#C9A84C",cursor:"pointer",fontSize:13,marginBottom:14,padding:0,fontFamily:"inherit"}}>← Back</button>
          <div style={{color:"#fff",fontSize:18,fontWeight:600,marginBottom:18}}>Phone Verification</div>
          <div style={{marginBottom:14}}><div style={{color:"#666",fontSize:11,letterSpacing:1,marginBottom:6,textTransform:"uppercase"}}>Phone Number</div>{inp(phone,setPhone,"tel","+1 (555) 000-0000")}</div>
          {!otpSent
            ? <button onClick={()=>setOtpSent(true)} style={{width:"100%",background:"#C9A84C",border:"none",borderRadius:12,padding:14,color:"#0D0D0D",fontSize:15,fontWeight:700,cursor:"pointer",fontFamily:"inherit"}}>Send OTP</button>
            : (<>
              <div style={{color:"#3DA85C",fontSize:12,marginBottom:14}}>✓ Code sent to {phone}</div>
              <div style={{marginBottom:14}}><div style={{color:"#666",fontSize:11,letterSpacing:1,marginBottom:6,textTransform:"uppercase"}}>Enter 6-digit Code</div>
                <input type="text" value={otp} onChange={e=>setOtp(e.target.value)} maxLength={6} placeholder="000000" style={{width:"100%",background:"#1A1A1A",border:"1px solid #252525",borderRadius:10,padding:"12px 14px",color:"#fff",fontSize:22,fontFamily:"monospace",outline:"none",boxSizing:"border-box",letterSpacing:10,textAlign:"center"}} />
              </div>
              <button onClick={onLogin} style={{width:"100%",background:"#C9A84C",border:"none",borderRadius:12,padding:14,color:"#0D0D0D",fontSize:15,fontWeight:700,cursor:"pointer",fontFamily:"inherit"}}>Verify & Sign In</button>
            </>)}
        </>)}
      </div>
    </div>
  );
}

// ─── Home ─────────────────────────────────────────────────────────────────────
function HomeTab({ loans, communityAlerts, setTab }) {
  const totalOut = loans.reduce((s,l) => s+l.amount, 0);
  const totalRepaid = loans.reduce((s,l) => s+l.paid, 0);
  const missed = loans.filter(l=>l.status==="overdue").reduce((s,l) => s+(l.amount-l.paid), 0);

  return (
    <div style={{ padding: "0 16px 100px" }}>
      <div style={{ paddingTop: 24, marginBottom: 22 }}>
        <div style={{ color: "#555", fontSize: 11, letterSpacing: 2, textTransform: "uppercase" }}>Good {new Date().getHours() < 12 ? "Morning" : "Evening"}</div>
        <div style={{ color: "#fff", fontSize: 26, fontFamily: "'Playfair Display',serif", fontWeight: 700, marginTop: 2 }}>Jordan Reid</div>
        <div style={{ color: "#444", fontSize: 12, marginTop: 3 }}>📍 Toronto, ON · Community Lender</div>
      </div>

      {communityAlerts.length > 0 && (
        <div onClick={() => setTab("alerts")} style={{ background: "linear-gradient(135deg,#F9731610,#E05A5A0A)", border: "1px solid #F9731633", borderRadius: 14, padding: "14px 16px", marginBottom: 20, display: "flex", alignItems: "center", gap: 12, cursor: "pointer" }}>
          <div style={{ fontSize: 24 }}>🔔</div>
          <div style={{ flex: 1 }}>
            <div style={{ color: "#F97316", fontWeight: 700, fontSize: 14 }}>{communityAlerts.length} Community Alerts Near You</div>
            <div style={{ color: "#555", fontSize: 12, marginTop: 2 }}>Other lenders flagged defaulters in your area</div>
          </div>
          <div style={{ color: "#F97316", fontSize: 20 }}>›</div>
        </div>
      )}

      <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 12, marginBottom: 26 }}>
        {[["💰","Total Loaned",fmt(totalOut),"#C9A84C"],["✅","Total Repaid",fmt(totalRepaid),"#3DA85C"],["⏳","Outstanding",fmt(tota
