# ModelTeX-sdmn

Pacote LaTeX/TikZ para desenhar modelos de dados compartilhados da família [ModelTeX](https://github.com/xexeo/ModelTeX). A versão 0.3.0 representa itens de dados, definições, pastas e vínculos usados para documentar o compartilhamento entre BPMN, CMMN e DMN.

[Manual em PDF](docs/manual.pdf) · [Exemplo em PDF](docs/demo.pdf) · [Código do exemplo](examples/demo.tex)

## Cobertura

| Conceito | Comando |
| --- | --- |
| Item de dados com canto dobrado | SDMNDataItem |
| Pasta e vínculo de contenção | SDMNFolder, SDMNContainment |
| Definição de item com compartimentos | SDMNItemDefinition |
| Composição de itens | SDMNComposition |
| Referência entre itens | SDMNReference |
| Mapeamento de dados | SDMNDataAssociation |
| Contexto e vínculo para documentar o uso | SDMNContext, SDMNUse |
| Vínculo documental para a definição do item | SDMNType |

O exemplo mostra a mesma solicitação como objeto de dados de um processo BPMN, item do arquivo de um caso CMMN e entrada de uma decisão DMN. Os três contextos são rótulos de documentação e podem ser desenhados sem carregar esses outros pacotes.

O exemplo de pasta mostra dois documentos contidos no arquivo de um caso. O círculo com cruz identifica o lado do contêiner.

A referência do projeto é [SDMN 1.0](https://www.omg.org/spec/SDMN/1.0). A implementação gráfica inicial se baseia no capítulo 10 do [PDF SDMN 1.0 beta 2](https://www.omg.org/spec/SDMN/1.0/Beta2/PDF). O pacote desenha o subconjunto acima. Importação XML, validação de modelos e avaliação de transformações ficam fora desta versão.

A vista `sdmnview` usa o ModelTeX-basic para validar referências e
vincular ocorrências gráficas ao modelo com a opção `model=`. Use
`[monochrome]` para impressão. A interface `sdmndiagram` continua
disponível para desenho imediato.

## Instalação e uso

Coloque [modeltex-sdmn.sty](modeltex-sdmn.sty) e [modeltex-base.sty](https://github.com/xexeo/ModelTeX-base/blob/main/modeltex-base.sty) e `modeltex-basic.sty` no projeto ou na sua árvore TeX. A dependência usada na validação foi o **ModelTeX-base 0.6.4**.

    \usepackage{modeltex-sdmn}

    \begin{sdmndiagram}
      \SDMNDataItem{req}{Solicitação}
      \SDMNItemDefinition[right=12mm of req]{tipo}{Solicitação}
        {identificador: string\\prioridade: number}
      \SDMNType{req.e}{tipo.w}
    \end{sdmndiagram}

Os conectores aceitam as chaves de rota e rótulo do ModelTeX-base. A associação de dados recebe um rótulo de transformação opcional depois do segundo item.

## Build

Execute na raiz do repositório com a dependência ModelTeX-base disponível.

    latex modeltex-sdmn.ins
    pdflatex -jobname=demo-pdftex examples/demo.tex
    lualatex -jobname=demo-luatex examples/demo.tex
    lualatex modeltex-sdmn.dtx
    lualatex modeltex-sdmn.dtx

A fonte editável é [modeltex-sdmn.dtx](modeltex-sdmn.dtx). O manual usa fvextra para quebrar linhas longas de código. Licença [LPPL 1.3c ou posterior](LICENSE.md).
