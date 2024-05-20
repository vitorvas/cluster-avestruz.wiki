# Instalacão do `openMC` no Fedora 39

Esta instalacão não envolve os opcionais como, por exemplo, o [DAGMC](https://svalinn.github.io/DAGMC/index.html). 
Oportunamente este documento será atualizado para instalaćão completa.

## Pacotes obrigatórios

Para além do `g++` e `cmake`, é preciso instalar a `libhdf5-dev`. Esse nome é para derivados de Debian.
No Fedora, deve-se instalar como:

```
dnf install hdf5-devel
```
ou

```
dnf install hdf5-openmpi-devel
```
se for ser utilizado com com o OpenMPI.

##  Pacotes opcionais

##  Obter o `openMC`

Clonar...

É necessário escolher o *branch* correto:
`git checkout master`

Utilizando o `hdf5-openmpi-devel`, é necessário habilitar no `ccmake ..` o uso do MPI.

- Selecionar a variável `OPENMC_USE_MPI` para `ON`
- Selecionar a variável `OPENMC_ENABLE_PROFILE` para `ON` caso haja interesse em usar o `gconv` para estudar o perfil do código.

## Python API

A API para Python não é instalada automaticamente quando o `openmc` é instalado do código-fonte.
A instalacão é simples. A partir do diretório raiz do repositório do openmc, ou seja, do local onde o git clonou 
o openmc, basta executar o seguinte comando:

`python -m pip install .`


