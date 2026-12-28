# Site acadêmico de Luiz Eduardo Dias Cardoso

Site estático (HTML, CSS e JavaScript, sem etapa de build), publicado pelo GitHub Pages a partir da branch `main`, na raiz, em https://luizeduardodc.com.br.

## Estrutura

1. `index.html`: início.
2. `sobre.html` e `advocacia.html`: currículo e informações biográficas.
3. `publicacoes.html`: publicações e produções.
4. `palestras.html`: palestras, com slides em `assets/palestras/`.
5. `aulas.html`: disciplinas e indicações.
6. `tcc.html`: Manual de Orientação de TCC (fora do menu, com link em Aulas).
7. `links.html`: links úteis.
8. `podcast.html`: Podcast Crime&Economia.
9. `wiki.html`: wiki de conceitos (fora do menu, em construção).
10. `ferramentas/`: índice e ferramentas interativas:
    - `regua-penas.html`: Régua das Penas;
    - `dosimetria.html`: Calculadora de Dosimetria da Pena;
    - `tipos-penais.html`: Tipos penais em vigor;
    - `mapa-oab.html`: Mapa da OAB;
    - `monitor-legislativo.html`: Monitor Legislativo Penal;
    - `carcere-em-numeros.html` e `encarcerometro.html`: dados e custo do sistema prisional;
    - `justica-criminal-sc.html`: Justiça Criminal em SC;
    - `referencias-abnt.html`: Gerador de Referências ABNT.
11. `data/`: dados das ferramentas, em parte gerados por rotina automática.
12. `scripts/` e `.github/workflows/`: coleta do Monitor Legislativo (diária) e do DataJud (semanal).
13. `assets/css/site.css`: tokens de cor, tipografia e componentes compartilhados. Régua das Penas, Cárcere em Números e Justiça Criminal em SC têm CSS próprio.
14. `assets/js/tema.js`: fixa o tema claro.

## Convenções de manutenção

1. Nova página: copiar uma página existente, manter o cabeçalho (navegação) e o rodapé, ajustar `<title>`, `description` e o `aria-current` do item ativo. Se a página entrar no menu, acrescentar o item em todas as páginas.
2. Páginas em subpastas usam caminhos relativos com `../`.
3. Conteúdo estritamente acadêmico, sem chamada para contratação de serviços advocatícios (Provimento 205/2021 da OAB).
4. Sem links para Sci-Hub, Library Genesis ou serviços semelhantes.
5. Sem travessão (em dash) nos textos.
6. Dados, dispositivos legais e jurisprudência só com fonte conferida; toda ferramenta de dados traz nota de método.

## Origem do conteúdo

O próprio repositório é a fonte: o conteúdo se altera aqui, sem espelho em outro serviço.
