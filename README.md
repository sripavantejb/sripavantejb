<svg xmlns="http://www.w3.org/2000/svg" width="880" height="420" viewBox="0 0 880 420">
  <defs>
    <rect id="e" width="13" height="13" rx="3" fill="#121826"/>
    <rect id="n" width="13" height="13" rx="3" fill="#1e2638"/>
    <rect id="g1" width="13" height="13" rx="3" fill="#0e4429"/>
    <rect id="g2" width="13" height="13" rx="3" fill="#006d32"/>
    <rect id="g3" width="13" height="13" rx="3" fill="#26a641"/>
    <rect id="g4" width="13" height="13" rx="3" fill="#39d353"/>
    <pattern id="grid" x="32" y="78" width="16" height="16" patternUnits="userSpaceOnUse">
      <use href="#e"/>
    </pattern>
    <linearGradient id="bg" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0" stop-color="#0a0f1a"/>
      <stop offset="1" stop-color="#05070d"/>
    </linearGradient>
    <linearGradient id="hull" x1="0" x2="1">
      <stop offset="0" stop-color="#7c3aed"/>
      <stop offset="1" stop-color="#c026d3"/>
    </linearGradient>
    <radialGradient id="glow">
      <stop offset="0" stop-color="#22d3ee" stop-opacity="0.35"/>
      <stop offset="1" stop-color="#22d3ee" stop-opacity="0"/>
    </radialGradient>
    <style>
      .mono{font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace}
      .sans{font-family:Inter,-apple-system,"Segoe UI",Helvetica,Arial,sans-serif}
      .lbl{font-size:11px;fill:#8b949e;letter-spacing:2px}
      .val{font-size:24px;font-weight:800;fill:#ffffff}
      .box{fill:#0b111c;stroke:#1f2937}
      .pt{font-size:13px;fill:#e6edf3}
    </style>
  </defs>

  <rect width="880" height="420" rx="18" fill="url(#bg)"/>
  <rect x="0.5" y="0.5" width="879" height="419" rx="18" fill="none" stroke="#1f2937"/>

  <text x="32" y="44" class="mono" font-size="13" fill="#22d3ee" letter-spacing="3">SIGNAL RUN · @SRIPAVANTEJB</text>
  <text x="848" y="44" class="mono" font-size="13" fill="#facc15" letter-spacing="1" text-anchor="end">HI-SCORE 2,749
    <animate attributeName="opacity" values="1;0.5;1" dur="2s" repeatCount="indefinite"/>
  </text>

  <!-- contribution grid -->
  <rect x="32" y="78" width="832" height="112" fill="url(#grid)"/>
  <g>
    <use href="#n" x="48" y="94"/><use href="#n" x="64" y="94"/><use href="#n" x="80" y="78"/><use href="#n" x="96" y="110"/>
    <use href="#n" x="144" y="142"/><use href="#n" x="160" y="158"/><use href="#n" x="208" y="78"/><use href="#n" x="224" y="174"/>
    <use href="#n" x="240" y="126"/><use href="#n" x="272" y="94"/><use href="#n" x="352" y="110"/><use href="#n" x="384" y="158"/>
    <use href="#n" x="400" y="78"/><use href="#n" x="448" y="174"/><use href="#n" x="480" y="94"/><use href="#n" x="528" y="142"/>
    <use href="#n" x="544" y="78"/><use href="#n" x="576" y="110"/><use href="#n" x="592" y="126"/><use href="#n" x="624" y="158"/>
    <use href="#n" x="656" y="94"/><use href="#n" x="704" y="174"/><use href="#n" x="720" y="126"/><use href="#n" x="736" y="78"/>
    <use href="#n" x="768" y="142"/><use href="#n" x="800" y="110"/><use href="#n" x="832" y="94"/><use href="#n" x="848" y="158"/>

    <use href="#g1" x="64" y="158"/><use href="#g1" x="96" y="174"/><use href="#g1" x="128" y="94"/><use href="#g1" x="192" y="174"/>
    <use href="#g1" x="288" y="142"/><use href="#g1" x="368" y="78"/><use href="#g1" x="464" y="110"/><use href="#g1" x="560" y="174"/>
    <use href="#g1" x="640" y="78"/><use href="#g1" x="672" y="142"/><use href="#g1" x="752" y="94"/><use href="#g1" x="816" y="174"/>
    <use href="#g2" x="176" y="94"/><use href="#g2" x="336" y="94"/><use href="#g2" x="496" y="158"/><use href="#g2" x="608" y="94"/>
    <use href="#g2" x="688" y="110"/><use href="#g2" x="848" y="78"/>
    <use href="#g3" x="144" y="78"/><use href="#g3" x="416" y="142"/><use href="#g3" x="624" y="94"/>

    <!-- streak tower -->
    <use href="#g2" x="304" y="94"/><use href="#g3" x="304" y="110"/><use href="#g2" x="304" y="142"/><use href="#g2" x="304" y="174"/>
    <use href="#g4" x="320" y="78"/><use href="#g3" x="320" y="94"/><use href="#g3" x="320" y="110"/>
    <use href="#g3" x="320" y="142"/><use href="#g4" x="320" y="158"/><use href="#g3" x="320" y="174"/>
  </g>

  <!-- busy days on the flight path: flash, burst, eaten -->
  <g>
    <rect x="112" y="126" width="13" height="13" rx="3" fill="#26a641">
      <animate attributeName="fill" values="#26a641;#26a641;#facc15;#facc15" keyTimes="0;0.158;0.164;1" dur="12s" repeatCount="indefinite"/>
      <animate attributeName="opacity" values="1;1;0;0" keyTimes="0;0.164;0.172;1" dur="12s" repeatCount="indefinite"/>
    </rect>
    <circle cx="118.5" cy="132.5" r="0" fill="none" stroke="#facc15" stroke-width="2">
      <animate attributeName="r" values="0;0;14;14" keyTimes="0;0.164;0.194;1" dur="12s" repeatCount="indefinite"/>
      <animate attributeName="opacity" values="0;0;1;0;0" keyTimes="0;0.164;0.168;0.194;1" dur="12s" repeatCount="indefinite"/>
    </circle>

    <rect x="176" y="126" width="13" height="13" rx="3" fill="#39d353">
      <animate attributeName="fill" values="#39d353;#39d353;#facc15;#facc15" keyTimes="0;0.222;0.228;1" dur="12s" repeatCount="indefinite"/>
      <animate attributeName="opacity" values="1;1;0;0" keyTimes="0;0.228;0.236;1" dur="12s" repeatCount="indefinite"/>
    </rect>
    <circle cx="182.5" cy="132.5" r="0" fill="none" stroke="#facc15" stroke-width="2">
      <animate attributeName="r" values="0;0;14;14" keyTimes="0;0.228;0.258;1" dur="12s" repeatCount="indefinite"/>
      <animate attributeName="opacity" values="0;0;1;0;0" keyTimes="0;0.228;0.232;0.258;1" dur="12s" repeatCount="indefinite"/>
    </circle>

    <rect x="256" y="126" width="13" height="13" rx="3" fill="#006d32">
      <animate attributeName="fill" values="#006d32;#006d32;#facc15;#facc15" keyTimes="0;0.302;0.308;1" dur="12s" repeatCount="indefinite"/>
      <animate attributeName="opacity" values="1;1;0;0" keyTimes="0;0.308;0.316;1" dur="12s" repeatCount="indefinite"/>
    </rect>
    <circle cx="262.5" cy="132.5" r="0" fill="none" stroke="#facc15" stroke-width="2">
      <animate attributeName="r" values="0;0;14;14" keyTimes="0;0.308;0.338;1" dur="12s" repeatCount="indefinite"/>
      <animate attributeName="opacity" values="0;0;1;0;0" keyTimes="0;0.308;0.312;0.338;1" dur="12s" repeatCount="indefinite"/>
    </circle>

    <rect x="320" y="126" width="13" height="13" rx="3" fill="#39d353">
      <animate attributeName="fill" values="#39d353;#39d353;#facc15;#facc15" keyTimes="0;0.366;0.372;1" dur="12s" repeatCount="indefinite"/>
      <animate attributeName="opacity" values="1;1;0;0" keyTimes="0;0.372;0.380;1" dur="12s" repeatCount="indefinite"/>
    </rect>
    <circle cx="326.5" cy="132.5" r="0" fill="none" stroke="#facc15" stroke-width="2">
      <animate attributeName="r" values="0;0;14;14" keyTimes="0;0.372;0.402;1" dur="12s" repeatCount="indefinite"/>
      <animate attributeName="opacity" values="0;0;1;0;0" keyTimes="0;0.372;0.376;0.402;1" dur="12s" repeatCount="indefinite"/>
    </circle>

    <rect x="432" y="126" width="13" height="13" rx="3" fill="#26a641">
      <animate attributeName="fill" values="#26a641;#26a641;#facc15;#facc15" keyTimes="0;0.478;0.484;1" dur="12s" repeatCount="indefinite"/>
      <animate attributeName="opacity" values="1;1;0;0" keyTimes="0;0.484;0.492;1" dur="12s" repeatCount="indefinite"/>
    </rect>
    <circle cx="438.5" cy="132.5" r="0" fill="none" stroke="#facc15" stroke-width="2">
      <animate attributeName="r" values="0;0;14;14" keyTimes="0;0.484;0.514;1" dur="12s" repeatCount="indefinite"/>
      <animate attributeName="opacity" values="0;0;1;0;0" keyTimes="0;0.484;0.488;0.514;1" dur="12s" repeatCount="indefinite"/>
    </circle>

    <rect x="512" y="126" width="13" height="13" rx="3" fill="#0e4429">
      <animate attributeName="fill" values="#0e4429;#0e4429;#facc15;#facc15" keyTimes="0;0.558;0.564;1" dur="12s" repeatCount="indefinite"/>
      <animate attributeName="opacity" values="1;1;0;0" keyTimes="0;0.564;0.572;1" dur="12s" repeatCount="indefinite"/>
    </rect>
    <circle cx="518.5" cy="132.5" r="0" fill="none" stroke="#facc15" stroke-width="2">
      <animate attributeName="r" values="0;0;14;14" keyTimes="0;0.564;0.594;1" dur="12s" repeatCount="indefinite"/>
      <animate attributeName="opacity" values="0;0;1;0;0" keyTimes="0;0.564;0.568;0.594;1" dur="12s" repeatCount="indefinite"/>
    </circle>

    <rect x="608" y="126" width="13" height="13" rx="3" fill="#39d353">
      <animate attributeName="fill" values="#39d353;#39d353;#facc15;#facc15" keyTimes="0;0.654;0.660;1" dur="12s" repeatCount="indefinite"/>
      <animate attributeName="opacity" values="1;1;0;0" keyTimes="0;0.660;0.668;1" dur="12s" repeatCount="indefinite"/>
    </rect>
    <circle cx="614.5" cy="132.5" r="0" fill="none" stroke="#facc15" stroke-width="2">
      <animate attributeName="r" values="0;0;14;14" keyTimes="0;0.660;0.690;1" dur="12s" repeatCount="indefinite"/>
      <animate attributeName="opacity" values="0;0;1;0;0" keyTimes="0;0.660;0.664;0.690;1" dur="12s" repeatCount="indefinite"/>
    </circle>

    <rect x="688" y="126" width="13" height="13" rx="3" fill="#26a641">
      <animate attributeName="fill" values="#26a641;#26a641;#facc15;#facc15" keyTimes="0;0.734;0.740;1" dur="12s" repeatCount="indefinite"/>
      <animate attributeName="opacity" values="1;1;0;0" keyTimes="0;0.740;0.748;1" dur="12s" repeatCount="indefinite"/>
    </rect>
    <circle cx="694.5" cy="132.5" r="0" fill="none" stroke="#facc15" stroke-width="2">
      <animate attributeName="r" values="0;0;14;14" keyTimes="0;0.740;0.770;1" dur="12s" repeatCount="indefinite"/>
      <animate attributeName="opacity" values="0;0;1;0;0" keyTimes="0;0.740;0.744;0.770;1" dur="12s" repeatCount="indefinite"/>
    </circle>

    <rect x="784" y="126" width="13" height="13" rx="3" fill="#006d32">
      <animate attributeName="fill" values="#006d32;#006d32;#facc15;#facc15" keyTimes="0;0.830;0.836;1" dur="12s" repeatCount="indefinite"/>
      <animate attributeName="opacity" values="1;1;0;0" keyTimes="0;0.836;0.844;1" dur="12s" repeatCount="indefinite"/>
    </rect>
    <circle cx="790.5" cy="132.5" r="0" fill="none" stroke="#facc15" stroke-width="2">
      <animate attributeName="r" values="0;0;14;14" keyTimes="0;0.836;0.866;1" dur="12s" repeatCount="indefinite"/>
      <animate attributeName="opacity" values="0;0;1;0;0" keyTimes="0;0.836;0.840;0.866;1" dur="12s" repeatCount="indefinite"/>
    </circle>
  </g>

  <!-- ship -->
  <g>
    <animateTransform attributeName="transform" type="translate" values="-60 0;940 0" dur="12s" repeatCount="indefinite"/>
    <circle cx="0" cy="132.5" r="26" fill="url(#glow)"/>
    <g stroke="#22d3ee" stroke-width="3" stroke-linecap="round">
      <line x1="-52" y1="128" x2="-26" y2="128">
        <animate attributeName="x1" values="-52;-44;-56;-48;-52" dur="0.35s" repeatCount="indefinite"/>
      </line>
      <line x1="-46" y1="137" x2="-26" y2="137" stroke-opacity="0.7">
        <animate attributeName="x1" values="-46;-54;-42;-50;-46" dur="0.3s" repeatCount="indefinite"/>
      </line>
    </g>
    <path d="M-24 132.5 L-8 120 L-8 145 Z" fill="url(#hull)"/>
    <circle cx="0" cy="132.5" r="13" fill="#0b111c" stroke="#22d3ee" stroke-width="2.5"/>
    <text x="0" y="137" class="sans" font-size="11" font-weight="800" fill="#22d3ee" text-anchor="middle">SP</text>
    <path d="M17 132.5 l4 -3 l4 3 l-4 3 Z" fill="#f472b6">
      <animate attributeName="opacity" values="1;0.2;1" dur="0.6s" repeatCount="indefinite"/>
    </path>
  </g>

  <!-- stats -->
  <g>
    <rect x="32"  y="236" width="195" height="70" rx="12" class="box"/>
    <text x="48"  y="262" class="mono lbl">LEVEL</text>
    <text x="48"  y="292" class="sans val">2026</text>

    <rect x="238" y="236" width="195" height="70" rx="12" class="box"/>
    <text x="254" y="262" class="mono lbl">CONTRIBUTIONS</text>
    <text x="254" y="292" class="sans val">2,749</text>

    <rect x="444" y="236" width="195" height="70" rx="12" class="box"/>
    <text x="460" y="262" class="mono lbl">REPOSITORIES</text>
    <text x="460" y="292" class="sans val">94</text>

    <rect x="650" y="236" width="198" height="70" rx="12" class="box"/>
    <text x="666" y="262" class="mono lbl">TOTAL STARS</text>
    <text x="666" y="292" class="sans val">8</text>
  </g>

  <!-- power-ups -->
  <text x="32" y="347" class="mono" font-size="12" fill="#8b949e" letter-spacing="1">POWER-UPS</text>
  <g>
    <rect x="120" y="326" width="156" height="32" rx="12" fill="#0b1626" stroke="#2b4a6b"/>
    <rect x="132" y="333" width="18" height="18" rx="4" fill="#3572a5"/>
    <text x="141" y="346" class="sans" font-size="9" font-weight="800" fill="#ffd43b" text-anchor="middle">Py</text>
    <text x="158" y="347" class="mono pt">Python</text>

    <rect x="288" y="326" width="156" height="32" rx="12" fill="#0b1626" stroke="#2b4a6b"/>
    <rect x="300" y="333" width="18" height="18" rx="3" fill="#3178c6"/>
    <text x="309" y="346" class="sans" font-size="9" font-weight="800" fill="#ffffff" text-anchor="middle">TS</text>
    <text x="326" y="347" class="mono pt">TypeScript</text>

    <rect x="456" y="326" width="156" height="32" rx="12" fill="#201d0b" stroke="#facc15">
      <animate attributeName="stroke-opacity" values="1;0.3;1" dur="1.8s" repeatCount="indefinite"/>
    </rect>
    <rect x="468" y="333" width="18" height="18" rx="3" fill="#f7df1e"/>
    <text x="477" y="346" class="sans" font-size="9" font-weight="800" fill="#111111" text-anchor="middle">JS</text>
    <text x="494" y="347" class="mono pt">JavaScript</text>

    <rect x="624" y="326" width="156" height="32" rx="12" fill="#17112a" stroke="#5b4a85"/>
    <rect x="636" y="333" width="18" height="18" rx="3" fill="#663399"/>
    <text x="645" y="346" class="sans" font-size="8" font-weight="800" fill="#ffffff" text-anchor="middle">CSS</text>
    <text x="662" y="347" class="mono pt">CSS</text>
  </g>

  <text x="32" y="398" class="mono" font-size="11" fill="#4b5563">the ship flies my contribution grid and eats every busy day</text>
  <text x="848" y="398" class="mono" font-size="11" fill="#c9d1d9" text-anchor="end">github.com/sripavantejb</text>
</svg>
