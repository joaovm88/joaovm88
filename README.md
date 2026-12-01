<h1 align="center">Olá! 👋</h1>
<p align="center">
  <b>Advogado & Desenvolvedor Python · Legal Tech · IA aplicada ao Direito</b><br/>
  Construo sistemas que transformam autos judiciais em dados estruturados e verificáveis, com RAG, LLMs e busca híbrida.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/jvmadv/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
</p>

---

## 👨‍⚖️ Sobre mim
- ⚖️ **Advogado** que programa: conheço o problema de negócio por dentro (processos, peças, planilhas de análise) e escrevo o software que o resolve.
- 🎓 Cursando **Análise e Desenvolvimento de Sistemas na FIAP**.
- 🤖 Foco em **IA generativa aplicada**: extração estruturada com LLMs, RAG e citação verificável da fonte.
- 🔎 Interesse em **busca híbrida** (lexical + vetorial), processamento assíncrono e arquitetura de sistemas.
- 💬 Aberto a oportunidades em **Legal Tech, IA/LLM Engineering e Back-end Python**.

## 🛠️ Stack

**Linguagens & back-end**<br/>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

**IA & dados**<br/>
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Anthropic Claude](https://img.shields.io/badge/Anthropic%20Claude-191919?style=flat-square&logo=anthropic&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white)
![Tesseract OCR](https://img.shields.io/badge/Tesseract%20OCR-5A5A5A?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-busca%20h%C3%ADbrida-1f6feb?style=flat-square)

**Infra & qualidade**<br/>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## 🚀 Projeto em destaque

### ⚖️ [Extração de Dados Processuais](https://github.com/joaovm88/extracao-de-dados-processuais)
Plataforma que lê os PDFs de processos judiciais (eproc/PJe, inclusive digitalizações antigas) e preenche automaticamente a planilha de relatório do analista: partes, valores, garantias, bens e andamentos, **com a citação da página de origem conferida contra o PDF**.

- API **FastAPI** → fila **Redis** → **workers** assíncronos escaláveis
- **OCR** com Tesseract e detecção de camada de texto corrompida
- **Busca híbrida** no Elasticsearch (lexical + vetorial) para montar o contexto do LLM
- Extração com **Gemini ou Claude** em JSON restrito a schema, validação de listas fechadas e revisão humana
- Exporta `.xlsx` no layout da planilha do próprio caso · 52 testes automatizados com CI no GitHub Actions · Docker Compose

`Python` `FastAPI` `Redis` `Elasticsearch` `LLM` `RAG` `OCR` `Docker`

## 📚 Estudando agora
- Avaliação de LLMs (métricas de extração, *golden sets*, regressão de prompts)
- Embeddings para busca semântica em português jurídico
- Engenharia de software e arquitetura de sistemas

## 📊 Estatísticas

<p align="center">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=joaovm88&show_icons=true&hide_border=true" alt="Estatísticas do GitHub"/>
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=joaovm88&layout=compact&hide_border=true" alt="Linguagens mais usadas"/>
</p>

## 📫 Contato
Vamos conversar sobre Legal Tech, IA ou oportunidades: [LinkedIn](https://www.linkedin.com/in/jvmadv/).
