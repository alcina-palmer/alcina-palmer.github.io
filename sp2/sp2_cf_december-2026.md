---
title: December 2026
parent: SP2 status
grand_parent: SP2
nav_order: 202612
---

## Housekeeping December 2026
Settings: sample flow rate (120 vccm), chamber pressure (outdoor pressure as a unit of mb), chamber temperature (sample temperature as unit of °C), and laser power (full power as 5V).

<div style="max-width: 900px;">
  <div style="display: flex; align-items: center; gap: 10px;">
    <button id="prev">◁</button>
    <input type="range" id="slider" min="0" value="0" style="flex: 1; accent-color: #7d63ed;">
    <button id="next">▷</button>
    <strong id="label" style="min-width: 100px; text-align: right;"></strong>
  </div>
  <img id="plot" src="" alt="SP2 config plot" style="width: 100%; margin-top: 10px;">
</div>
<script>
const dates = [
"20261201", "20261202", "20261203", "20261204", "20261205", "20261207", 
"20261208", "20261209", "20261210", "20261215", "20261216", "20261217", 
"20261218", "20261219", "20261220", "20261221"
];
const slider = document.getElementById("slider");
const img = document.getElementById("plot");
const label = document.getElementById("label");
slider.max = dates.length - 1;
slider.value = dates.length - 1;
function show(i) {
  i = Math.max(0, Math.min(dates.length - 1, i));
  const d = dates[i];
  slider.value = i;
  img.src = "../plots/sp2config/sp2_config_" + d + ".png";
  img.alt = "sp2 " + d;
  label.textContent = d.slice(0,4) + "-" + d.slice(4,6) + "-" + d.slice(6,8);
}
slider.addEventListener("input", () => show(+slider.value));
document.getElementById("prev").onclick = () => show(+slider.value - 1);
document.getElementById("next").onclick = () => show(+slider.value + 1);
show(dates.length - 1);
</script>

<div style="display: flex; align-items: center; gap: 20px;">
  <img src="../plots/NSF_Official_logo.png" alt="nsf logo" width="150">
  <p>This research is supported by the National Science Foundation OPP Award 2130203.</p>
</div>