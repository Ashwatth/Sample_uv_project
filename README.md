# Sample UV Project

A demonstration Python project showcasing modern Python development practices using UV for blazingly fast dependency management. This project includes a simple calculator module with comprehensive unit tests, code formatting, linting, and CI/CD integration.

## 📋 What This Project Does

This project demonstrates:
- **Calculator Module**: Provides basic mathematical operations (add, subtract, multiply, divide) with proper error handling
- **Comprehensive Testing**: Unit tests with pytest including coverage reports
- **Code Quality**: Automated formatting (Black), linting (Flake8), and type checking (mypy)
- **CI/CD Ready**: AWS CodeBuild integration via buildspec.yml for automated builds and deployments
- **Modern Tooling**: UV-powered dependency management with blazing fast installs

## 🚀 Why UV Over Poetry and pip?

UV is the next-generation Python package installer and resolver, written in Rust for maximum performance. It offers significant advantages over both Poetry and traditional pip:

### **⚡ Performance: 10-100x Faster**
- 🚄 **Blazing Speed**: UV is 10-100x faster than pip and Poetry for package installations
- ⚡ **Written in Rust**: Leverages Rust's performance for dependency resolution and downloads
- 📦 **Parallel Downloads**: Downloads and installs multiple packages simultaneously
- 🎯 **Efficient Caching**: Smart caching reduces redundant downloads and installations
- 💨 **Cold Start**: Even first-time installations are dramatically faster

### **🎨 Simplicity & Modern Design**
- 📄 **Standard pyproject.toml**: Uses PEP 621 compliant `pyproject.toml` (no custom formats)
- 🔧 **Drop-in Replacement**: Works with existing `requirements.txt`, `pyproject.toml`, and `setup.py`
- 🏗️ **No Lock File Complexity**: Generates standard lock formats when needed
- 📚 **PEP Compliant**: Follows Python Enhancement Proposals, ensuring future compatibility
- 🎯 **One Tool**: Handles virtual environments, package installation, and project management

### **🔒 Reliability & Reproducibility**
- 🔐 **Deterministic Installs**: Reproducible builds across all environments
- 🧩 **Advanced Resolution**: State-of-the-art dependency resolver handles complex scenarios
- 🛡️ **Lockfile Support**: Optional `uv.lock` for guaranteed reproducibility
- 🌍 **Cross-Platform**: Consistent behavior on Windows, macOS, and Linux
- 🔄 **Version Compatibility**: Works with Python 3.8+ and respects version constraints

### **Comparison Table**

| Feature | UV | Poetry | pip |
|---------|-----|--------|-----|
| **Speed (cold install)** | ⚡⚡⚡ 10-100x | ⚡ baseline | ⚡ 0.5-2x |
| **Speed (cached install)** | ⚡⚡⚡ instant | ⚡⚡ fast | ⚡ slow |
| **Dependency Resolution** | ✅ Advanced | ✅ Good | ⚠️ Basic |
| **Lock File** | ✅ Optional | ✅ Required | ❌ No |
| **pyproject.toml Standard** | ✅ PEP 621 | ⚠️ Custom | ❌ No |
| **Virtual Env Management** | ✅ Built-in | ✅ Built-in | ❌ Manual |
| **Package Building** | ✅ Yes | ✅ Yes | ❌ Needs build |
| **Learning Curve** | ✅ Easy | ⚠️ Moderate | ✅ Easy |
| **Installation Size** | ✅ ~10MB | ⚠️ ~50MB+ | ✅ Included |

### **Benchmark Example**

```bash
# Installing numpy, pandas, and scikit-learn (cold start)
pip install numpy pandas scikit-learn      # ~45 seconds
poetry add numpy pandas scikit-learn        # ~35 seconds
uv pip install numpy pandas scikit-learn    # ~3 seconds ⚡

# Installing from lock file (warm start)
pip install -r requirements.txt            # ~30 seconds
poetry install                              # ~15 seconds
uv pip install -r requirements.txt          # ~1 second ⚡
```

