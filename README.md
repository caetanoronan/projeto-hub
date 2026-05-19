# Projeto Hub

Portal centralizador para o ecossistema de pesquisa, biodiversidade marinha, tecnologias de campo, sensoriamento remoto, gestao costeira e extensao.

## Estrutura

- `index.html`: landing page principal em Bento Grid.
- `styles.css`: identidade visual, tema claro/escuro, ambiente marinho e responsividade.
- `Previa_hub.html`: previa local do Hub, publicada junto quando o repositorio for para o GitHub Pages.
- `pages/`: paginas internas de apoio, recursos e aplicativos locais.
- `assets/icons/`: icones SVG usados em cards internos.
- `.nojekyll`: evita processamento Jekyll no GitHub Pages.

## Categorias do portal

- Apps de Campo
- Biodiversidade e Taxonomia Marinha
- Tecnologias e Protocolos de Campo
- Gestao Institucional e Extensao
- Dados, codigo e documentacao aberta

## Publicacao no GitHub Pages

Nome sugerido do repositorio: `projeto-hub`.

1. Crie um repositorio publico no GitHub chamado `projeto-hub`.
2. Neste diretorio local, inicialize o Git e envie os arquivos:

```bash
git init
git add .
git commit -m "feat: publica portal centralizador do projeto"
git branch -M main
git remote add origin https://github.com/caetanoronan/projeto-hub.git
git push -u origin main
```

3. No GitHub, abra `Settings > Pages`.
4. Em `Build and deployment`, selecione `Deploy from a branch`.
5. Escolha `main` e a pasta `/ (root)`.
6. Salve e aguarde a URL publica:

```text
https://caetanoronan.github.io/projeto-hub/
```

## Links locais importantes

- Home: `index.html`
- Previa do Hub: `Previa_hub.html`
- Recursos: `pages/recursos.html`
- App local de levantamento: `pages/app-levantamento.html`

## Checklist antes do push

- Conferir se `index.html` abre localmente.
- Conferir se `Previa_hub.html` abre localmente.
- Verificar se os links externos dos produtos estao corretos.
- Confirmar que todos os arquivos desejados estao dentro deste diretorio.

## Proximos refinamentos

- Adicionar logos institucionais no hero.
- Substituir links temporarios por URLs definitivas quando cada produto estabilizar.
- Incluir imagens reais ou capturas de tela dos produtos nos cards.
- Criar uma pagina de repositorios com links para scripts, dados e camadas geoespaciais.
