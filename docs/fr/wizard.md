# Trouver ma borne

Réponds à quelques questions et on t'indique les pages utiles pour ta borne.

<div class="rc-wizard" markdown="0">
  <p><label for="rc-maker"><strong>1. Quel constructeur ?</strong></label><br><select id="rc-maker"></select></p>
  <p><label for="rc-cab"><strong>2. Quelle borne ?</strong></label><br><select id="rc-cab" disabled></select></p>
  <p><label for="rc-scr"><strong>3. Quel type d'écran ?</strong></label><br><select id="rc-scr"></select><br><small id="rc-hint"></small></p>
  <p><strong>4. Dans quel état est-elle ?</strong><br><span id="rc-st"></span></p>
  <p><button id="rc-go" class="md-button md-button--primary" type="button">Voir mes pages</button></p>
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
  var T = {"pick": "Choisis…", "missing": "Réponds à toutes les questions.", "res": "Tes pages", "other": "Autre constructeur / je ne sais pas", "pickmaker": "Choisis d'abord le constructeur", "unknowncab": "Je ne la trouve pas dans la liste", "scr": {"crt-original": "CRT d'origine", "crt-other": "Autre CRT", "lcd": "Écran LCD"}, "hint24": "Sur cette borne, le CRT d'origine est en 24 kHz (moyenne résolution).", "st": {"original": "D'origine", "modified": "Déjà bricolée"}, "lab": {"cab": "Ta borne", "scr": "Ton écran", "st": "Ton point de départ", "ffb": "Retour de force"}, "ffbt": "Si ton volant a du retour de force", "s24": "CRT d'origine 24 kHz", "sid": "Identifier la fréquence de ton CRT", "warn": "Attention : ne branche jamais un PC directement sur un CRT 15 ou 24 kHz sans l'avoir configuré, tu risques d'abîmer l'écran.", "makers": {"sega": {"name": "Sega", "groups": [{"id": "model-1", "name": "Model 1", "orig": "24k", "games": ["Virtua Racing"]}, {"id": "model-2", "name": "Model 2", "orig": "24k", "games": ["Daytona USA", "Sega Rally Championship", "Indy 500", "Sega Touring Car Championship", "Manx TT Superbike", "Motor Raid"]}, {"id": "model-3", "name": "Model 3", "orig": "24k", "games": ["Scud Race", "Daytona USA 2", "Sega Rally 2", "Le Mans 24", "Harley-Davidson & L.A. Riders", "Emergency Call Ambulance"]}, {"id": "naomi", "name": "Naomi / Naomi 2", "orig": null, "games": ["Crazy Taxi", "F355 Challenge", "18 Wheeler", "Initial D Arcade Stage (1 à 3)", "Club Kart"]}, {"id": "chihiro", "name": "Chihiro", "orig": null, "games": ["OutRun 2", "OutRun 2 SP"]}, {"id": "lindbergh", "name": "Lindbergh / Europa-R", "orig": null, "games": ["OutRun 2 SP SDX", "Initial D Arcade Stage 4", "Initial D Arcade Stage 5", "Sega Race TV", "Sega Rally 3"]}, {"id": "recent", "name": "Systèmes récents (RingEdge, Nu, ALLS)", "orig": null, "games": ["Initial D Arcade Stage 6 AA", "Initial D Arcade Stage 7 AAX", "Initial D Arcade Stage 8 Infinity", "Sonic & Sega All-Stars Racing Arcade", "Daytona Championship USA", "Initial D Arcade Stage Zero", "Initial D The Arcade"]}]}, "namco": {"name": "Namco", "groups": [{"id": "classic", "name": "Années 80", "orig": null, "games": ["Pole Position", "Pole Position II", "Final Lap"]}, {"id": "system-22", "name": "System 22 / Super System 22", "orig": null, "games": ["Ridge Racer", "Ridge Racer 2", "Ace Driver", "Rave Racer", "Dirt Dash"]}, {"id": "wmmt", "name": "Wangan Midnight Maximum Tune", "orig": null, "games": ["Wangan Midnight Maximum Tune (1 et 2)", "Wangan Midnight Maximum Tune 3 / 3DX", "Wangan Midnight Maximum Tune 4 et suivants"]}, {"id": "mario-kart", "name": "Mario Kart Arcade GP", "orig": null, "games": ["Mario Kart Arcade GP", "Mario Kart Arcade GP 2", "Mario Kart Arcade GP DX", "Mario Kart Arcade GP VR"]}]}, "raw-thrills": {"name": "Raw Thrills", "groups": [{"id": "fast-furious", "name": "Fast & Furious", "orig": null, "games": ["The Fast and the Furious", "Fast & Furious Drift", "Fast & Furious SuperBikes", "Fast & Furious Arcade"]}, {"id": "others", "name": "Autres jeux de course", "orig": null, "games": ["H2Overdrive", "Nicktoons Nitro", "Dirty Drivin'", "Batman", "Cruis'n Blast"]}]}}};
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
      gr.games.forEach(function (name, i) { var o = el("option", name); o.value = gr.id + "|" + i; og.appendChild(o); });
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
  function updateHint() {
    var gr = group();
    hint.textContent = (gr && gr.orig === "24k") ? T.hint24 : "";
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
    if (s !== "lcd") out.appendChild(el("p", T.warn)).className = "rc-note";
    var ul = el("ul");
    if (mk === "other") item(ul, T.lab.cab, T.other, "../cabinets/other/");
    else if (!gr) item(ul, T.lab.cab, T.makers[mk].name, "../cabinets/" + mk + "/");
    else item(ul, T.lab.cab, gr.games[+c.split("|")[1]] + " (" + T.makers[mk].name + " " + gr.name + ")", "../cabinets/" + mk + "/#" + gr.id);
    if (s === "lcd") item(ul, T.lab.scr, T.scr.lcd, "../screens/lcd/");
    else if (s === "crt-original" && gr && gr.orig === "24k") item(ul, T.lab.scr, T.s24, "../screens/crt-24khz/");
    else item(ul, T.lab.scr, T.sid, "../screens/");
    item(ul, T.lab.st, T.st[t], "../conversion/" + t + "/");
    item(ul, T.lab.ffb, T.ffbt, "../conversion/force-feedback/");
    out.appendChild(ul);
  }
  maker.addEventListener("change", fillCabs);
  cab.addEventListener("change", updateHint);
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
