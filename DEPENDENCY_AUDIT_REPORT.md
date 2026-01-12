# Dependency Audit Report for OCRmyPDF

**Date**: 2026-01-12
**Analyzed Version**: 0.1.dev76+g8930efe78
**Python Version**: 3.11.14

## Executive Summary

This audit analyzed OCRmyPDF's dependencies for security vulnerabilities, outdated packages, and unnecessary bloat. The analysis found:

- **7 security vulnerabilities** in 3 transitive/system dependencies
- **1 direct dependency** with version constraint that could be tightened
- **1 dependency** (pi-heif) that should be moved to optional dependencies
- **No unnecessary dependencies** - all listed packages are actively used

## Critical Findings

### 🔴 Security Vulnerabilities

#### 1. cryptography (Transitive Dependency)
- **Current Version**: 41.0.7
- **Required By**: pdfminer.six
- **Vulnerabilities**:
  - **PYSEC-2024-225** (Fix: ≥42.0.4): NULL pointer dereference in `pkcs12.serialize_key_and_certificates`
  - **CVE-2023-50782** (Fix: ≥42.0.0): RSA key exchange vulnerability in TLS servers
  - **CVE-2024-0727** (Fix: ≥42.0.2): PKCS12 file processing DoS vulnerability
  - **GHSA-h4gh-qq45-vh27** (Fix: ≥43.0.1): OpenSSL security issue in statically linked wheels
- **Recommendation**: Update to **cryptography ≥43.0.1**
- **Impact**: Medium-High - These vulnerabilities could lead to crashes, DoS, or data exposure
- **Action**: Add minimum version constraint for cryptography in pyproject.toml

#### 2. pip (System-Level)
- **Current Version**: 24.0 (system), 25.3 (user-installed)
- **Vulnerabilities**:
  - **CVE-2025-8869** (Fix: ≥25.3): Path traversal vulnerability in tar extraction
- **Recommendation**: Ensure pip ≥25.3 in development environments
- **Impact**: Medium - Could allow arbitrary file writes during package installation
- **Action**: Document minimum pip version requirement; already upgraded in analysis environment

#### 3. setuptools (System-Level)
- **Current Version**: 68.1.2 (system)
- **Vulnerabilities**:
  - **PYSEC-2025-49** (Fix: ≥78.1.1): Path traversal in PackageIndex allowing RCE
  - **CVE-2024-6345** (Fix: ≥70.0.0): Remote code execution via package_index module
- **Recommendation**: Ensure setuptools ≥78.1.1 in development environments
- **Impact**: High - Could lead to remote code execution
- **Action**: Document minimum setuptools version requirement

## Dependency Analysis

### Direct Dependencies (pyproject.toml)

| Dependency | Current Version | Constraint | Latest | Status | Usage |
|------------|----------------|------------|--------|--------|-------|
| deprecation | 2.1.0 | ≥2.1.0 | 2.1.0 | ✅ Current | Used in layout.py, helpers.py |
| img2pdf | 0.6.3 | ≥0.5 | 0.6.3 | ✅ Current | Used in optimize.py, helpers.py, _pipeline.py |
| packaging | 25.0 | ≥20 | 25.0 | ✅ Current | Used throughout |
| pdfminer.six | 20260107 | ≥20220319 | 20260107 | ✅ Current | Used in pdfinfo modules |
| pi-heif | 1.1.1 | (none) | 1.1.1 | ⚠️ See below | Optional import in _pipeline.py |
| pikepdf | 10.2.0 | ≥10 | 10.2.0 | ✅ Current | Used extensively (13 files) |
| Pillow | 12.1.0 | ≥10.0.1 | 12.1.0 | ✅ Current | Used in 11 files |
| pluggy | 1.6.0 | ≥1 | 1.6.0 | ✅ Current | Plugin system (6 files) |
| rich | 14.2.0 | ≥13 | 14.2.0 | ✅ Current | CLI output (3 files) |

### Transitive Dependencies

```
ocrmypdf
├── deprecation [2.1.0]
│   └── packaging [25.0]
├── img2pdf [0.6.3]
│   ├── pillow [12.1.0]
│   └── pikepdf [10.2.0]
├── pdfminer.six [20260107]
│   ├── charset-normalizer [3.4.4]
│   └── cryptography [41.0.7] ⚠️ VULNERABLE
├── pi_heif [1.1.1]
│   └── pillow [12.1.0]
├── pikepdf [10.2.0]
│   ├── pillow [12.1.0]
│   ├── Deprecated [1.3.1]
│   │   └── wrapt [2.0.1]
│   ├── lxml [6.0.2]
│   └── packaging [25.0]
└── rich [14.2.0]
    ├── markdown-it-py [4.0.0]
    └── Pygments [2.19.2]
```

## Recommendations

### 1. HIGH PRIORITY: Fix Security Vulnerabilities

Add explicit version constraints for vulnerable transitive dependencies:

```toml
# Add to [project] dependencies in pyproject.toml
dependencies = [
  "cryptography>=43.0.1",  # Security: Fix CVE-2023-50782, CVE-2024-0727, PYSEC-2024-225, GHSA-h4gh-qq45-vh27
  "deprecation>=2.1.0",
  "img2pdf>=0.5",
  "packaging>=20",
  "pdfminer.six>=20220319",
  "pikepdf>=10",
  "Pillow>=10.0.1",
  "pluggy>=1",
  "rich>=13",
]
```

