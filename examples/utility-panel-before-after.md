# Example: Utility / Settings Panel (Before ❌ vs. After ✅)

Notice how **both versions keep the exact same React state and control logic**, but the **After** version strips every AI tell and feels like a real pre-AI handcrafted tool.

---

## ❌ Before (AI Slop)

```tsx
// Helper component for the main settings panel
export function SettingsPanel({ autoSync, setAutoSync, cacheMb, setCacheMb }) {
  // Render the futuristic glassmorphic card container
  return (
    <div className="min-h-screen bg-slate-950 flex items-center justify-center p-6">
      <div className="w-full max-w-md rounded-2xl bg-slate-900/70 backdrop-blur-xl border border-purple-500/30 p-6 shadow-2xl shadow-purple-500/20">
        {/* Header section with gradient text */}
        <div className="flex items-center gap-2 mb-6">
          <span className="text-xl">⚡</span>
          <h2 className="text-xl font-bold bg-gradient-to-r from-indigo-400 to-purple-400 bg-clip-text text-transparent">
            Next-Gen Control Suite
          </h2>
        </div>

        <p className="text-slate-400 text-sm mb-6">
          Elevate your experience with seamless, AI-powered workspace controls! ✨
        </p>

        {/* Feature card */}
        <div className="rounded-xl bg-slate-800/60 border border-slate-700 p-4 mb-4 flex items-center justify-between">
          <div>
            <div className="text-white font-medium">🚀 Smart Auto-Sync</div>
            <div className="text-xs text-slate-400">Unlock effortless reliability</div>
          </div>
          <button
            onClick={() => setAutoSync(!autoSync)}
            className="px-4 py-1.5 rounded-full bg-gradient-to-r from-indigo-500 to-purple-600 text-white text-sm transition-all duration-300"
          >
            {autoSync ? "Active" : "Inactive"}
          </button>
        </div>

        <div className="rounded-xl bg-slate-800/60 border border-slate-700 p-4">
          <div className="flex justify-between text-sm text-slate-300 mb-2">
            <span>💾 Cache Limit</span>
            <span>{cacheMb} MB</span>
          </div>
          <input type="range" min={128} max={2048} step={128} value={cacheMb} onChange={(e) => setCacheMb(Number(e.target.value))} className="w-full accent-purple-500" />
        </div>
      </div>
    </div>
  );
}
```

---

## ✅ After (`raw-utility` Human-Crafted)

```tsx
export function SettingsPanel({ autoSync, setAutoSync, cacheMb, setCacheMb }) {
  return (
    <div className="min-h-screen bg-[#0a0b0d] text-[#e8eaed] flex items-center justify-center p-6 font-sans">
      <div className="w-full max-w-sm bg-[#121417] border border-[#2b3038] rounded-[2px]">
        <div className="px-3.5 py-2.5 border-b border-[#2b3038] flex items-center justify-between bg-[#16191d]">
          <span className="text-xs font-mono uppercase tracking-wider text-[#e8eaed]">
            SYS // CONFIG
          </span>
          <span className="text-[11px] font-mono text-[#8b929e]">v2.4.1</span>
        </div>

        <div className="divide-y divide-[#2b3038]">
          <div className="px-3.5 py-3 flex items-center justify-between hover:bg-[#191c21] transition-colors duration-100">
            <div>
              <div className="text-sm font-medium text-[#e8eaed]">Auto-Sync</div>
              <div className="text-xs text-[#8b929e]">Shortcut: Ctrl+S</div>
            </div>
            <button
              onClick={() => setAutoSync(!autoSync)}
              className={`px-2.5 py-1 text-xs font-mono border rounded-[2px] active:translate-y-[1px] transition-colors duration-100 ${
                autoSync
                  ? "bg-[#e11d48]/15 border-[#e11d48] text-[#fda4af]"
                  : "bg-[#191c21] border-[#2b3038] text-[#8b929e]"
              }`}
            >
              {autoSync ? "ON" : "OFF"}
            </button>
          </div>

          <div className="px-3.5 py-3">
            <div className="flex justify-between text-xs mb-2">
              <span className="text-[#e8eaed]">Cache Limit</span>
              <span className="font-mono tabular-nums text-[#e11d48]">{cacheMb} MB</span>
            </div>
            <input
              type="range"
              min={128}
              max={2048}
              step={128}
              value={cacheMb}
              onChange={(e) => setCacheMb(Number(e.target.value))}
              className="w-full h-1 bg-[#2b3038] appearance-none cursor-pointer accent-[#e11d48]"
            />
          </div>
        </div>
      </div>
    </div>
  );
}
```
