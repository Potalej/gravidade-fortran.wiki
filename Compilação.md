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



## 🚑 Helpers 

Como são muitos comandos repetitivos, estão disponibilizados alguns poucos helpers para ajudar na compilação e execução. Por exemplo, para compilar, utilize:
```
sh helpers/build.sh
```

Para compilar e rodar um exemplo de Preset, rode:
```
sh helpers/compilar_gerar.sh
```