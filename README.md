# Jalan — Analisador Léxico

Projeto acadêmico da disciplina de Linguagens Formais e Autômatos Finitos. A Jalan é uma mini-linguagem fictícia usada para demonstrar a especificação de tokens por linguagens regulares e AFDs e sua implementação em Python.

## Escopo
O projeto implementa um analisador léxico (scanner). Ele reconhece e classifica lexemas, mas **não** implementa parser, análise semântica, verificação de tipos ou geração/execução de código.

## Linguagem
- Tipos: `int`, `double`, `string`, `bool`
- Palavras reservadas: `if`, `else`, `while`, `for`, `function`, `return`, `show` e os tipos
- Booleanos: `true`, `false`
- Identificadores: `[A-Za-z_][A-Za-z0-9_]*`
- Literais: inteiros, decimais, strings com escapes permitidos e booleanos
- Operadores: `+ - * / % = == != > < >= <= && || !`
- Delimitadores: `;`, parênteses, chaves e vírgula
- Comentários: `//` até o fim da linha

## Exemplo
```jalan
string nome = "Pedro";
int idade = 22;
bool ativo = true;
show(nome);
if (idade >= 18) {
    show("Maior de idade");
}
```

## Estrutura
```text
Jalan/
├── src/
│   ├── identifiers.py
│   ├── literals.py
│   ├── symbols.py
│   ├── lexer.py
│   └── main.py
├── tests/
│   ├── test_identifiers.py
│   ├── test_literals.py
│   ├── test_symbols.py
│   └── test_lexer.py
└── docs/
    ├── report/main.tex
    ├── slides/slides.tex
    └── README.md
```

## Executar
Requer Python 3.10+ (a versão usada nos testes do grupo foi Python 3.13.3).

```bash
python src/main.py
```

## Testes
Instale pytest e execute a suíte completa:

```bash
python -m pip install pytest
python -m pytest -v
```

## Documentação em LaTeX
Os fontes exigidos para a entrega estão em `docs/report/main.tex` (classe `article`) e `docs/slides/slides.tex` (classe `beamer`). O relatório utiliza `amsmath`, `listings` e `tikz` para fórmulas, código e diagramas vetoriais. Para compilar localmente, com uma distribuição LaTeX instalada:

```bash
cd docs/report
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
cd ../slides
pdflatex -interaction=nonstopmode -halt-on-error slides.tex
pdflatex -interaction=nonstopmode -halt-on-error slides.tex
```

O workflow `Build LaTeX PDFs` executa a suíte `pytest`, compila os dois documentos e publica `main.pdf` (relatório) e `slides.pdf` (apresentação) como artefatos da execução do GitHub Actions. Acesse a aba **Actions**, abra a execução mais recente e baixe o artefato `jalan-documentos-pdf`.

## Equipe
- Carlysson — lexer, integração e tratamento de erros
- João Victor — identificadores e palavras reservadas
- Paulista — literais
- Paulo — operadores, delimitadores e comentários

## Limites e observações
A sequência de tokens não garante que o programa seja sintaticamente válido. O analisador apenas reconhece categorias léxicas. Os testes devem ser executados novamente na versão exata entregue; números de execuções antigas não são apresentados como resultados atuais.
