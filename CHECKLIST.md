# Check-List Técnico — Projeto Hub

## ✅ Duplicações Removidas

- ✓ **Footer `<resources>`** → Convertido em página separada `/pages/recursos.html`
- ✓ **Links repetidos em cards** → Consolidados; cada produto tem link único
- ✓ **Estilos redundantes** → Reorganizados com variáveis CSS reutilizáveis

---

## ✅ Dark/Light Mode com Tema Marinho

### Dark Mode (Padrão)
- Cores costeiras escuras: azul marinho profundo, turquesa
- Gradientes que remetem a águas profundas
- Acentos em turquesa (`#7de2d1`) e azul claro (`#baf6ff`)

### Light Mode (Novo)
- **Fundo Costeiro:** Degradê de branco → azul-claro (representando areia → mar)
- **Algas:** Verde-azulado suave (`#00a78a`)
- **Correntes Marinhas:** Linhas e padrões em azul translúcido
- **Ondulações:** Animações sutis em produtos (float animation)
- **Invertebrados/Vertebrados:** Cores quentes (laranja/ouro) para destaque

### Toggle Theme
- Botão fixo no canto superior direito (☀️ / 🌙)
- Salva preferência em `localStorage`
- Transição suave entre temas (600ms)

---

## ✅ Produto Funcional: App de Levantamento

**Arquivo:** `pages/app-levantamento.html`

### Funcionalidades
- **Formulário:** Registra espécie, tipo, local, data, profundidade, observações
- **Storage Local:** Dados persistem em `localStorage` do navegador
- **Estatísticas ao vivo:** Total de registros, espécies únicas, locais visitados
- **Cards de Registro:** Visualização em grid dos dados capturados
- **Exportação CSV:** Botão para download de dados em planilha
- **Limpeza de Dados:** Remover todos os registros com confirmação
- **Dark/Light Mode:** Integrado ao sistema de tema da plataforma

### Tipos de Organismo
- Alga
- Macrófita
- Invertebrado
- Vertebrado
- Outro

---

## 📁 Estrutura de Arquivos

```
projeto-hub/
├── index.html                    # Landing page (Bento Grid)
├── styles.css                    # Estilos com dark/light mode
├── README.md                     # Instruções de deploy
├── product-template.html         # Template reutilizável
├── assets/
│   └── icons/
│       ├── presentation.svg
│       └── legal.svg
└── pages/
    ├── apresentacao_macrofitas.html
    ├── termo_conduta.html
    ├── recursos.html             # Todos os links (ex-footer)
    └── app-levantamento.html     # APP FUNCIONAL NOVO
```

---

## 🔗 Cards Atualizados (Landing Page)

### Biodiversidade e Taxonomia Marinha
1. Cladograma Interativo de Macrófitas
2. Fitobentos das Ilhas Costeiras de SC
3. Macrófitas Marinhas das Baías (SC)
4. Protótipo Temporal de Macroalgas
11. Apresentação — Macrofitas (card dedicado)

### Tecnologias e Protocolos de Campo
5. Operações de Drones em Costões
6. HydroColor & Turbidez
7. Integração de Dados

### Gestão Institucional e Extensão
8. Instituto Olokun
9. Protótipo Armação
10. Tutorial LAFIC
12. Termo de Conduta — Protótipo Armação (card dedicado)

### ✨ Produto Funcional
**APP:** App de Levantamento — Biodiversidade Marinha (novo)

---

## 📋 Próximos Passos Sugeridos

- [ ] Testar app no navegador e em mobile
- [ ] Adicionar exportação em JSON
- [ ] Integrar mapa (Leaflet) para visualizar locais
- [ ] Adicionar fotos/attachments aos registros
- [ ] Sincronizar dados com API backend
- [ ] Deploy no GitHub Pages (`gh-pages` branch)

---

## 🚀 Deploy no GitHub Pages

1. Crie um repositório em `github.com/seu-usuario/projeto-hub`
2. Faça push do conteúdo
3. Vá em **Settings → Pages** e configure:
   - Source: `main` branch
   - Folder: `/ (root)`
4. URL pública: `https://seu-usuario.github.io/projeto-hub/`

---

**Última atualização:** 19 de maio de 2026  
**Versão:** 1.0 (Inicial com tema marinho criativo)
