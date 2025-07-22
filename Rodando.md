# Rodando

Depois de compilado o programa, as simulações podem ser rodadas de duas formas: com a geração de valores iniciais aleatórios a partir de presets ou com a utilização de valores iniciais dados. Ainda, é possível visualizar as trajetórias das simulações.

## Gerando valores iniciais condicionados com presets

Os arquivos de presets são configurações dadas para os problemas de N-corpos. É possível definir alguns valores, como as integrais primeiras, para gerar problemas condicionados a tais valores.

Um exemplo de preset para geração aleatória pode ser encontrado no diretório "presets/condicionar" em "exemplo.json". Este exemplo contém os valores e chaves que o preset deve ter:

```
{
    "modo": "sorteio_aarseth",
    
    "G": 1.0,
    "N": 500,
    "paralelo": true,
    "massas_iguais": true,
    "exibir": false,

    "sorteio": {
        "integrais": {
            "energia_total": -0.25,
            "angular_total": [0.0, 0.0, 0.0],
            "linear_total":  [0.0, 0.0, 0.0]
        },
        "massas": {
            "intervalo": [1.0, 1.0],
            "distribuicao": "uniforme"
        },
        "posicoes": {
            "intervalo": [-5.0, 5.0, 0.1],
            "distribuicao": "uniforme",
            "regiao":       "cubo",
            "raio":         5.0
        },
        "momentos": {
            "intervalo": [-1.0, 1.0],
            "distribuicao": "uniforme",
            "regiao":       "cubo",
            "raio":         1.0
        }
    },

    "integracao": {
        "metodo": "verlet",
        "timestep": 0.001,
        "amortecedor": 0.01,
        "t0": 0,
        "tf": 1000,
        "checkpoints": 80
    },

    "colisoes": {
        "colidir": false,
        "metodo": "direto",
        "densidade": 59.68310365946074
    },

    "correcao": {
        "corrigir": false,
        "margem_erro": 1e-4,
        "max_num_tentativas": 1
    }
}
```

Para rodar este exemplo basta utilizar
```shell
./gravidade -s ./presets/condicionar/exemplo.json
```

Neste caso, serão gerados valores aleatórios que serão condicionados com base no valor definido para as integrais primeiras. Uma alternativa é utilizar o modo `sorteio_aarseth`, onde serão aplicadas as configurações de Henón. Os detalhes podem ser encontrados em (AARSETH, 2003, pp.110-112), mas basicamente é aplicado o seguinte algoritmo:

1. As posições e velocidades são sorteadas;
2. As massas são normalizadas;
3. As energias cinética e potencial são calculadas;
4. A energia de Virial `V` é definida como a energia potencial;
5. As velocidades são multiplicadas por `sqrt(Q_vir |V|/T)`, onde `Q_vir` é a razão de virial;
6. As posições e velocidades são adaptadas para `E=-0.25` usando `beta = (1-Q_vir) V / E_0`.


## Utilizando valores iniciais pré-definidos

Também é possível fazer simulações para valores iniciais dados. Isso é particularmente útil em simulações pequenas ou para testes de benchmarking. 

Um exemplo pode ser encontrado no diretório "presets/valores_iniciais" no arquivo "exemplo_vi.json". Os valores iniciais formam um problema de 3 corpos que seguem trajetória de lemniscata (oito deitado). Este arquivo está no formato padrão que deve ser seguido para o uso com outros valores iniciais.

```
{
    "modo": "vi",
    "nome": "Lemniscata",
    
    "G": 1.0,
    "N": 3,
    "paralelo": false,
    "massas_iguais": true,
    "exibir": false,

    "integracao": {
        "metodo": "ruth3",
        "timestep": 0.001,
        "amortecedor": 0.0,
        "t0": 0,
        "tf": 50,
        "checkpoints": 10
    },
    
    "colisoes": {
        "colidir": false,
        "metodo": "direto",
        "densidade": 37301.93978716296
    },
    
    "correcao": {
        "corrigir": false,
        "margem_erro": 0.001,
        "max_num_tentativas": 1
    },
    
    "valores_iniciais": {
        "massas": [1.0, 1.0, 1.0],
        "posicoes": [
            [-0.97000436,  0.24308753, 0.0],
            [0.0,         0.0,        0.0],
            [0.97000436, -0.24308753, 0.0]
        ],
        "momentos": [
            [0.4662036850, 0.4323657300, 0.0],
            [-0.93240737,  -0.86473146,   0.0],
            [ 0.4662036850, 0.4323657300, 0.0]
        ]
    }
}
```

Para rodar este exemplo basta utilizar:
```shell
./gravidade -vi presets/valores_inciais/exemplo_vi.json
```

## Visualização de trajetórias

Uma forma rápida de visualizar como evoluiu um sistema de N-corpos é observando as trajetórias. Nesse sentido, utilizando o [gnuplot](http://www.gnuplot.info/)

Assim, com um conjunto de dados em mãos, é possível exibir as trajetórias. Há um exemplo no diretório "presets/data" com os valores da simulação de lemniscata do exemplo anterior. Para exibir suas trajetórias, use:

```shell
./gravidade -e presets/data/lemniscata.csv
```