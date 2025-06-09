# Instalação

O Fortran é uma linguagem compilada. Isso significa que ao contrário de linguagens interpretadas como Python, para as quais basta instalar o interpretador e rodar o código, é necessário utilizar um programa externo que compile o código de Fortran para gerar um executável.

Compilar Fortran é uma tarefa bastante simples em ambientes Linux, então se estiver em Windows é recomendável utilizar um Docker (mais informações abaixo) para testes simples, ou para coisas mais avançadas usar o [WSL](https://learn.microsoft.com/pt-br/windows/wsl/install) ou então fazer na marra mesmo. Dado isso, as instruções de instalação abaixo se dividem em Linux e Windows.

O necessário para compilar é ter o CMake e algum gerador, como o Make ou o Ninja. No caso do Windows usando o MinGW, o Ninja é o mais fácil. No caso do Linux tanto faz.

Recomendo utilizar como compilador o *gfortran*. Também é necessário ter a biblioteca OpenBLAS instalada.

## 🐧Linux

Para instalá-los, basta rodar em um terminal:

```
apt-get update
apt-get install -y cmake ninja-build gfortran gnuplot
```

ou se preferir o make, substitua o `ninja-build` por:
```
apt-get install -y make
```

Além disso, o script utiliza a biblioteca [OpenBLAS](https://www.openblas.net/) para realizar alguns cálculos, então é necessário tê-la instalado também. Num ambiente Linux, basta rodar:
```
apt-get update
apt-get install -y libopenblas-dev
```

### 🪟 Windows

No Windows há algumas formas:

1. A primeira é a manual, instalando cada componente manualmente. Será apresentada a seguir;
2. A segunda é utilizando ambientes de desenvolvimento Unix como o [MSYS2](https://www.msys2.org/) (será apresentado também a seguir) ou o [WSL](https://learn.microsoft.com/pt-br/windows/wsl/install) (nesse caso pode seguir os passos do Linux)
3. A terceira forma é utilizando um Docker. Não recomendável para grandes simulações pois não consegue utilizar toda o poder computacional disponível.

#### Manual

- Instale o CMake baixando o instalador diretamente no [site](https://cmake.org/download/);
- Instale o Ninja baixando o executável [aqui](https://github.com/ninja-build/ninja/releases);
- Instale o GFortran utilizando alguma das opções disponibilizadas [neste tutorial](https://fortran-lang.org/learn/os_setup/install_gfortran/#windows);
- O OpenBLAS pode ser baixado [nesta página do SourceForge](https://sourceforge.net/projects/openblas/). Coloque os arquivos baixados dentro do diretório "C:/users/Public/fortran-modules/openblas" ou configure manualmente o arquivo [FindOpenBLAS.cmake](https://github.com/Potalej/gravidade-fortran/blob/main/cmake/FindOpenBLAS.cmake);
- O instalador do gnuplot pode ser baixado no [site](http://www.gnuplot.info/download.html). Lembre-se de deixar habilitada a opção de adicionar a variável de ambiente ao PATH ativada, como na imagem abaixo:

![Setup do gnuplot, com um retângulo vermelho ao redor da opção de adicionar a variável de ambiente ao PATH.](path_gnuplot.png)

#### MSYS2

Com o MSYS2 aberto, utilize o [pacman](https://archlinux.org/pacman/) para fazer as instalações, como abaixo:

```shell
pacman -S mingw-w64-x86_64-cmake
pacman -S mingw-w64-x86_64-ninja
pacman -S mingw-w64-x86_64-gcc-fortran
pacman -S mingw-w64-x86_64-openblas
pacman -S mingw-w64-x86_64-gnuplot
```

ou se preferir o make:

```shell
pacman -S make
```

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