# miniguia-estudos-notebooklm
# Caderno Temático: Desenvolvimento Web Moderno com Node.js e JS

Este repositório foi criado como parte de um desafio prático na **DIO (Digital Innovation One)**, utilizando o **NotebookLM** como ferramenta de aprendizagem ativa, curadoria de conteúdo e pesquisa orientada por Inteligência Artificial.

---

## 🎯 Contexto e Objetivos

O objetivo deste projeto é explorar conceitos fundamentais do ecossistema Node.js e JavaScript moderno, como a transição entre sistemas de módulos (CommonJS vs ES Modules), execução assíncrona e integração de APIs. 

A meta final é consolidar um material de consulta rápida e reutilizável para estudos futuros.

---

## 📚 Curadoria de Fontes

Para alimentar a base de conhecimento do NotebookLM, foram selecionadas as seguintes fontes oficiais e abertas:

1. **Documentação Node.js (Modules):** `https://nodejs.org/api/esm.html`
2. **MDN Web Docs (JavaScript Assíncrono):** `https://developer.mozilla.org/pt-BR/docs/Learn/JavaScript/Asynchronous`
3. **Documentação Express.js (Installing):** `https://expressjs.com/pt-br/starter/installing.html`
4. **MDN Web Docs (Trabalhando com JSON):** `https://developer.mozilla.org/pt-BR/docs/Learn/JavaScript/Objects/JSON`

---

## 🛠️ Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Durante o processo de estudo, foram testadas diferentes abordagens de perguntas (*prompts*) para avaliar a precisão da IA no NotebookLM:

### Teste 1: Prompt Simples (Genérico)
* **Pergunta:** `O que é "type": "module" e para que serve?`
* **Resultado:** A IA explicou de forma geral que se trata de uma configuração no `package.json` para ativar o uso de ES Modules (`import/export`), mas a resposta veio em formato simples de texto sem comparações visuais.

### Teste 2: Prompt Refinado (Instruído)
* **Pergunta:** `Explique de forma objetiva a diferença entre ES Modules ("type": "module") e CommonJS no Node.js. Crie uma tabela comparando os dois e inclua um pequeno exemplo de código de importação/exportação para cada formato com base nas fontes.`
* **Resultado:** A IA gerou uma resposta muito superior, fornecendo uma tabela comparativa estruturada destacando sintaxes (`import` vs `require`), variáveis de arquivo (`__dirname` / `__filename`) e exemplos claros de exportação/importação para ambos os padrões.

---

## 📖 Miniguia de Estudo

### Resumo: ES Modules vs CommonJS

| Característica | ES Modules (`"type": "module"`) | CommonJS (Padrão Antigo) |
| :--- | :--- | :--- |
| **Sintaxe de Importação** | `import express from 'express';` | `const express = require('express');` |
| **Sintaxe de Exportação** | `export default app;` ou `export const x = 1;` | `module.exports = app;` |
| **Variáveis Globais** | Substituído por `import.meta.dirname` / `import.meta.filename` | Possui `__dirname` e `__filename` |
| **Carregamento** | Assíncrono / Estático | Síncrono |

---

### 💡 Prompts Reutilizáveis para Revisão Futura

Se quiser revisar este conteúdo no futuro usando uma IA, utilize estes *prompts*:

* **Para entender sintaxes:** `"Mostre como converter um arquivo Node.js que usa CommonJS (require/module.exports) para ES Modules (import/export)."`
* **Para resolver erros comuns:** `"Estou tentando usar __dirname em um projeto Node.js com 'type': 'module' e recebendo um erro. Como posso resolver isso usando import.meta.url?"`
