# NEURASEC – Password Strength Checker

NEURASEC is a Python-based password security tool designed to evaluate password strength and provide security recommendations.

## Features

- Password strength analysis
- Password entropy calculation
- Common password pattern detection
- Password security recommendations
- Secure password generation
- Command-line interface (CLI)
- Automated testing using Pytest

## Project Structure

```text
NEURASEC/
├── cli.py
├── config.py
├── core/
│   ├── analyzer.py
│   ├── entropy.py
│   ├── password_generator.py
│   ├── pattern_detector.py
│   └── recommendation.py
├── tests/
│   ├── test_analyzer.py
│   ├── test_generator.py
│   └── test_recommendation.py
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation

Clone the repository:

```bash
git clone https://github.com/pithavavm/NEURASEC.git
```

Navigate into the project:

```bash
cd NEURASEC
```

Create a virtual environment:

```bash
python3 -m venv venv
```

Activate it:

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Usage

Run the application:

```bash
python cli.py
```

## Testing

Run automated tests:

```bash
pytest
```

## Technologies Used

- Python
- Pytest
- Python Security Libraries

## Author

Pithava Vishvam M.

## Disclaimer

This project is developed for educational purposes and password security awareness.
