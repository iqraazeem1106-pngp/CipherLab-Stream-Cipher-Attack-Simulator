🔐 CipherLab – Stream Cipher & Attack Simulator

An Interactive Cryptography Learning Platform Using Python

CipherLab is an educational cybersecurity project designed to demonstrate stream cipher encryption, decryption, and selected cryptographic attack concepts through an interactive web application.

🚀 Project Overview

The project explains how stream ciphers work using XOR operations and demonstrates why certain cryptographic practices, such as keystream reuse, create security vulnerabilities.

✨ Key Features

- Stream Cipher Encryption: Convert plaintext into ciphertext.
- Decryption: Recover original plaintext using the correct key and nonce.
- Key Generation: Generate random keys for demonstrations.
- Keystream Reuse Simulation: Understand the risks of reusing a keystream.
- Known-Plaintext Demonstration: Explore plaintext recovery in a controlled example.
- Brute-Force Simulation: Demonstrate a limited 1-byte XOR key search.
- Frequency Analysis: Analyze ciphertext byte frequencies.
- Interactive Dashboard: Explore cryptography concepts through a user-friendly interface.

🛠️ Technologies Used

- Python
- Streamlit
- Pandas
- Matplotlib
- SHA-256
- XOR Encryption

📂 Project Structure

CipherLab/
│
├── app.py
├── cipherlab/
│   ├── __init__.py
│   ├── cipher.py
│   └── attacks.py
│
├── tests/
│   └── test_cipher.py
│
├── requirements.txt
├── README.md
└── .gitignore

⚙️ Installation & Setup

Step 1: Clone the repository

git clone https://github.com/iqraazeem1106-pngp/CipherLab-Stream-Cipher-Attack-Simulator.git

Step 2: Open the project directory

cd CipherLab-Stream-Cipher-Attack-Simulator

Step 3: Install dependencies

pip install -r requirements.txt

Step 4: Run the application

streamlit run app.py

🧪 Run Tests

Run automated tests using:

python -m unittest discover -s tests -v

🎯 Learning Objectives

- Understand stream cipher architecture.
- Learn the XOR encryption technique.
- Understand plaintext, ciphertext, keys, nonces, and keystreams.
- Explore common cryptographic weaknesses.
- Understand the importance of secure key and nonce management.
- Develop practical knowledge of cryptography using Python.

🔒 Security Disclaimer

This project is developed strictly for educational purposes.

The implemented SHA-256-based keystream construction is a simplified teaching example, not a standardized or security-audited encryption algorithm.

It does not provide authentication or integrity protection and must not be used to protect sensitive or real-world data.

All attack demonstrations are restricted to toy examples generated within the application.

👩‍💻 Author

Iqra Azeem

BS Mathematics | Machine Learning & Python Enthusiast

⭐ Acknowledgement

Developed as an educational project to explore cryptography, stream ciphers, and cybersecurity concepts using Python.

---

If you find this project useful, consider giving it a ⭐ on GitHub!
