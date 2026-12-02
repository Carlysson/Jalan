# Documentação do projeto Jalan

- `report/main.tex`: relatório técnico em LaTeX (`article`), com especificação formal, tabelas de transição, diagramas TikZ, implementação, testes e limitações.
- `slides/slides.tex`: apresentação em LaTeX Beamer, organizada para uma exposição de aproximadamente 10 a 15 minutos.

## Compilação local

Use uma distribuição LaTeX com os pacotes `amsmath`, `babel`, `booktabs`, `listings`, `tikz`, `microtype` e `hyperref`.

Compile duas vezes cada arquivo para atualizar sumário e referências:

```bash
cd docs/report
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
cd ../slides
pdflatex -interaction=nonstopmode -halt-on-error slides.tex
pdflatex -interaction=nonstopmode -halt-on-error slides.tex
```

O workflow do GitHub Actions executa a compilação e disponibiliza `Relatorio_Tecnico_Jalan.pdf` e `Apresentacao_Jalan.pdf` como artefatos. A versão final deve ser conferida visualmente antes da apresentação.
