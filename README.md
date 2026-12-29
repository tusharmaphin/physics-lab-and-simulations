physics-lab-and-simulations/
├── README.md
├── requirements.txt
├── .gitignore
├── templates/
│   ├── mpl_physics_style.py          # Shared Matplotlib defaults (fonts, ticks, DPI, error-bar style)
│   └── curve_fit_with_residuals.py   # Reusable scipy.optimize.curve_fit + chi-squared + residual panel
├── experimental-labs/
│   └── 2027-01_pendulum-damping/     # YYYY-MM_short-name keeps labs sorted chronologically
│       ├── analysis.py               # or analysis.ipynb
│       ├── data/                     # Small CSV/TXT measurements (under ~25 MB)
│       ├── figures/                  # Exported 300-DPI .png (GitHub) and .pdf (LaTeX reports)
│       └── README.md                 # 5-line log: apparatus, fit equation, final value ± uncertainty
├── simulations/
│   ├── nonlinear-dynamics/           # Phase portraits, bifurcations, Lorenz attractor
│   ├── statistical-mechanics/        # Random walks, diffusion, Ising model
│   ├── classical-and-fluids/         # Coupled oscillators, advection, toy fluid demos
│   └── quantum-and-optics/           # Wavepackets, interference, eigenstate visualizations
├── mini-projects/
│   └── phy617-wave-solver/           # Multi-script course projects & semester assignments
└── assets/
    └── showcase/                     # 3–4 best plots embedded directly in the root README
