# BMET-84: Clinical Engineer Calculator
[![Live demo](https://img.shields.io/badge/live%20demo-open%20calculator-f7c820?style=for-the-badge&logo=netlify&logoColor=black)](https://biomedcal-calculator.netlify.app/)

A TI-84-style handheld calculator for biomedical equipment technicians (BMETs) and clinical engineers, built as a single static HTML file. No build step, no dependencies, no network calls.

<p align="center">
  <img width="300" alt="calculator" src="https://github.com/user-attachments/assets/13a25fa3-fad7-42cb-b8bf-f89706739044" />
</p>

<p align="center">
  <img width="260" alt="category-dialog" src="https://github.com/user-attachments/assets/64c8c5e5-dc67-421d-aaba-70fe1abc80ce" />
  &nbsp;&nbsp;
  <img width="260" alt="tool-dialog" src="https://github.com/user-attachments/assets/b1d6dff5-0fd3-49b2-aea4-e2bd1c2ce830" />
</p>

<p align="center">
  <img width="640" alt="field-guide" src="https://github.com/user-attachments/assets/580dd814-0a8f-42b2-ab14-091220b89ae1" />
</p>

## Features

A normal scientific calculator (sin, cos, tan, log, ln, sqrt, x^2, powers, parentheses, pi, ANS) plus tool menus opened with the yellow category keys:

| Key | Tools |
|-----|-------|
| ELEC | Ohm's law, power, leakage current (uA across 1k), defib energy (1/2 C V^2), battery runtime |
| FLOW | Infusion rate, drip rate (gtt/min), pump % error, time to infuse |
| PRESS | mmHg / kPa / cmH2O / psi / inHg conversions, F and C |
| VITAL | MAP, minute ventilation, I:E ratio, heart rate from R-R |
| ANES | O2 cylinder duration, vaporizer agent use, vent compliance, FiO2 from O2 + air, ideal body weight and tidal volume |
| SURG | ESU power (I^2 R or V^2 / R), ESU % output error, CO2 insufflation used |
| GAS | Cylinder contents, Boyle's law, liquid O2 to gas, ppm to %, leak-down rate |
| UNIT | Torque (N-m, in-lb, ft-lb), flow (L/min, mL/hr, CFM), length, weight |

Every tool has an explanation popup (what it does, the formula, which values to enter). A collapsible Field Guide panel summarizes each category.

## Use it

Open `index.html` in any browser. Your keyboard works too (digits, Enter, Backspace, Esc).

1. Press a category key (for example ANES).
2. Press the number of a tool.
3. Type each value and press ENTER.
4. CLEAR backs out; ANS recalls the last result.

## Add a tool

Tools live in the `M` object in the `<script>` block of `index.html`. Each is one line: name, list of input labels, formula.

```js
["Power: P = V x I",["V (V)","I (A)"],(v,i)=>"P = "+fmt(v*i)+" W"]
```

Add a matching entry to `DESC` (same name) for its popup text. Conversions with `" > "` in the name get an automatic popup.

## Host it on GitHub Pages

1. Push this repo to GitHub.
2. Settings > Pages > Deploy from a branch > `main` / root.
3. Your calculator will be live at `https://<your-username>.github.io/<repo-name>/`.

## Disclaimer

This is a reference tool for bench work. It is not a medical device and must not be used for patient care decisions. Always verify results against the manufacturer's service manual, your test equipment, and your facility's policies and limits (for example NFPA 99 and IEC 60601-1). Some figures are rules of thumb (vaporizer agent use is 3 x FGF x %).

## License

MIT. See [LICENSE](LICENSE).