## 🏢 UV for Organizations

UV provides transformative advantages for enterprise and team environments, making it ideal for organizations managing multiple Python projects and teams.

### **Cost & Efficiency**
- 💰 **Reduced CI/CD Costs**: 10-100x faster installs mean 90%+ reduction in build times and compute costs
- ⏱️ **Developer Productivity**: Developers spend seconds, not minutes, waiting for dependency installations
- 🔄 **Faster Iterations**: Quick environment setup enables rapid prototyping and testing
- 📉 **Infrastructure Savings**: Less CPU time means lower cloud computing bills (AWS CodeBuild, GitHub Actions, etc.)

**Real Cost Example:**
```
# Traditional setup: 1000 builds/month, 2 minutes average build time
Poetry: 1000 builds × 2 min = 2000 minutes = $50-100/month (AWS CodeBuild)

# UV-powered setup: 1000 builds/month, 10 seconds average build time
UV: 1000 builds × 10 sec = 167 minutes = $4-8/month (AWS CodeBuild)

Monthly Savings: $42-92 (84-92% reduction) 💰
```

### **Team Collaboration & Consistency**
- 👥 **Instant Onboarding**: New developers get working environments in seconds, not minutes
- 🔐 **Guaranteed Reproducibility**: Standard lock formats ensure consistency across all environments
- 🚫 **Eliminates "Works on My Machine"**: Fast, deterministic installs mean fewer environment issues
- 📋 **Standard Formats**: Uses industry-standard pyproject.toml (PEP 621), not custom formats
- 🔄 **Easy Migration**: Drop-in replacement for pip means no workflow disruption

### **Security & Compliance**
- 🔍 **Fast Security Scanning**: Quick installs mean security scans complete faster in CI/CD
- 🛡️ **Dependency Auditing**: Compatible with standard security tools (safety, pip-audit)
- 📜 **Transparent Dependencies**: Standard formats make compliance audits easier
- 🔐 **Hash Verification**: Verifies package integrity during installation
- 📊 **SBOM Generation**: Export dependencies for Software Bill of Materials

### **Modern Development Workflows**
- 🐳 **Docker Optimized**: Minimal installation time in containerized environments
- ☁️ **Cloud Native**: Perfect for serverless and ephemeral compute environments
- 🔄 **CI/CD Pipeline**: Dramatically reduces pipeline execution time
- 🎯 **Monorepo Support**: Efficiently manages multiple projects with shared dependencies
- 🌐 **Private Registries**: Full support for private PyPI servers and mirrors

### **Enterprise Features**
```bash
# Configure private repository (compatible with existing tools)
export UV_INDEX_URL=https://pypi.company.com/simple

# Use private packages (same as pip)
uv pip install company-shared-lib

# Export for security scanning
uv pip freeze | safety check

# Generate SBOM (Software Bill of Materials)
uv pip freeze > sbom.txt

# Install with hash verification
uv pip install -r requirements.txt --require-hashes
```

### **Integration with Modern Python Frameworks**

UV's speed advantage is particularly impactful with modern data engineering and ML frameworks:

