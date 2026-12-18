# Latihan CI/CD

Repository latihan automasi CI/CD menggunakan pre-commit, Ruff, Black, pytest, dan GitHub Actions.

## Menjalankan Lint dan Test Secara Lokal
1. Aktifkan virtual environment: `source venv/Scripts/activate`
2. Lint: `ruff check .`
3. Format check: `black --check .`
4. Test & coverage: `pytest --cov=. --cov-report=term-missing --cov-fail-under=80`

## Ringkasan Pipeline CI
Workflow `.github/workflows/ci.yml` berjalan otomatis pada `push` dan `pull_request` ke branch `main` dengan tahapan:
1. Checkout repo & setup Python 3.11
2. Install dependensi dari `requirements.txt`
3. Lint kode dengan Ruff
4. Cek format kode dengan Black
5. Menjalankan unit test dan coverage gate dengan pytest

## Threshold Coverage
Batas minimum coverage ditetapkan **80%** (`--cov-fail-under=80`).
