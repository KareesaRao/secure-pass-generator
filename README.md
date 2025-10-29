\# Secure Password Generator



A command-line tool for generating cryptographically secure passwords, built with Python. This project was created as a cybersecurity utility, prioritizing security best practices.



\## Why "Secure"?



This tool is built for security-conscious users. Unlike simple generators, it:

\* \*\*Uses the `secrets` module:\*\* Employs Python's `secrets` module for generating cryptographically strong random numbers, instead of the non-secure `random` module.

\* \*\*Guarantees Complexity:\*\* The generator ensures that at least one character from each specified set (uppercase, lowercase, digits, symbols) is included.

\* \*\*Calculates Entropy:\*\* After generation, the tool calculates and displays the password's entropy in bits, giving a clear, mathematical measure of its strength.



\## Features

\* Generate passwords of any length.

\* Customize character sets (include/exclude uppercase, lowercase, digits, symbols).

\* Automatically copies the generated password to the clipboard.

\* Reports the password's entropy (strength).



\## Installation



1\.  Clone the repository:

&nbsp;   ```bash

&nbsp;   git clone \[https://github.com/KareesaRao/secure-pass-generator.git](https://github.com/KareesaRao/secure-pass-generator.git)

&nbsp;   cd secure-pass-generator

&nbsp;   ```



2\.  Create and activate a virtual environment:

&nbsp;   ```bash

&nbsp;   # On Windows

&nbsp;   python -m venv venv

&nbsp;   .\\venv\\Scripts\\activate

&nbsp;   ```



3\.  Install dependencies:

&nbsp;   ```bash

&nbsp;   pip install -r requirements.txt

&nbsp;   ```



\## Usage



The tool is run from the command line.



\*\*Default (16-character password with all character sets):\*\*

```bash

python pass\_gen.py

