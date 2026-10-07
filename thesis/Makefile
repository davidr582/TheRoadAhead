NAME := thesis

all: $(NAME).pdf
.PHONY: clean debug

INCLUDES := include/01-introduction.tex include/related_work.tex include/research_methodology.tex include/02-background.tex include/03-implementation.tex include/04-evaluation.tex include/05-conclusion.tex

$(NAME).pdf: $(NAME).tex references.bib $(INCLUDES)
	latexmk -lualatex -silent -interaction=nonstopmode $(NAME).tex

debug:
	latexmk -lualatex $(NAME).tex

clean:
	latexmk -bibtex-cond -c
	rm -rf auto/
	rm -rf *.bbl *.nav *.snm *.run.xml *.synctex.gz
	rm -rf include/*.aux

distclean:
	latexmk -bibtex-cond -C
	rm -rf auto/
	rm -rf *.bbl *.nav *.snm *.run.xml *.synctex.gz
	rm -rf include/*.aux
