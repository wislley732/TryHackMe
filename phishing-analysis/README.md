# 🎣 TryHackMe — Phishing Analysis

Registo de notas e fundamentos práticos abordados na sala **Phishing Analysis** do TryHackMe, com foco na análise, investigação e defesa contra e-mails de phishing em cenários reais utilizando diversas técnicas[cite: 19].

## 📌 Conceitos Principais

- **Análise de Cabeçalhos de E-mail (*Email Headers*):** inspeção de campos como `From`, `Return-Path`, `Reply-To`, `Received` e resultados de autenticação (**SPF**, **DKIM** e **DMARC**) para verificar a origem real e detetar *spoofing*.
- **Inspeção de Links e URLs:** análise segura de hiperligações encurtadas, redirecionamentos e domínios maliciosos (*typosquatting* / homógrafos) antes de qualquer interação.
- **Análise de Anexos e Payloads:** verificação de extensões suspeitas, *hashes* de ficheiros e execução em ambiente controlado (*sandbox*) para identificar malware ou documentos armadilhados.
- **Engenharia Social e Defesa:** reconhecimento de táticas de urgência, autoridade e medo, além da aplicação de boas práticas de triagem, bloqueio de indicadores e reporte no SOC.

## 🛠️ Prática

- Investigação de tentativas reais de phishing em ambiente de laboratório para extrair indicadores de compromisso (IoCs), validar a autenticidade de mensagens e apoiar a resposta defensiva.
