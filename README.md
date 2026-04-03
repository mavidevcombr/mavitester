# MAVITester

**Agente autonomo de testes de QA para aplicacoes web e APIs, powered by AI.**

Desenvolvido por [MAVIDev](https://mavidev.com.br)

---

## O que e o MAVITester?

O MAVITester recebe um roteiro de testes (Markdown, YAML, JSON ou Gherkin), abre um browser real, e executa os cenarios de forma autonoma usando modelos de IA. Gera relatorios detalhados em Markdown e PDF com screenshots como evidencia.

### 3 Agentes Especializados

| Agente | O que faz |
|--------|-----------|
| **Funcional** | Testa a aplicacao como um humano: navega, clica, preenche forms, valida resultados |
| **Seguranca** | Scan OWASP: headers, XSS, SQL injection, ZAP, Nuclei, CVSS scoring |
| **Performance** | Core Web Vitals (LCP, FCP, CLS, TTFB), analise de requests, benchmarks |

### Multi-LLM

| Provider | Modelos |
|----------|---------|
| OpenAI | GPT-5.4, GPT-5.4 mini, GPT-5.4 nano |
| Google | Gemini 2.5 Flash, Gemini 2.5 Pro |
| Z.ai | GLM-5.1, GLM-5, GLM-4.7 |

### Relatorios

- Markdown detalhado com screenshots inline
- PDF profissional com layout colorido
- SARIF 2.1.0 para integracao com GitHub Security

---

## Download

Baixe a versao mais recente na pagina de [Releases](https://github.com/mavidevcombr/mavitester/releases).

| Plataforma | Arquivo | Como instalar |
|-----------|---------|---------------|
| **Windows** | `MAVITester-x.x.x-win-x64.zip` | Extrair e rodar `MAVITester.exe` |
| **Linux AppImage** | `MAVITester-x.x.x.AppImage` | `chmod +x MAVITester-x.x.x.AppImage && ./MAVITester-x.x.x.AppImage` |
| **Linux .deb** | `mavitester_x.x.x_amd64.deb` | `sudo dpkg -i mavitester_x.x.x_amd64.deb` |

---

## Requisitos

- **API Key** de pelo menos 1 provider LLM (OpenAI, Google Gemini, ou Z.ai)
- **Docker** (para o agente de seguranca com OWASP ZAP)
- **Node.js >= 20** (apenas para a versao CLI)

## Quick Start

1. Baixe o instalador para sua plataforma
2. Execute o MAVITester
3. Na aba **Settings**, configure sua API key
4. Na aba **Setup**, selecione o roteiro de testes e a URL da aplicacao
5. Marque os agentes desejados (Funcional, Seguranca, Performance)
6. Clique **Start Testing**

## Screenshots

### Tela de Setup
Selecione o roteiro, URL, credenciais, agentes e modelo LLM.

### Tela de Execucao
Acompanhe em tempo real: progress bar, test cases, activity log.

### Tela de Resultados
Veja o resumo: testes funcionais, findings de seguranca, metricas de performance.

### Tela de Settings
Configure API keys, modelo default, e status das dependencias.

---

## Formato do Roteiro de Testes

O MAVITester aceita qualquer Markdown razoavel:

```markdown
# Roteiro de QA — Minha Aplicacao

## Pre-requisitos
- App rodando em http://localhost:3000
- Login: admin / senha123

## TC-001: Login com credenciais validas

| # | Acao | Resultado Esperado |
|---|------|--------------------|
| 1 | Navegar para /login | Pagina de login carrega |
| 2 | Preencher email com "admin@test.com" | Campo preenchido |
| 3 | Preencher senha com "senha123" | Campo preenchido |
| 4 | Clicar em "Entrar" | Redireciona para dashboard |
```

Tambem aceita YAML, JSON e Gherkin (`.feature`).

---

## Versao CLI (Terminal)

Para desenvolvedores que preferem a linha de comando:

```bash
# Instalar
git clone https://github.com/mavidevcombr/mavitester.git
cd mavitester
pnpm install && pnpm build

# Executar
pnpm cli run \
  --plan roteiro-qa.md \
  --url https://app.example.com \
  --agents functional,security,performance \
  --model openai/gpt-5.4-mini
```

---

## Suporte

- Issues: [GitHub Issues](https://github.com/mavidevcombr/mavitester/issues)
- Email: contato@mavidev.com.br
- WhatsApp: [+55 11 98460-1699](https://wa.me/5511984601699)

## Licenca

Proprietario — MAVIDev © 2026. Todos os direitos reservados.
