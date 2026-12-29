# ⚡ Horaquytsume versão 3.0 — Hub de APIs, Prompts & Combinações de IA

![Status](https://img.shields.io/badge/vers%C3%A3o-3.0-6366f1?style=for-the-badge)
![APIs](https://img.shields.io/badge/APIs-108%20verificadas-10b981?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-342%20interativos-3b82f6?style=for-the-badge)
![Combos](https://img.shields.io/badge/Combina%C3%A7%C3%B5es-12%20receitas-f59e0b?style=for-the-badge)
![Zero Build](https://img.shields.io/badge/Arquitetura-Single--File%20HTML-0f172a?style=for-the-badge)

**Horaquytsume versão 3.0** é um hub completo em português, gratuito, sem login e 100% pronto para **GitHub Pages**, reunindo em um único arquivo `index.html` as principais **APIs globais e locais de Inteligência Artificial**, **prompts personalizáveis**, **combinações prontas de API + Prompt**, **guias passo a passo** e uma **auditoria verificada de servidores por continente e profissionais de IA**.

> 🔗 **Repositório:** `Horaquytsume/horaquytsume-hub-ia-v3`  
> 🌐 **GitHub Pages:** `https://horaquytsume.github.io/horaquytsume-hub-ia-v3/`

---

## ✨ O que existe dentro do Hub

| Módulo | Quantidade | O que o usuário consegue fazer |
| :--- | :---: | :--- |
| **⚡ Melhores Combinações (API + Prompt)** | **12 receitas** | Escolher o objetivo (Custo Zero, Código, RAG, JSON, Segurança, Voz, Estudos), ver *por que a dupla melhora a IA* e abrir o prompt, o código da API ou copiar a receita completa em 1 clique. |
| **🔌 Diretório Completo de APIs** | **108 APIs** | Explorar 15 APIs oficiais + 93 OSS/Dev/MCP/Cloud/Globais com logos reais (e fallback SVG offline), classificação de custo atualizada (dez/2026), snippets prontos em **Python e cURL** e **passo a passo de 4 etapas** em cada card. |
| **📝 Biblioteca de Prompts** | **342 prompts** | Filtrar por 10 categorias ou por IA recomendada, preencher `[variáveis]` dinamicamente no modal **Personalizar**, ver técnicas de eficiência aplicadas e consultar o **passo a passo** direto no card ou no modal. |
| **🤖 Agentes & Bots Inteligentes** | **5 agentes** | Guias práticos + prompts mestres personalizáveis e roteiro de ativação em 3 passos para **Manus**, **Zapia**, **Toqi**, **Teamily AI** e **Muse**. |
| **🌍 Servidores de IA Fora do Brasil** | **17 servidores** | Mapa auditado por continente (**6 Ásia**, **3 Europa**, **3 África**, **5 Américas fora do Brasil**) com endpoints verificados, modelos flagship e salto direto para o código + passo a passo. |
| **🧠 Profissionais & Engenheiros de IA** | **20 perfis** | Diretório verificado (**10 Brasil** + **10 Internacional**) filtrável por região e por plataforma confirmada (**Instagram**, **TikTok**, **Facebook**, **GitHub**, **YouTube** e sites oficiais). |

---

## 🌍 Cobertura Global de Servidores Auditados (Fora do Brasil)

- **🌏 Ásia (6):** SiliconFlow, Z.ai / Zhipu GLM (`GLM-4.7-Flash` 200K grátis), Moonshot AI / Kimi, Upstage AI (Solar), Sarvam AI (Índia) e MiniMax.
- **🇪🇺 Europa (3):** Nebius Token Factory (Países Baixos/UE), IONOS AI Model Hub (Alemanha — GDPR/ISO 27001/BSI C5) e Berget AI (Suécia — soberano UE com €5 grátis).
- **🌍 África (3):** Lelapa AI / Vulavula (África do Sul — 100 chamadas/mês grátis sem cartão), Sunbird AI (Uganda — 67 línguas africanas) e Intron Health / Sahara (Nigéria — 300+ sotaques africanos).
- **🌎 Américas fora do Brasil (5):** Cerebras Inference (>2.000 tok/s), SambaNova Cloud (**free tier permanente sem cartão** de 200K tok/dia/modelo), Hyperbolic Inference, Replicate e RunPod Serverless.

---

## 🧭 Recursos de Experiência & Produtividade

- **Zero dependências / Zero build:** basta abrir o `index.html` no navegador ou subir no GitHub Pages.
- **Busca unificada em tempo real:** pesquisa simultaneamente nas **108 APIs**, **342 prompts**, **12 combinações**, **17 servidores globais** e **20 profissionais**.
- **Navegação mobile-first:** barra flutuante inferior (`Tudo`, `Prompts`, `APIs`, `Global`, `GitHub`), menu lateral rápido e tema **Claro / Escuro** persistido em `localStorage`.
- **Favoritos e Backup JSON:** salve suas APIs e prompts favoritos localmente e exporte toda a base (`apis`, `prompts`, `professionals`, `combos`) em um único arquivo `horaquytsume-hub-ia-v3-prompts.json`.

---

## 🚀 Como publicar no GitHub Pages (3 passos)

1. Faça commit dos arquivos `index.html` e `README.md` na branch `main` do repositório `Horaquytsume/horaquytsume-hub-ia-v3`:
   ```bash
   git add index.html README.md
   git commit -m "feat: publicar Horaquytsume v3.0 (108 APIs, 342 prompts, 12 combos e auditoria global)"
   git push origin main
   ```
2. No GitHub, abra **Settings → Pages**.
3. Em **Build and deployment**, selecione **Deploy from a branch**, escolha **`main`** e pasta **`/ (root)`**, e clique em **Save**.

Em cerca de 1 a 2 minutos o site estará no ar em `https://horaquytsume.github.io/horaquytsume-hub-ia-v3/`.

---

## 🔍 Transparência & Critério de Auditoria

- Todos os endpoints, preços, cotas gratuitas e perfis sociais listados no hub foram verificados em documentação oficial, repositórios GitHub, canais oficiais e consoles públicos em **dezembro de 2026**.
- Serviços comunitários ou não oficiais aparecem claramente marcados com aviso de segurança (uso recomendado apenas para estudo e protótipos — nunca envie dados sensíveis ou credenciais).
- Preços e cotas de provedores de IA mudam com frequência; cada card traz link direto para a documentação oficial (**Docs**) e painel (**Console**) para conferência imediata.

---

## 📂 Estrutura do Repositório

```text
horaquytsume-hub-ia-v3/
├── index.html   # Aplicação completa autossuficiente (HTML + CSS + JS + assets embutidos)
└── README.md    # Documentação oficial do projeto
```

---

Desenvolvido por **Horaquytsume**. Uso livre para estudo, prototipagem e produtividade com IA.