#### **Hamilton Framework**
[Hamilton](https://github.com/dagworks-inc/hamilton) is a declarative micro-framework for dataflow programming, particularly useful for ML pipelines, data transformations, and feature engineering. UV enhances Hamilton-based projects by:

- **Rapid Environment Setup**: Data scientists can create new environments with Hamilton and all ML dependencies in seconds instead of minutes
- **Fast Iteration**: When testing different Hamilton DAG configurations, UV enables quick dependency changes without workflow interruption
- **CI/CD Optimization**: Hamilton's transform testing becomes faster with UV-powered test environments
- **Team Collaboration**: Sharing Hamilton pipelines becomes seamless when environment setup is instant
- **Production Deployment**: Deploy Hamilton DAGs faster with UV's quick dependency installation in containers

**Example Hamilton + UV Project:**
```toml
[project]
name = "hamilton-ml-pipeline"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = [
    "sf-hamilton>=1.30.0",
    "pandas>=2.0.0",
    "numpy>=1.24.0",
]

[dependency-groups]
dev = [
    "pytest>=8.0.0",
    "jupyter>=1.0.0",
]
ml = [
    "scikit-learn>=1.3.0",
    "xgboost>=2.0.0",
]
```

**Installation Speed Comparison:**
```bash
# Full ML stack with Hamilton (numpy, pandas, scikit-learn, xgboost)
poetry install --with ml   # ~45 seconds
uv sync --group ml          # ~4 seconds ⚡ (11x faster!)

# This means data scientists can:
# - Test different ML libraries without friction
# - Recreate environments instantly for debugging
# - Share notebooks with confidence in quick setup
```

## 📦 Project Structure

```
sample-uv-project/
├── sample_uv_project/         # Main package directory
│   ├── __init__.py            # Package initialization
│   └── calculator.py          # Calculator module with math operations
├── tests/                     # Test directory
│   ├── __init__.py
│   └── test_calculator.py     # Unit tests for calculator module
├── pyproject.toml             # UV configuration and dependencies (PEP 621)
├── uv.lock                    # Lock file with exact dependency versions (optional)
├── buildspec.yml              # AWS CodeBuild CI/CD configuration
└── README.md                  # This file
```

## 🛠️ Installation

### Prerequisites
- Python 3.10 or higher
- UV (install via: `pip install uv` or `curl -LsSf https://astral.sh/uv/install.sh | sh`)

### Install UV
```bash
# On Windows (PowerShell)
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"

# On macOS/Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Or via pip
pip install uv
```

### Install Dependencies
```bash
# Clone or navigate to the project directory
cd sample-uv-project

# Create virtual environment and install all dependencies
uv sync

# This creates .venv/ and installs:
# - pytest, pytest-cov (testing)
# - black (code formatting)
# - flake8 (linting)
# - mypy (type checking)
```

### Install Production Dependencies Only
```bash
uv sync --no-dev
```

### Install Specific Dependency Groups
```bash
# Install dev dependencies
uv sync --group dev

# Install only main dependencies
uv sync --only-group main
```

## 💻 Usage

### Using the Calculator Module
```python
from sample_uv_project.calculator import add, subtract, multiply, divide

# Basic operations
result = add(10, 5)        # 15
result = subtract(10, 5)   # 5
result = multiply(10, 5)   # 50
result = divide(10, 5)     # 2.0

# Error handling
try:
    divide(10, 0)
except ValueError as e:
    print(e)  # "Cannot divide by zero"
```

### Running Code with UV
```bash
# Execute Python code in the UV environment
uv run python -c "from sample_uv_project.calculator import add; print(add(2, 3))"

# Run a Python script
uv run python main.py
```

## 🧪 Testing

### Run All Tests
```bash
uv run pytest
```

### Run Tests with Verbose Output
```bash
uv run pytest -v
```

### Run Tests with Coverage Report
```bash
uv run pytest --cov=sample_uv_project --cov-report=term
```

### Run Tests with HTML Coverage Report
```bash
uv run pytest --cov=sample_uv_project --cov-report=html
# Open htmlcov/index.html in your browser
```

### Run Specific Test File
```bash
uv run pytest tests/test_calculator.py
```

### Run Specific Test Function
```bash
uv run pytest tests/test_calculator.py::test_add
```

## 🎨 Code Quality

### Format Code with Black
```bash
# Check if code needs formatting
uv run black --check sample_uv_project tests

# Auto-format code
uv run black sample_uv_project tests
```

### Lint Code with Flake8
```bash
uv run flake8 sample_uv_project tests --max-line-length=88 --extend-ignore=E203,W503
```

### Type Check with mypy
```bash
uv run mypy sample_uv_project --ignore-missing-imports
```

## 🏗️ Building the Project

### Build Distribution Packages
```bash
uv build
```
This creates:
- `dist/sample_uv_project-0.1.0-py3-none-any.whl` (wheel package)
- `dist/sample_uv_project-0.1.0.tar.gz` (source distribution)

### Managing Dependencies

#### Add a New Dependency
```bash
uv add requests
```

#### Add a Dev Dependency
```bash
uv add --dev pytest-mock
```

#### Remove a Dependency
```bash
uv remove requests
```

#### Update Dependencies
```bash
# Update all dependencies
uv lock --upgrade

# Update specific package
uv lock --upgrade-package requests
```

#### Show Installed Packages
```bash
uv pip list
```

#### Export requirements.txt
```bash
# Export all dependencies
uv pip freeze > requirements.txt

# Export only main dependencies
uv export --no-dev -o requirements.txt
```

## ☁️ CI/CD with AWS CodeBuild

### About buildspec.yml

The `buildspec.yml` file configures AWS CodeBuild to automatically build, test, and package this project using UV's blazing-fast performance. It defines a complete CI/CD pipeline with four phases:

#### **1. Install Phase**
- Sets up Python 3.10 runtime
- Installs UV package manager via pip
- Verifies UV installation

#### **2. Pre-Build Phase**
- Installs all project dependencies using `uv sync`
- ⚡ **Speed Advantage**: UV installs dependencies 10-100x faster than traditional tools
- Creates virtual environment automatically

#### **3. Build Phase**
Runs code quality checks using UV:
- **Black**: Verifies code formatting compliance
- **Flake8**: Checks for linting issues and code style
- **mypy**: Performs static type checking
- **Calculator Test**: Runs example code to verify all functions work

#### **4. Post-Build Phase**
- Executes all unit tests with pytest
- Generates coverage reports (XML, HTML, terminal)
- Builds distribution packages (.whl and .tar.gz) with UV

### Performance Benefits in CI/CD

**Traditional Poetry Pipeline:**
```
Install Phase: 30s
Pre-Build Phase: 45s (poetry install)
Build Phase: 20s
Post-Build Phase: 15s
Total: ~110 seconds
```

**UV-Powered Pipeline:**
```
Install Phase: 15s (uv is smaller)
Pre-Build Phase: 4s (uv sync) ⚡
Build Phase: 20s
Post-Build Phase: 15s
Total: ~54 seconds (51% faster!) 💰
```

### Build Reports & Artifacts

**Reports Generated:**
- `coverage.xml` - Cobertura format for CodeBuild integration
- `htmlcov/` - HTML coverage report for human viewing

**Artifacts Produced:**
- Distribution packages in `dist/` directory
- Coverage reports
- Test results

**Caching:**
- Virtual environment cached in `.venv/` for even faster subsequent builds

### Triggering Builds

Configure CodeBuild to trigger on:
- Push to main/master branch
- Pull request creation
- Manual execution

### Local Testing of Build Steps

Test the buildspec locally before pushing:

```bash
# Run all quality checks
uv run black --check sample_uv_project tests
uv run flake8 sample_uv_project tests --max-line-length=88
uv run mypy sample_uv_project --ignore-missing-imports

# Run tests with coverage
uv run pytest -v --cov=sample_uv_project --cov-report=term

# Build packages
uv build
```

## 📚 Common UV Commands

```bash
# Create new project
uv init my-project

# Add a dependency
uv add requests

# Add a dev dependency
uv add --dev pytest-mock

# Remove a dependency
uv remove requests

# Install dependencies from pyproject.toml
uv sync

# Update dependencies
uv lock --upgrade

# Show installed packages
uv pip list

# Run command in virtual environment
uv run python script.py

# Activate virtual environment (manual)
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate

# Install package from requirements.txt (pip compatibility)
uv pip install -r requirements.txt

# Export current environment
uv pip freeze > requirements.txt

# Install package in editable mode
uv pip install -e .
```

## 🔄 Migrating from Poetry or pip

### From Poetry
```bash
# UV uses standard pyproject.toml (PEP 621)
# You may need to adjust poetry-specific sections

# Install dependencies
uv sync

# Poetry commands -> UV equivalents
poetry add requests        → uv add requests
poetry install            → uv sync
poetry run python test.py → uv run python test.py
poetry build              → uv build
```

### From pip + requirements.txt
```bash
# UV is a drop-in replacement for pip
pip install -r requirements.txt  → uv pip install -r requirements.txt

# Or convert to pyproject.toml format
uv init --from-requirements requirements.txt
uv sync
```

### From pip + venv
```bash
# Traditional approach
python -m venv .venv
.venv\Scripts\activate  # Windows
pip install -r requirements.txt

# UV approach (much faster!)
uv sync  # Creates venv and installs dependencies automatically
```

## ⚡ Performance Tips

### Maximize UV Speed
```bash
# Use UV's parallel installation
uv sync --no-cache  # Force fresh install to test speed

# Pre-download packages for offline use
uv pip download -r requirements.txt -d ./packages

# Use UV's cache (automatic by default)
# Cache location: ~/.cache/uv (Linux/macOS) or %LOCALAPPDATA%\uv (Windows)
```

### Docker Optimization
```dockerfile
# Optimized Dockerfile with UV
FROM python:3.10-slim

# Install UV
COPY --from=ghcr.io/astral-sh/uv:latest /uv /usr/local/bin/uv

# Copy project files
COPY pyproject.toml uv.lock ./
COPY sample_uv_project ./sample_uv_project

# Install dependencies (cached layer)
RUN uv sync --no-dev

# This layer installs in seconds vs minutes with pip/poetry! ⚡
```

## 🐛 Troubleshooting

### UV not found
```bash
# Install UV
pip install uv

# Or use the official installer
curl -LsSf https://astral.sh/uv/install.sh | sh  # Unix
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"  # Windows
```

### Virtual environment issues
```bash
# Remove and recreate virtual environment
rm -rf .venv  # or manually delete .venv folder
uv sync
```

### Dependency conflicts
```bash
# Update lock file
uv lock

# Force reinstall
uv sync --reinstall
```

### Package not found
```bash
# Clear UV cache
uv cache clean

# Try again
uv sync
```

## 🆚 When to Use UV vs Poetry vs pip

### Choose UV when:
- ⚡ Speed is critical (CI/CD, large teams, frequent installs)
- 💰 You want to reduce cloud computing costs
- 📄 You prefer standard PEP 621 pyproject.toml format
- 🚀 You want modern, fast tooling with minimal complexity
- 🐳 You're working with containers/serverless
- 👥 You have new team members who need quick onboarding

### Choose Poetry when:
- 📦 You need mature ecosystem and extensive plugin support
- 🔧 You want built-in publishing workflows
- 📚 Your team is already invested in Poetry
- 🛠️ You need advanced workspace/monorepo features

### Choose pip when:
- 🎯 You have simple, single-file scripts
- 🔒 You're in a highly restricted environment
- 📜 You need maximum compatibility with legacy systems
- 🧩 You're working with Python 2.7 or very old Python versions

## 📝 License

MIT

---

## 🌟 Why UV is the Future

UV represents a paradigm shift in Python package management:

1. **Performance**: 10-100x faster installs mean developers waste less time waiting
2. **Cost**: Dramatic reduction in CI/CD costs (50-90% savings)
3. **Standards**: Uses PEP 621 standard format, ensuring future compatibility
4. **Simplicity**: Drop-in pip replacement with modern features
5. **Modern**: Built with Rust for speed, reliability, and safety

**The Bottom Line:** UV makes Python development faster, cheaper, and more enjoyable. For organizations, the ROI is immediate through reduced CI/CD costs and improved developer productivity. For individuals, it means less waiting and more coding.

Try it today and experience the difference! ⚡
