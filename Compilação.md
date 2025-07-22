# ⚙️ Compilando com CMake 

Para compilar com o CMake e o Ninja, bastará rodar na pasta raiz:
``` 
cmake -B build -G Ninja
ninja -C build
```
A compilação será feita no diretório `build` e uma cópia do executável `gravidade` será feita para a raiz do programa.

Uma dificuldade comum, especialmente no Windows, é fazer com que o OpenBLAS seja localizado pelo CMake. Se atente na saída do comando
```shell
cmake -B build -G Ninja
```
pois informações do OpenBLAS são mostradas. Procure identificar onde estão os arquivos do OpenBLAS em sua máquina e, em último caso, altere o arquivo [FindOpenBLAS.cmake](https://github.com/Potalej/gravidade-fortran/blob/main/cmake/FindOpenBLAS.cmake).


### 🚩 Flags

Há duas flags disponíveis. A primeira é a PRECISAO, que pode ser 32, 64 (padrão) ou 128, e todas as variáveis de tipo `REAL(pf)` terão a precisão desejada. Exemplo de uso:
```
cmake -B build -DPRECISAO=64 ...
```

A outra flag é a do [gprof](https://ftp.gnu.org/old-gnu/Manuals/gprof-2.9.1/html_mono/gprof.html), que ativa o GNU Profiler, utilizado para análise de desempenho. Para ativar, basta usar:
```
cmake -B build -DGPROF=ON ...
```
Após rodar uma simulação com o programa compilado com gprof, será gerado um arquivo "gmon.out" que fornece um relatório usando o comando:
```
gprof gravidade.exe gmon.out > relatorio.txt
```


## 🚑 Helpers 

Como são muitos comandos repetitivos, estão disponibilizados alguns poucos helpers para ajudar na compilação e execução. Por exemplo, para compilar, utilize:
```
sh helpers/build.sh
```

Para compilar e rodar um exemplo de Preset, rode:
```
sh helpers/compilar_gerar.sh
```