# Lotka-Volterra Ecosystem Simulator

An interactive mathematical modeling dashboard for predator-prey population dynamics, built with Python, Dash, Plotly, and SciPy.

![Python](https://img.shields.io/badge/Python-3.12+-blue)
![Dash](https://img.shields.io/badge/Dash-2.x-red)
![License](https://img.shields.io/badge/License-MIT-green)

## 🌿 Overview

The Lotka-Volterra Ecosystem Simulator is an interactive web application that allows you to explore different models of predator-prey population dynamics. It provides real-time simulation, visualization, stability analysis, and bifurcation diagrams.

### Key Features

| Feature | Description |
|---------|-------------|
| **Simulation** | Time-series population dynamics for all model variants |
| **3D Phase Space** | Interactive 3D visualization of prey/predator trajectories |
| **Stability Analysis** | Jacobian eigenvalue analysis at equilibrium points |
| **Bifurcation Diagrams** | Explore how population dynamics change with parameter variations |
| **Data Export** | Download simulation results as CSV |

---

## 🚀 Quick Start

### Prerequisites

- Python 3.8 or higher
- pip package manager

### Installation

```bash
# 1. Navigate to the project directory
cd lotka-volterra-simulator

# 2. Create a virtual environment (recommended)
python -m venv .venv

# 3. Activate the virtual environment
# Windows:
.venv\Scripts\activate
# macOS / Linux:
source .venv/bin/activate

# 4. Install dependencies
pip install -r requirements.txt

# 5. Configure environment variables (optional)
copy .env.example .env    # Windows
# cp .env.example .env    # macOS / Linux

# 6. Run the application
python app.py
```

Open your browser at **http://localhost:8050**

---

## 📊 Available Models

### 1. Classic Lotka-Volterra

The fundamental predator-prey model describing oscillatory population dynamics.

**Equations:**
```
dx/dt = αx − βxy
dy/dt = δxy − γy
```

**Parameters:**
- `α` (alpha): Prey growth rate
- `β` (beta): Predation rate
- `δ` (delta): Predator growth rate
- `γ` (gamma): Predator death rate

**Behavior:** The classic model exhibits neutral stability with closed orbits in phase space, leading to perpetual oscillations.

---

### 2. Logistic Growth (Carrying Capacity)

Prey population grows logistically with a finite carrying capacity K, leading to more realistic dynamics.

**Equations:**
```
dx/dt = αx(1 − x/K) − βxy
dy/dt = δxy − γy
```

**Parameters:**
- `α`, `β`, `δ`, `γ`: Same as classic model
- `K`: Carrying capacity (maximum prey population)

**Behavior:** The carrying capacity introduces a stable equilibrium, preventing unbounded prey growth.

---

### 3. Competitive Three-Species

Two prey species compete for resources while sharing a common predator.

**Equations:**
```
dx₁/dt = α₁x₁(1 − x₁/K₁) − β₁x₁y
dx₂/dt = α₂x₂(1 − x₂/K₂) − β₂x₂y
dy/dt = δ₁x₁y + δ₂x₂y − γy
```

**Parameters:**
- `α₁`, `α₂`: Prey species growth rates
- `β₁`, `β₂`: Predation rates for each prey
- `δ₁`, `δ₂`: Predator growth from each prey
- `K₁`, `K₂`: Carrying capacities
- `γ`: Predator death rate

**Behavior:** Demonstrates competitive exclusion and potential coexistence dynamics.

---

## 🔬 Mathematical Background

### Equilibrium Points

For the classic model, the non-trivial equilibrium point is:
```
(x*, y*) = (γ/δ, α/β)
```

### Stability Analysis

The system is analyzed via eigenvalues of the Jacobian matrix:
```
J = | α - βy    -βx  |
    |  δy      δx - γ |
```

At the equilibrium point, eigenvalues are purely imaginary, indicating **neutral stability** (closed orbits).

### Bifurcation

Varying parameters like the prey growth rate (α) can lead to qualitative changes in system behavior, visualized through bifurcation diagrams.

---

## 📁 Project Structure

```
lotka-volterra-simulator/
│
├── app.py                  # Entry point - Flask + Dash server
│
├── models/
│   ├── __init__.py
│   └── lotka_volterra.py   # ODE definitions, simulation engine
│
├── app/
│   ├── __init__.py
│   ├── layout.py           # Dash component tree & UI layout
│   ├── callbacks.py        # Interactive callbacks
│   └── figures.py          # Plotly visualization functions
│
├── assets/
│   └── styles.css          # Custom dark theme styling
│
├── tests/
│   ├── __init__.py
│   └── test_models.py      # Pytest unit tests
│
├── .env.example            # Environment template
├── requirements.txt        # Python dependencies
├── README.md               # This file
└── LICENSE                 # MIT License
```

---

## ⚙️ Configuration

### Environment Variables

Create a `.env` file with the following options:

```env
# Server configuration
PORT=8050
DEBUG=false

# Security
SECRET_KEY=your-secret-key-here
```

### Running in Production

```bash
# Using Gunicorn
gunicorn app:server -b 0.0.0.0:8050 --workers 2

# Or with multiple workers
gunicorn app:server -b 0.0.0.0:8050 --workers 4 --threads 2
```

---

## 🧪 Running Tests

```bash
pytest tests/ -v
```

---

## 🎨 UI Features

### Interactive Controls
- **Model Selection**: Radio buttons to switch between Classic, Carrying Capacity, and Competitive models
- **Parameter Sliders**: Adjust model parameters in real-time
- **Run Simulation**: Execute the simulation with current parameters
- **Reset Defaults**: Restore default parameter values
- **Download CSV**: Export simulation data

### Visualization Tabs
1. **Simulation**: Time-series plots and 2D phase portrait
2. **3D Phase Space**: Interactive 3D trajectory visualization
3. **Stability Analysis**: Eigenvalue analysis at equilibrium
4. **Bifurcation Analysis**: Parameter sweep diagrams

---

## 🔧 Dependencies

- **dash**: Web framework
- **dash-bootstrap-components**: UI components
- **plotly**: Interactive visualizations
- **scipy**: Numerical integration (ODE solver)
- **numpy**: Numerical computing
- **pandas**: Data handling

See `requirements.txt` for full list.

---

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 🙏 Acknowledgments

- [Lotka-Volterra Equations](https://en.wikipedia.org/wiki/Lotka%E2%80%93Volterra_equations) - Mathematical background
- [Dash](https://dash.plotly.com/) - Web framework
- [Plotly](https://plotly.com/python/) - Visualization library
