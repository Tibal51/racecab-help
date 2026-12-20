# Trouver ma borne

Réponds à trois questions et on t'indique les pages utiles pour ta borne.

<div class="rc-wizard" markdown="0">
  <p><label for="rc-cab"><strong>1. Quelle est ta borne ?</strong></label><br><select id="rc-cab"></select></p>
  <p><label for="rc-scr"><strong>2. Quel type d'écran ?</strong></label><br><select id="rc-scr"></select></p>
  <p><strong>3. Dans quel état est-elle ?</strong><br><span id="rc-st"></span></p>
  <p><button id="rc-go" class="md-button md-button--primary" type="button">Voir mes pages</button></p>
  <div id="rc-out" aria-live="polite"></div>
</div>

<style>
.rc-wizard select { width:100%; max-width:36rem; padding:.4rem; margin-top:.3rem; font:inherit; color:inherit; background:var(--md-default-bg-color); border:1px solid var(--md-default-fg-color--lighter); border-radius:.2rem; }
.rc-wizard #rc-st label { margin-right:1.2rem; cursor:pointer; }
.rc-wizard #rc-out ul { list-style:none; padding:0; margin:0; }
.rc-wizard #rc-out li { margin:.4rem 0; padding:.6rem .8rem; border-left:.2rem solid var(--md-primary-fg-color); background:var(--md-code-bg-color); }
.rc-wizard #rc-out li span { display:block; font-size:.75em; opacity:.7; }
.rc-wizard .rc-note { margin:.6rem 0; padding:.6rem .8rem; border-left:.2rem solid #ff9100; background:rgba(255,145,0,.1); }
</style>

<script>
(function () {
  var T = {"pick": "Choisis…", "missing": "Réponds aux trois questions.", "res": "Tes pages", "warn": "Attention : ne branche jamais un PC directement sur un écran 15 ou 24 kHz sans l'avoir configuré, tu risques d'abîmer l'écran.", "mism": "Ce type d'écran n'est pas celui d'origine pour cette borne : il a sans doute été remplacé.", "cab": {"sega-model-2-3": "Sega Model 2 / Model 3 (Daytona USA, Sega Rally, Scud Race…)", "sega-naomi-chihiro": "Sega Naomi / Chihiro (Crazy Taxi, F355, Initial D 1-3, OutRun 2…)", "sega-lindbergh-ringedge": "Sega Lindbergh / RingEdge (OutRun 2 SP SDX, Initial D 4+…)", "namco": "Namco (Ridge Racer, Wangan Midnight…)", "midway-atari": "Midway / Atari (Cruis'n, San Francisco Rush, Hydro Thunder…)", "other": "Autre / je ne sais pas"}, "scr": {"crt-15khz": "CRT basse résolution (15 kHz)", "crt-24khz": "CRT moyenne résolution (24 kHz)", "crt-31khz": "CRT haute résolution (31 kHz)", "lcd": "Écran plat (LCD)", "unknown": "Je ne sais pas"}, "st": {"original": "D'origine", "modified": "Déjà bricolée"}, "lab": {"cab": "Ta borne", "scr": "Ton écran", "st": "Ton point de départ", "ffb": "Retour de force", "ffbt": "Si ton volant a du retour de force", "screens": "Identifier ton écran"}};
  var ORIG = {"sega-model-2-3": ["crt-24khz"], "sega-naomi-chihiro": ["crt-31khz", "crt-15khz"]};
  var KEY = "racecab-wizard";
  function el(tag, text) { var e = document.createElement(tag); if (text) e.textContent = text; return e; }
  function fill(sel, opts) {
    var o = el("option", T.pick); o.value = ""; sel.appendChild(o);
    Object.keys(opts).forEach(function (k) { var x = el("option", opts[k]); x.value = k; sel.appendChild(x); });
  }
  var cab = document.getElementById("rc-cab"), scr = document.getElementById("rc-scr");
  var st = document.getElementById("rc-st"), out = document.getElementById("rc-out");
  fill(cab, T.cab); fill(scr, T.scr);
  Object.keys(T.st).forEach(function (k) {
    var l = el("label"), r = el("input"); r.type = "radio"; r.name = "rc-st"; r.value = k;
    l.appendChild(r); l.appendChild(document.createTextNode(" " + T.st[k])); st.appendChild(l);
  });
  function state() { var r = st.querySelector("input:checked"); return r ? r.value : ""; }
  function item(list, label, text, href) {
    var li = el("li"), a = el("a", text); a.href = href;
    li.appendChild(el("span", label)); li.appendChild(a); list.appendChild(li);
  }
  function show() {
    out.textContent = "";
    var c = cab.value, s = scr.value, t = state();
    if (!c || !s || !t) { out.appendChild(el("p", T.missing)); return; }
    try { localStorage.setItem(KEY, JSON.stringify({c: c, s: s, t: t})); } catch (e) {}
    out.appendChild(el("h2", T.res));
    if (s === "crt-15khz" || s === "crt-24khz") out.appendChild(el("p", T.warn)).className = "rc-note";
    if (ORIG[c] && s.indexOf("crt-") === 0 && ORIG[c].indexOf(s) < 0) out.appendChild(el("p", T.mism)).className = "rc-note";
    var ul = el("ul");
    item(ul, T.lab.cab, T.cab[c], "../cabinets/" + c + "/");
    if (s === "unknown") item(ul, T.lab.scr, T.lab.screens, "../screens/");
    else item(ul, T.lab.scr, T.scr[s], "../screens/" + s + "/");
    item(ul, T.lab.st, T.st[t], "../conversion/" + t + "/");
    item(ul, T.lab.ffb, T.lab.ffbt, "../conversion/force-feedback/");
    out.appendChild(ul);
  }
  document.getElementById("rc-go").addEventListener("click", show);
  try {
    var saved = JSON.parse(localStorage.getItem(KEY) || "null");
    if (saved) {
      cab.value = saved.c; scr.value = saved.s;
      var r = st.querySelector('input[value="' + saved.t + '"]'); if (r) r.checked = true;
      if (cab.value && scr.value && r) show();
    }
  } catch (e) {}
})();
</script>
