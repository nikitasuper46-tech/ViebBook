# Сборка учебника. Требуется TeX Live с lualatex и шрифтами PT Serif/PT Sans/PT Mono.
LATEXMK ?= latexmk

all:
	$(LATEXMK) -lualatex -interaction=nonstopmode -halt-on-error main.tex

clean:
	$(LATEXMK) -c

distclean:
	$(LATEXMK) -C

.PHONY: all clean distclean
