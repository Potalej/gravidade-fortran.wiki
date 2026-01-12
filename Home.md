# Início

O *gravidade-fortran* é um simulador de problema de N-corpos escrito em Fortran. A princípio, se utiliza de integradores numéricos comuns e simpléticos, em vias de obter uma integração numérica precisa. Um corretor numérico baseado em conservação de integrais primeiras também pode ser utilizado, e colisões perfeitamente elásticas estão disponíveis.

## Motivação

Este repositório começou como parte de um projeto de iniciação científica feito sob a orientação do professor [Eduardo Colli](http://lattes.cnpq.br/0694302682822936). A motivação do projeto foi o estudo da evolução de sistemas de N-corpos que interagem gravitacionalmente, buscando visualizar, através de simulações numéricas, alguns resultados da Dinâmica de Formas (Shape Dynamics), um modelo de gravitação em desenvolvimento.

O trabalho foi apresentado no 31º Simpósio Internacional de Iniciação Científica da USP (SIICUSP) e o material produzido para tal pode ser encontrado nas referências.

No momento, este simulador segue como parte de meu mestrado sob a mesma orientação, com o intuito de servir de fato como uma ferramenta para contribuir com o estudo do problema de N-corpos enquanto um problema matemático.

## Referências

* [Resumo do trabalho para o 31º SIICUSP (BR)](https://ime.usp.br/~oapotalej/arquivos/siicusp2023/resumo_br_final.pdf).
* [Resumo do trabalho para o 31º SIICUSP (EN)](https://ime.usp.br/~oapotalej/arquivos/siicusp2023/resumo_en_final.pdf).
* [Slide apresentado no 31º SIICUSP](https://ime.usp.br/~oapotalej/arquivos/siicusp2023/Octavio%20Augusto%20Potalej%20-%202927.pdf).
* BARBOUR, Julian; KOSLOWSKI, Tim; MERCATI, Flavio. Identification of a Gravitational Arrow of Time. Phys. Rev. Lett., American Physical Society,
v. 113, p. 181101, 18 out. 2014. DOI: 10.1103/PhysRevLett.113.181101. Disponível em: <https://link.aps.org/doi/10.1103/PhysRevLett.113.181101>.
* The solution to the problem of time in shape dynamics. Classical and Quantum Gravity, IOP Publishing, v. 31, n. 15, p. 155001, jul. 2014. DOI: 10.1088/0264-9381/31/15/155001. Disponível em: <https://dx.doi.org/10.1088/0264-9381/31/15/155001>.
* BERTSEKAS, Dmitri Panteli. Nonlinear Programming. 3ed. Nashua: Athena Scientific, 2016.
* HAIRER, Ernst; WANNER, Gerhard; LUBICH, Christian. Geometric Numerical Integration: Structure-Preserving Algorithms for Ordinary Differential Equations. [S.l.]: Springer-Verlag, 2006. DOI: 10.1007/3-540-30666-8. Disponível em: <https://doi.org/10.1007/3-540-30666-8>.
* KOTOVYCH, Oksana; BOWMAN, John C. An Exactly Conservative Integrator for the n-Body Problem. Journal of Physics A: Mathematical and General, v. 35, n. 37, p. 7849–7863, Set 2002. DOI: 10.1088/0305-4470/35/37/301. Disponível em: <https://doi.org/10.1088/0305-4470/35/37/301>.
* ROMA, Alexandre et al. Métodos para a solução numérica de equações diferenciais ordinárias a valores iniciais. São Paulo: Notas de aula, 2019.
* VOLCHAN, Sérgio. Uma Introdução à Mecânica Celeste. Rio de Janeiro: Instituto Nacional de Matemática Pura e Aplicada - IMPA, 2007. 12
* AARSETH, Sverre. Gravitational N-Body Simulations: Tools and Algorithms. Cambridge: Cambridge University Press, 2003.
* POTALEJ, O. A. Simulação numérica do problema de N-corpos gravitacional. 2024. Trabalho de Conclusão de Curso (Graduação) – Instituto de Matemática e Estatística, Universidade de São Paulo, São Paulo, 2024. Disponível em: https://doi.org/10.11606/003256212
