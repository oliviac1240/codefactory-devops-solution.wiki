# 🚀 CodeFactory Solutions - Documentação Técnica

## 1. Visão Geral
Microsserviço de gestão de projetos desenvolvido em Node.js com Express, empacotado em container Docker e validado com testes automatizados (Jest/Supertest).

## 2. Estratégia de Branching (Git Flow)
* `main`: Versão estável em produção.
* `develop`: Branch principal de desenvolvimento e integração contínua.
* `feature/*`: Novas funcionalidades isoladas antes da abertura de Pull Requests.

## 3. Pipeline de Integração Contínua (CI)
Automatizada via GitHub Actions a cada push e pull request:
- Checkout do repositório
- Configuração do Node.js 18
- Resolução de dependências (`npm ci`)
- Execução dos testes unitários e de integração (`npm test`)
- Validação do build da imagem Docker (`docker build`)
