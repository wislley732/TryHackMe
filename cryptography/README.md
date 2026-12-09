# 🔐 TryHackMe — Module 6: Cryptography

Registo de notas e fundamentos práticos abordados no **Módulo 6 (Cryptography)** do TryHackMe.

## 📌 Conceitos Principais

- **Plaintext vs. Ciphertext:** transformação de texto legível (*plaintext*) em texto cifrado (*ciphertext*) através de chaves e algoritmos, bem como o processo inverso (*decryption*).
- **Cifras Clássicas e Substituição:** deslocamentos de caracteres no alfabeto (como a **Cifra de César** / rotações *ROT-N*) e análise de padrões/rotações.
- **Operações Bitwise e Matemáticas em Criptografia:**
  - **XOR ($\oplus$):** operação lógica bit a bit onde bits iguais resultam em `0` e bits diferentes resultam em `1` (muito usada em cifras de fluxo, máscaras e primitivas criptográficas).
  - **Módulo (`%`):** resto da divisão inteira, essencial em aritmética modular e algoritmos criptográficos.
- **Criptografia Simétrica vs. Assimétrica & Hashing:** distinção entre chaves partilhadas, pares de chaves (*pública/privada*) e funções de resumo criptográfico (*hash*) para verificação de integridade.

## 🛠️ Prática

- Resolução de desafios de cifras clássicas e operações lógicas/matemáticas aplicadas a criptografia em laboratório.
