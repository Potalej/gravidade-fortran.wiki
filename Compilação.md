# Compilação

O Fortran é uma linguagem compilada. Isso significa que ao contrário de linguagens interpretadas como Python, para as quais basta instalar o interpretador e rodar o código, é necessário utilizar um programa externo que compile o código de Fortran para gerar um executável.

Compilar Fortran é uma tarefa bastante simples em ambientes Linux, então se estiver em Windows é recomendável utilizar um Docker (mais informações abaixo) ou o [WSL](https://learn.microsoft.com/pt-br/windows/wsl/install). Dado isso, as instruções de instalação são dadas para Linux, mas é possível rodar, com um pouco mais de trabalho, as mesmas coisas no Windows.

## 📥 Requisitos 

Gosto particularmente do CMake com o Ninja para a compilação. Para utilizá-los é necessário ter instalado:
* CMake;
* Ninja;
* GFortran.

Para instalá-los, basta rodar em um terminal:
```
apt-get update
apt-get install -y cmake ninja-build gfortran
```

Além disso, o script utiliza a biblioteca [OpenBLAS](https://www.openblas.net/) para realizar alguns cálculos, então é necessário tê-la instalado também. Num ambiente Linux, basta rodar:
```
apt-get update
apt-get install -y libopenblas-dev
```

## ⚙️ Compilando com CMake 
Para compilar com o CMake e o Ninja, bastará rodar na pasta raiz:
``` 
cmake -B build -G Ninja
ninja -C build
```
A compilação será feita no diretório `build` e o executável `gravidade` estará neste diretório.


## 🐋 Docker 
Uma alternativa para não precisar instalar tudo localmente, especialmente se não estiver em um ambiente Linux a priori, é utilizar docas.

Para instalar o Docker, basta acessar o site https://docs.docker.com/ e procurar pela sua versão de sistema operacional:
* [Windows](https://docs.docker.com/desktop/install/windows-install/);
* [Linux](https://docs.docker.com/engine/install/).

Para hospedar as docas localmente recomendo utilizar o [Rancher Desktop](https://rancherdesktop.io/). As instruções de instalação são bastante simples e estão no site indicado.

Com o Docker e o Rancher (ou qualquer outro) instalados e o Rancher aberto, será necessário compilar a imagem disponibilizada na raiz do diretório no arquivo `Dockerfile`. Para isso, basta rodar na raiz da pasta:
```
docker build -t local:gravidade .
```

Para acessar o ambiente do Docker use:

```
docker run -it -v .:/src local:gravidade
```

Os arquivos do gravidade-fortran serão acessíveis no diretório "/src":
```
cd /src
```

A partir disso, basta compilar com o CMake:
```
cmake -B build -G Ninja
ninja -C build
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