**Note**: Since pi-heif should be optional (see #3), it has been removed from this list.

### 2. MEDIUM PRIORITY: Move pi-heif to Optional Dependencies

The pi-heif package is imported within a try/except block (_pipeline.py:46-49), indicating it's an optional feature for HEIF image format support. However, it's currently listed as a required dependency.

**Current code**:
```python
# src/ocrmypdf/_pipeline.py:46
try:
    from pi_heif import register_heif_opener
except ImportError:
    def register_heif_opener():
        """HEIF support not available."""
```

**Recommended change** in pyproject.toml:

```toml
[project]
dependencies = [
  # ... (remove pi-heif from here)
]

[project.optional-dependencies]
heif = ["pi-heif"]  # Add new optional dependency group
docs = [...]
test = [...]
watcher = [...]
webservice = [...]
```

**Benefits**:
- Reduces installation size for users who don't need HEIF support
- Aligns code behavior with dependency declaration
- Follows the comment in the current pyproject.toml: "# Heif image format - maintainers: if this is removed, it will NOT break"

### 3. LOW PRIORITY: Tighten Version Constraints

Some dependencies have very loose version constraints that could benefit from being more specific:

```toml
# Current
"packaging>=20"    # 20 is from 2020
"pluggy>=1"        # Very loose

# Recommended - based on actually tested versions
"packaging>=24",   # Align with what's currently tested
"pluggy>=1.6",     # Pin to tested minor version
```

This reduces the risk of incompatible versions being installed in the future.

### 4. Document Development Tool Requirements

Create or update documentation to specify minimum versions for development tools:

```markdown
## Development Requirements

- Python ≥3.10
- pip ≥25.3 (for security fixes)
- setuptools ≥78.1.1 (for security fixes)
```

### 5. Consider Dependency Lock Files

Currently, the project doesn't use a lock file (poetry.lock, Pipfile.lock, or requirements.txt). Consider:

- Using `pip-tools` with `requirements.txt` and `requirements.in`
- Or adopting `uv` (already used in CI) for lock file generation
- This ensures reproducible builds and easier security auditing

## Optional Dependencies Analysis

### Test Dependencies
All test dependencies appear current and necessary:
- pytest ecosystem (pytest, pytest-cov, pytest-xdist)
- coverage tools
- hypothesis for property-based testing
- reportlab for PDF generation in tests
- PyMuPDF for extended tests

**Recommendation**: No changes needed.

### Documentation Dependencies
- myst-parser ≥4.0.1
- sphinx, sphinx-issues, sphinx-rtd-theme

**Recommendation**: No changes needed.

### Watcher Dependencies
- watchdog ≥1.0.2
- typer-slim[standard]
- python-dotenv

**Recommendation**: No changes needed.

### Webservice Dependencies
- streamlit ≥1.41.0

**Recommendation**: No changes needed.

### Dev Dependencies (dependency-groups)
- mypy ≥1.13.0
- pymupdf ≥1.24.14
- streamlit-pdf-viewer ≥0.0.19
- streamlit ≥1.40.2
- ipykernel ≥6.29.5

**Recommendation**: No changes needed.

## Build System Dependencies

```toml
[build-system]
requires = ["hatchling", "hatch-vcs"]
build-backend = "hatchling.build"
```

**Status**: Current and appropriate. Hatchling is a modern, lightweight build backend.

**Recommendation**: No changes needed.

## Summary of Bloat Analysis

**Finding**: No unnecessary bloat detected.

- All 9 main dependencies are actively used in the source code
- Transitive dependencies are minimal and necessary
- Total dependency footprint is reasonable for a PDF processing tool
- Optional dependencies are properly separated

The only optimization is moving pi-heif to optional dependencies, which would reduce the base installation size slightly.

## Action Items

### Immediate (Security Critical)
1. ✅ Add `cryptography>=43.0.1` to dependencies in pyproject.toml
2. ✅ Move `pi-heif` to optional dependencies
3. Document minimum pip and setuptools versions for developers

### Short-term (Quality Improvements)
4. Tighten version constraints for packaging and pluggy
5. Consider adding a lock file mechanism for reproducible builds
6. Add automated dependency vulnerability scanning to CI/CD

### Long-term (Monitoring)
7. Set up automated dependency update notifications (e.g., Dependabot)
8. Schedule quarterly dependency audits
9. Monitor for new vulnerabilities in transitive dependencies

## Testing Recommendations

After implementing changes:

1. Test with minimum supported Python version (3.10)
2. Test with latest Python version (3.14)
3. Test optional HEIF functionality both with and without pi-heif installed
4. Run full test suite to ensure no regressions
5. Verify all security vulnerabilities are resolved: `pip-audit`

## Conclusion

OCRmyPDF has a well-maintained dependency tree with minimal bloat. The main concerns are:

1. **Security vulnerabilities** in transitive dependencies (cryptography) - easily fixed
2. **Misclassified optional dependency** (pi-heif) - should be moved to optional
3. **Loose version constraints** - could be tightened for better stability

All dependencies serve clear purposes and are actively used in the codebase. The project follows modern Python packaging standards with pyproject.toml and uses hatchling for builds.

**Overall Risk Assessment**: Medium (due to cryptography vulnerabilities)
**Overall Code Quality**: High (clean dependency management)
**Bloat Level**: Low (minimal unnecessary dependencies)
