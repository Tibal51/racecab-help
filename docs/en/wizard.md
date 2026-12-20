# Find my cabinet

Answer a few questions and we'll point you to the pages for your cabinet.

<div class="rc-wizard" markdown="0">
  <p><label for="rc-maker"><strong>1. Which manufacturer?</strong></label><br><select id="rc-maker"></select></p>
  <p><label for="rc-cab"><strong>2. Which cabinet?</strong></label><br><select id="rc-cab" disabled></select></p>
  <p><label for="rc-scr"><strong>3. What type of screen?</strong></label><br><select id="rc-scr"></select><br><small id="rc-hint"></small></p>
  <p><strong>4. What state is it in?</strong><br><span id="rc-st"></span></p>
  <p><button id="rc-go" class="md-button md-button--primary" type="button">Show my pages</button></p>
  <div id="rc-out" aria-live="polite"></div>
</div>

<style>
.rc-wizard select { width:100%; max-width:36rem; padding:.4rem; margin-top:.3rem; font:inherit; color:inherit; background:var(--md-default-bg-color); border:1px solid var(--md-default-fg-color--lighter); border-radius:.2rem; }
.rc-wizard select:disabled { opacity:.5; }
.rc-wizard #rc-hint { display:inline-block; margin-top:.3rem; opacity:.8; }
.rc-wizard #rc-st label { margin-right:1.2rem; cursor:pointer; }
.rc-wizard #rc-out ul { list-style:none; padding:0; margin:0; }
.rc-wizard #rc-out li { margin:.4rem 0; padding:.6rem .8rem; border-left:.2rem solid var(--md-primary-fg-color); background:var(--md-code-bg-color); }
.rc-wizard #rc-out li span { display:block; font-size:.75em; opacity:.7; }
.rc-wizard .rc-note { margin:.6rem 0; padding:.6rem .8rem; border-left:.2rem solid #ff9100; background:rgba(255,145,0,.1); }
</style>

<script>
(function () {
  var T = {"pick": "Choose…", "missing": "Please answer every question.", "res": "Your pages", "other": "Other manufacturer / not sure", "pickmaker": "Choose the manufacturer first", "unknowncab": "I can't find it in the list", "scr": {"crt-original": "Original CRT", "crt-other": "Other CRT", "lcd": "LCD screen"}, "orig": {"15k": "Original CRT (15 kHz)", "24k": "Original CRT (24 kHz)", "31k": "Original CRT (31 kHz)", "lcd": "Original screen (LCD)"}, "hint": "This cabinet's original screen: ", "st": {"original": "Original", "modified": "Already modified"}, "lab": {"ma": "Recommended Mega Adapter", "cab": "Your cabinet", "scr": "Your screen", "st": "Your starting point", "ffb": "Force feedback"}, "ffbt": "If your wheel has force feedback", "sid": "Identify your CRT's frequency", "warn": "Warning: never connect a PC directly to a 15 or 24 kHz CRT without setting it up first, you could damage it.", "makers": {"sega": {"name": "Sega", "groups": [{"id": "model-1", "name": "Model 1", "orig": "24k", "games": [["Virtua Racing", "M1"]]}, {"id": "model-2", "name": "Model 2", "orig": "24k", "games": [["Daytona USA", "M2"], ["Sega Rally Championship", "M2A"], ["Manx TT Superbike", "M2A"], ["Motor Raid", "M2A"], ["Indy 500", "M2B.C"], ["Sega Touring Car Championship", "M2B.C"], ["Over Rev", "M2B.C"]]}, {"id": "model-3", "name": "Model 3", "orig": "24k", "games": [["Scud Race / Sega Super GT", "M3"], ["Daytona USA 2", "M3"], ["Sega Rally 2", "M3"], ["Le Mans 24", "M3"], ["Dirt Devils", "M3"], ["Emergency Call Ambulance", "M3"], ["Harley-Davidson & L.A. Riders", "M3"]]}, {"id": "naomi", "name": "Naomi / Naomi 2 / Hikaru", "orig": "31k", "games": [["F355 Challenge (1 and 2)", "F355"], ["18 Wheeler", "F355"], ["NASCAR Arcade", "F355"], ["Crazy Taxi", "JVS"], ["Initial D Arcade Stage (1 to 3)", "JVS"], ["Star Wars Racer Arcade", "JVS"], ["Club Kart", null]]}, {"id": "chihiro", "name": "Chihiro", "orig": "31k", "games": [["OutRun 2", "JVS"], ["OutRun 2 SP", "JVS"]]}, {"id": "lindbergh", "name": "Lindbergh / Europa-R", "orig": "lcd", "games": [["OutRun 2 SP SDX", "JVS"], ["Initial D Arcade Stage 4", "JVS"], ["Initial D Arcade Stage 5", "JVS"], ["Sega Race TV", "JVS"], ["R-Tuned", "JVS"], ["Hummer", "JVS"], ["Sega Rally 3 (Europa-R)", null]]}, {"id": "recent", "name": "Recent systems (RingEdge, RingWide, Nu, ALLS)", "orig": "lcd", "games": [["Initial D Arcade Stage 6 AA", null], ["Initial D Arcade Stage 7 AAX", null], ["Initial D Arcade Stage 8 Infinity", null], ["Sonic & Sega All-Stars Racing Arcade", null], ["Sega Racing Classic", null], ["Daytona Championship USA", null], ["Initial D Arcade Stage Zero", null], ["Initial D The Arcade", null]]}]}, "namco": {"name": "Namco", "groups": [{"id": "classic", "name": "1980s", "orig": "15k", "games": [["Pole Position", null], ["Pole Position II", null], ["Final Lap", null]]}, {"id": "system-22", "name": "System 22 / Super System 22", "orig": "15k", "games": [["Ridge Racer", null], ["Ridge Racer 2", null], ["Ace Driver", null], ["Rave Racer", null], ["Dirt Dash", null]]}, {"id": "wmmt", "name": "Wangan Midnight Maximum Tune", "orig": null, "games": [["Wangan Midnight Maximum Tune (1 and 2)", null], ["Wangan Midnight Maximum Tune 3 / 3DX", null], ["Wangan Midnight Maximum Tune 4", null], ["Wangan Midnight Maximum Tune 5 / 5 DX+", null], ["Wangan Midnight Maximum Tune 6", null]]}, {"id": "mario-kart", "name": "Mario Kart Arcade GP", "orig": null, "games": [["Mario Kart Arcade GP", null], ["Mario Kart Arcade GP 2", null], ["Mario Kart Arcade GP DX", null], ["Mario Kart Arcade GP VR", null]]}]}, "raw-thrills": {"name": "Raw Thrills", "groups": [{"id": "fast-furious", "name": "Fast & Furious", "orig": "31k", "games": [["The Fast and the Furious", null], ["The Fast and the Furious Drift", null], ["The Fast and the Furious Super Bikes", null], ["The Fast and the Furious Super Bikes 2", null], ["The Fast and the Furious SuperCars", null], ["Fast & Furious Arcade", null]]}, {"id": "others", "name": "Other racing games", "orig": "lcd", "games": [["H2Overdrive", null], ["Nicktoons Nitro", null], ["Dirty Drivin'", null], ["Cars", null], ["Batman", null], ["Winter X Games SnoCross", null], ["Cruis'n Blast", null]]}]}}};
  var KEY = "racecab-wizard-v2";
  function el(tag, text) { var e = document.createElement(tag); if (text) e.textContent = text; return e; }
  function opt(sel, value, text) { var o = el("option", text); o.value = value; sel.appendChild(o); return o; }
  var maker = document.getElementById("rc-maker"), cab = document.getElementById("rc-cab"), scr = document.getElementById("rc-scr");
  var hint = document.getElementById("rc-hint"), st = document.getElementById("rc-st"), out = document.getElementById("rc-out");
  opt(maker, "", T.pick);
  Object.keys(T.makers).forEach(function (k) { opt(maker, k, T.makers[k].name); });
  opt(maker, "other", T.other);
  opt(scr, "", T.pick);
  Object.keys(T.scr).forEach(function (k) { opt(scr, k, T.scr[k]); });
  Object.keys(T.st).forEach(function (k) {
    var l = el("label"), r = el("input"); r.type = "radio"; r.name = "rc-st"; r.value = k;
    l.appendChild(r); l.appendChild(document.createTextNode(" " + T.st[k])); st.appendChild(l);
  });
  // cabinet value = "<group id>|<game index>" or "unknown"
  function fillCabs() {
    cab.textContent = "";
    var m = T.makers[maker.value];
    if (!m) { opt(cab, "", maker.value === "other" ? "—" : T.pickmaker); cab.disabled = true; updateHint(); return; }
    cab.disabled = false; opt(cab, "", T.pick);
    m.groups.forEach(function (gr) {
      var og = el("optgroup"); og.label = gr.name;
      gr.games.forEach(function (gm, i) { var o = el("option", gm[0]); o.value = gr.id + "|" + i; og.appendChild(o); });
      cab.appendChild(og);
    });
    opt(cab, "unknown", T.unknowncab);
    updateHint();
  }
  function group() {
    var m = T.makers[maker.value]; if (!m || !cab.value || cab.value === "unknown") return null;
    var id = cab.value.split("|")[0];
    return m.groups.filter(function (g) { return g.id === id; })[0] || null;
  }
  var origOpt = scr.querySelector('option[value="crt-original"]');
  function updateHint() {
    var gr = group(), o = gr && gr.orig;
    origOpt.textContent = o ? T.orig[o] : T.scr["crt-original"];
    hint.textContent = o ? T.hint + T.orig[o].replace(/^[^(]*\(|\)$/g, "") : "";
  }
  function onCab() {
    var gr = group();
    if (gr && gr.orig && !scr.value) scr.value = "crt-original";
    updateHint();
  }
  function state() { var r = st.querySelector("input:checked"); return r ? r.value : ""; }
  function item(list, label, text, href) {
    var li = el("li"), a = el("a", text); a.href = href;
    li.appendChild(el("span", label)); li.appendChild(a); list.appendChild(li);
  }
  function show() {
    out.textContent = "";
    var mk = maker.value, c = cab.value, s = scr.value, t = state();
    if (!mk || (mk !== "other" && !c) || !s || !t) { out.appendChild(el("p", T.missing)); return; }
    try { localStorage.setItem(KEY, JSON.stringify({m: mk, c: c, s: s, t: t})); } catch (e) {}
    var gr = group();
    out.appendChild(el("h2", T.res));
    if (s !== "lcd" && !(s === "crt-original" && gr && (gr.orig === "lcd" || gr.orig === "31k"))) out.appendChild(el("p", T.warn)).className = "rc-note";
    var ul = el("ul");
    if (mk === "other") item(ul, T.lab.cab, T.other, "../cabinets/other/");
    else if (!gr) item(ul, T.lab.cab, T.makers[mk].name, "../cabinets/" + mk + "/");
    else {
      var gm = gr.games[+c.split("|")[1]];
      item(ul, T.lab.cab, gm[0] + " (" + T.makers[mk].name + " " + gr.name + ")", "../cabinets/" + mk + "/#" + gr.id);
      if (gm[1]) item(ul, T.lab.ma, "Mega Adapter " + gm[1], "../conversion/mega-adapters/");
    }
    if (s === "lcd") item(ul, T.lab.scr, T.scr.lcd, "../screens/lcd/");
    else if (s === "crt-original" && gr && gr.orig === "lcd") item(ul, T.lab.scr, T.orig.lcd, "../screens/lcd/");
    else if (s === "crt-original" && gr && gr.orig) item(ul, T.lab.scr, T.orig[gr.orig], "../screens/crt-" + gr.orig.replace("k", "khz") + "/");
    else item(ul, T.lab.scr, T.sid, "../screens/");
    item(ul, T.lab.st, T.st[t], "../conversion/" + t + "/");
    item(ul, T.lab.ffb, T.ffbt, "../conversion/force-feedback/");
    out.appendChild(ul);
  }
  maker.addEventListener("change", fillCabs);
  cab.addEventListener("change", onCab);
  document.getElementById("rc-go").addEventListener("click", show);
  fillCabs();
  try {
    var saved = JSON.parse(localStorage.getItem(KEY) || "null");
    if (saved) {
      maker.value = saved.m; fillCabs(); cab.value = saved.c; scr.value = saved.s; updateHint();
      var r = st.querySelector('input[value="' + saved.t + '"]'); if (r) r.checked = true;
      if (maker.value && scr.value && r) show();
    }
  } catch (e) {}
})();
</script>
