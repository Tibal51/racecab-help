# Find my cabinet

Answer three questions and we'll point you to the pages for your cabinet.

<div class="rc-wizard" markdown="0">
  <p><label for="rc-cab"><strong>1. Which cabinet do you have?</strong></label><br><select id="rc-cab"></select></p>
  <p><label for="rc-scr"><strong>2. What type of screen?</strong></label><br><select id="rc-scr"></select></p>
  <p><strong>3. What state is it in?</strong><br><span id="rc-st"></span></p>
  <p><button id="rc-go" class="md-button md-button--primary" type="button">Show my pages</button></p>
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
  var T = {"pick": "Choose…", "missing": "Please answer all three questions.", "res": "Your pages", "warn": "Warning: never connect a PC directly to a 15 or 24 kHz screen without setting it up first, you could damage it.", "mism": "This screen type isn't the original one for this cabinet: it was probably replaced.", "cab": {"sega-model-2-3": "Sega Model 2 / Model 3 (Daytona USA, Sega Rally, Scud Race…)", "sega-naomi-chihiro": "Sega Naomi / Chihiro (Crazy Taxi, F355, Initial D 1-3, OutRun 2…)", "sega-lindbergh-ringedge": "Sega Lindbergh / RingEdge (OutRun 2 SP SDX, Initial D 4+…)", "namco": "Namco (Ridge Racer, Wangan Midnight…)", "midway-atari": "Midway / Atari (Cruis'n, San Francisco Rush, Hydro Thunder…)", "other": "Other / not sure"}, "scr": {"crt-15khz": "Low resolution CRT (15 kHz)", "crt-24khz": "Medium resolution CRT (24 kHz)", "crt-31khz": "High resolution CRT (31 kHz)", "lcd": "Flat panel (LCD)", "unknown": "Not sure"}, "st": {"original": "Original", "modified": "Already modified"}, "lab": {"cab": "Your cabinet", "scr": "Your screen", "st": "Your starting point", "ffb": "Force feedback", "ffbt": "If your wheel has force feedback", "screens": "Identify your screen"}};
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
