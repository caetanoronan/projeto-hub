# Metodologia orientada a erros e recomendações — Novo produto

## Objetivo
Documento curto e acionável que descreve onde erramos, onde acertamos e recomendações práticas para criar a nova apresentação/produto sem repetir problemas anteriores.

---

## Resumo executivo
- Problema principal: mudanças globais de CSS (seletor `:root`) introduziram regressões visuais em páginas já prontas.
- Ação tomada: backup automático (`styles.css.pre-lightfix.backup`) e rollback parcial; validação de tema feita com páginas de teste.
- Próximo passo sugerido: criar a nova apresentação em pasta separada, seguir fluxo de desenvolvimento com branches, testes de contraste e checklist de deploy.

---

## Metodologia (orientada a erros)
1. Identificar e isolar
   - Reproduza o problema em um ambiente de teste (arquivo estático ou branch). Capture um screenshot antes/depois.
2. Fazer backup e trabalhar em branch
   - Sempre criar backup automático e trabalhar em branch (`feature/apresentacao-nova`).
3. Corrigir de forma minimalista
   - Fazer alterações pontuais e testá-las localmente em todas as páginas críticas.
4. Validar acessibilidade
   - Rodar checagem de contraste (WCAG AA) para títulos, botões e inputs.
5. Testes visuais simples
   - Screenshots de hero, cards, formulários e iframes em desktop/tablet/mobile.
6. Revisão e merge
   - Quando aprovado, merge em `main` com commit claro; manter tag/versão.

---

## Onde erramos (detalhado)
- Mudança global de CSS: o seletor `:root` foi alterado/removido e variáveis temáticas passaram a aplicar em contextos inesperados, alterando a aparência das páginas.
- Teste em produção insuficiente: foi criado e usado um arquivo de teste sem limpar ou avisar, o que gerou múltiplas variações abertas no navegador.
- Dependência de cores translúcidas no modo claro: cores com alpha reduziram contraste em muitos elementos.
- Falta de cadeia de backups/branches explícita antes de alterações críticas.

---

## Onde acertamos
- Implementamos sistema de temas (`data-theme`) e persistência em `localStorage`.
- Criamos um app funcional (`app-levantamento.html`) com persistência e export CSV — prova de conceito completa.
- Movimentamos links duplicados para `pages/recursos.html` reduzindo duplicação no `index.html`.
- Documentação mínima (`README.md` e `CHECKLIST.md`) já existente para deploy.

---

## Recomendações imediatas (curto prazo)
- Restaurar o visual estável (feito): manter backup seguro.
- Criar branch para `apresentacao-nova` e copiar arquivos base: `index.html` (somente estrutura) + `styles.css` (cópia limpa) + assets.
- Substituir cores translúcidas por cores sólidas no modo claro; garantir contraste >= 4.5:1 para texto normal.
- Adicionar script de inicialização que aplica `data-theme` com fallback seguro:
  - verificar `localStorage` antes de usar `:root` genérico.
- Remover arquivos de teste do diretório raiz antes do deploy (ex.: `test-light-mode.html`).

---

## Recomendações de processo (médio prazo)
- Fluxo Git: branch por recurso, PR com screenshots e checklist (incluindo contraste e acessibilidade).
- Automatizar checagem de contraste (axe, pa11y, ou npm package `accessibility` simples).
- Criar template `apresentacao-template/` com componentes: `hero`, `bento-grid`, `card`, `panel`, `form`.
- Definir paleta final do tema marinho e variáveis CSS documentadas no topo de `styles.css`.

---

## Checklist rápido antes de publicar a nova apresentação
- [ ] Branch `feature/apresentacao-nova` criada
- [ ] Backup do `styles.css` original salvo
- [ ] Contraste verificado para título, corpo e botões (WCAG AA)
- [ ] Testes em desktop/tablet/mobile (1080px, 720px, 360px)
- [ ] Iframes validados (apresentação, termo) sem estilos quebrados
- [ ] `test-*` e arquivos temporários removidos

---

## Links organizados para o novo produto
Abaixo organizo os links já integrados no projeto; você pode copiar direto para a nova apresentação.

**Biodiversidade Marinha**
- Cladograma Interativo de Macrófitas: https://caetanoronan.github.io/Cladograma_macrofitas/
- Fitobentos das Ilhas Costeiras de SC: https://caetanoronan.github.io/Fitobentos-ilhas-costeiras-sc/
- Macrófitas Marinhas (dados): https://caetanoronan.github.io/Macr-fitas-Marinhas-das-Baias-da-Ilha-de-Santa-Catarina/
- Protótipo Temporal de Macroalgas: https://caetanoronan.github.io/Prototipo-Temporal-de-Macroalgas-Baias-da-Ilha-de-Santa-Catarina/
  - App de campo (macroalgas): https://caetanoronan.github.io/Prototipo-Temporal-de-Macroalgas-Baias-da-Ilha-de-Santa-Catarina/03_formularios/app_campo_macroalgas.html
- Apresentação Macrofitas (slides): https://caetanoronan.github.io/projeto-mestrado-marinho/Apresentacao_Macrofitas_Publica.html

**Tecnologias e Protocolos**
- Protótipo Armação (painel): https://caetanoronan.github.io/prototipo-armacao/
- Operações Drones (app & guia): https://caetanoronan.github.io/operacoes-drones-costoes/
  - App de campo drones: https://caetanoronan.github.io/operacoes-drones-costoes/app_campo_drones.html
  - Apresentação drones: https://caetanoronan.github.io/operacoes-drones-costoes/Apresentacao_Drones_Costoes.html
- Hydro_color (app de visualização): https://caetanoronan.github.io/Hydro_color/

**Gestão Institucional / Extensão**
- Mini-curso Olokun (recurso): https://caetanoronan.github.io/olokun-website/docs/mini_curso_traducao_capa_indice.html
- Tutorial LAFIC / Labficol: https://caetanoronan.github.io/labficol-tutorial/
- Edital / Chamada de Voluntários: https://caetanoronan.github.io/projeto-mestrado-marinho/Edital_Chamada_Voluntarios_01_2026.html
- Termo de Conduta (jurídico): https://caetanoronan.github.io/termo-de-conduta-etica-seguranca-e-convivencia/Prototipo_Arma%C3%A7%C3%A3o/juridico/TERMO_CONDUTA_LAFIC_UFSC_JURIDICO.html?lang=pt

**Integração de dados & recursos**
- Integração & recursos (central): https://caetanoronan.github.io/macrofitas-baia-ilha-sc-integracao/

---

## Arquivos gerados / backups
- Backup automático criado: `styles.css.pre-lightfix.backup`
- Documento criado: `METODOLOGIA_ERROS_RECOMENDACOES.md` (este arquivo)

---

## Próximo passo sugerido por mim
1. Se você concordar, eu crio a scaffold `apresentacao-nova/` aqui no repositório com template Bento Grid, paleta marinha e componentes mínimos (hero, cards, botão, footer). Isso não altera o site atual.
2. Você abre o novo chat (contexto limpo) e trabalhamos a nova apresentação por iterações rápidas.

---

Se quiser, já crio a scaffold agora. Caso contrário, diga "abrir novo chat" e começo por lá.
