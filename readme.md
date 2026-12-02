# 🎮 Catálogo & Dashboard de Backlog — Nintendo Switch

Dashboard web **Local-First** (zero dependências, sem necessidade de servidor ou instalação) desenvolvido para catalogar, filtrar e gerenciar o backlog de jogos de Nintendo Switch diretamente a partir de um diretório local.

🔗 **[Acesse o Dashboard ao vivo aqui](https://github.io)**

![Preview do Dashboard](preview.png)

---

## 🎯 Contexto & Decisão Arquitetural

### O Problema
Gerenciar uma biblioteca local crescente de jogos (`.nsp`, `.nsz`, `.xci`), cruzando metadados como gênero, tempo estimado de conclusão e status de progresso, sem depender de planilhas manuais desatualizadas ou serviços pagos em nuvem.

### O Pivô Técnico (Trade-offs)
1. **Abordagem Inicial (Descartada):** Integração via script local (PowerShell) + Webhook no Google Apps Script / Google Sheets. Apresentou atrito de latência, dependência de rede externa, políticas de proxy e risco de exposição desnecessária de dados locais.
2. **Solução Adotada (Atual):** Aplicação **Single-File Web App** (`HTML5` + `CSS3` + `Vanilla JS`) executada localmente no navegador, utilizando a **File System Access API** para leitura direta do diretório e **LocalStorage** para persistência instantânea.

### Benefícios da Arquitetura Escolhida
* **Privacidade by Design:** Nenhum dado de arquivo ou hábito de uso trafega pela internet.
* **Custo Zero de Infraestrutura:** Arquitetura 100% estática (*Serverless / Client-Side*).
* **Portabilidade:** Funciona offline em qualquer máquina moderna com navegador baseado em Chromium.

---

## ✨ Funcionalidades Principais

* **Sincronização Direta de Diretório:** Leitura automática de arquivos e subpastas locais via `window.showDirectoryPicker()`, com higienização de nomes via Regex para remoção de tags técnicas (`[NSZ]`, `[NSP]`, etc.).
* **Extração Recursiva de Metadados:** Captura automática da data real de adição do arquivo (`lastModified`), ignorando arquivos ocultos de sistema (`desktop.ini`, `Thumbs.db`).
* **Filtros Dinâmicos Multi-Seleção:** Geração automática de etiquetas (`chips`) a partir dos gêneros cadastrados, organizados em menu lateral colapsável com rolagem independente.
* **Ordenação Inteligente:** Ordenação bidirecional (`▲` / `▼`) em todas as colunas, incluindo parser numérico para duração em horas e ordenação cronológica por data.
* **Indicador de Novidades:** Tag visual automática (`NOVO`) calculada dinamicamente para títulos adicionados nos últimos 15 dias.
* **Edição Inline & Exportação:** Atualização instantânea de status (*Pendente, Jogando, Zerado, Dropado*) e exportação para `.csv` compatível com Excel.

---

## 🛠️ Stack Tecnológica

* **Core:** HTML5, CSS3 (Grid Layout, Flexbox, Custom Scrollbars, `<details>` nativo), JavaScript (ES6+).
* **APIs Nativas do Navegador:** `File System Access API`, `Web Storage API (localStorage)`, `Blob API`.

---

## 🚀 Como Executar

1. Acesse a [versão online pelo GitHub Pages](https://github.io) ou baixe o arquivo `index.html`.
2. Abra em um navegador baseado em Chromium (**Google Chrome**, **Microsoft Edge** ou **Brave**).
3. Clique em **📂 Sincronizar Pasta**, selecione o diretório local e autorize a leitura.

---

## 👨‍💻 Autor

Desenvolvido por **Deiverson Merlo** — Gerente de Projetos de TI  
🔗 [GitHub](https://github.com) | 💼 [LinkedIn](https://www.linkedin.com/in/deiverson-merlo/)
