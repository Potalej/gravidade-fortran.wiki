# Rodando

Depois de compilado o programa, as simulações podem ser rodadas de duas formas: com a geração de valores iniciais aleatórios a partir de presets ou com a utilização de valores iniciais dados. Ainda, é possível visualizar as trajetórias das simulações.

## Gerando valores iniciais condicionados com presets

Os arquivos de presets são configurações dadas para os problemas de N-corpos. É possível definir alguns valores, como as integrais primeiras, para gerar problemas condicionados a tais valores.

Um exemplo de preset para geração aleatória pode ser encontrado no diretório "presets/condicionar" em "exemplo.txt". Este exemplo contém o formato padrão que os presets para geração devem ter, inclusive com as linhas que são comentários (pode trocar o texto, mas não as apague nem adicione novas!):

```
modo sorteio

! Integrais primeiras desejadas
Etot 0.0
Jtot 0.0,0.0,0.0
Ptot 0.0,0.0,0.0
Rcm  0.0,0.0,0.0

! Constantes
G 1.0

! Quantidade de corpos
N 10

! Intervalos para geracao
Intervalo-Massas    1000.0, 10000.0
Intervalo-Posicoes -5000.0, 5000.0
Intervalo-Momentos -1.0,    1.0

! Sobre a integracao (verlet / rk4)
integrador verlet
timestep   0.001
passos     5

! Intervalo de integracao
t0    0.0
tf    1.0

! Outras opcoes
corretor F
colisoes F
```

Para rodar este exemplo basta utilizar
```shell
./gravidade -s ./presets/condicionar/exemplo.txt
```

Neste caso, serão gerados valores aleatórios que serão condicionados com base no valor definido para as integrais primeiras. Uma alternativa é utilizar o modo `sorteio_henon`, onde serão aplicadas as configurações de Henón. Os detalhes podem ser encontrados em (AARSETH, 2003, pp.110-112), mas basicamente é aplicado o seguinte algoritmo:

1. As posições e velocidades são sorteadas;
2. As massas são normalizadas;
3. As energias cinética e potencial são calculadas;
4. A energia de Virial `V` é definida como a energia potencial;
5. As velocidades são multiplicadas por `sqrt(Q_vir |V|/T)`, onde `Q_vir` é a razão de virial;
6. As posições e velocidades são adaptadas para `E=-0.25` usando `beta = (1-Q_vir) V / E_0`.


## Utilizando valores iniciais pré-definidos

Também é possível fazer simulações para valores iniciais dados. Isso é particularmente útil em simulações pequenas ou para testes de benchmarking. 

Um exemplo pode ser encontrado no diretório "presets/valores_iniciais" no arquivo "lemniscata.txt". Os valores iniciais formam um problema de 3 corpos que seguem trajetória de lemniscata (oito deitado). Este arquivo está no formato padrão que deve ser seguido para o uso com outros valores iniciais. Se atente à definição de N na linha 12, pois é com este valor que o Fortran consegue capturar corretamente as massas, posições e momentos lineares dos corpos dados.

```
! Configs
nome "Lemniscata"
integrador verlet
timestep   0.001
passos     5
t0    0.0
tf    1.0
corretor F
colisoes F

! Valores do problema
N 3
G 1.0

! Massas
1.0
1.0
1.0

! Posicoes
-0.97000436,  0.24308753, 0.0
 0.0,         0.0,        0.0
 0.97000436, -0.24308753, 0.0

! Momentos
 0.4662036850, 0.4323657300, 0,
-0.93240737,  -0.86473146,   0,
 0.4662036850, 0.4323657300, 0
```

Para rodar este exemplo basta utilizar:
```shell
./gravidade -vi presets/valores_inciais/lemniscata.txt
```

## Visualização de trajetórias

Uma forma rápida de visualizar como evoluiu um sistema de N-corpos é observando as trajetórias. Nesse sentido, utilizando o [gnuplot](http://www.gnuplot.info/)

Assim, com um conjunto de dados em mãos, é possível exibir as trajetórias. Há um exemplo no diretório "presets/data" com os valores da simulação de lemniscata do exemplo anterior. Para exibir suas trajetórias, use:

```shell
./gravidade -e presets/data/lemniscata.csv
```