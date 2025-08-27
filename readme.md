# Projetos de Mestrado em Ciência da Computação - UFSM

Este repositório contém todos os projetos desenvolvidos durante o mestrado em Ciência da Computação na **Universidade Federal de Santa Maria (UFSM)**.  

Os projetos utilizam a linguagem **P4** para programação de planos de dados em redes, junto com **BMv2** e **Mininet** para simulação.

---

## Requisitos

Certifique-se de que as seguintes ferramentas estejam instaladas no seu sistema (Ubuntu recomendado):

- `git`
- `cmake`
- `g++`
- `python3`
- `python3-zip`
- `flex`
- `bison`
- `libboost-all-dev`
- `mininet`

Além disso, é necessário ter o **compilador P4** instalado.

---

## Instalando o compilador P4

1. Clone o repositório do compilador:

```bash
git clone https://github.com/p4lang/p4c.git
cd p4c
```

2. Crie o diretório de build e compile:

```bash
mkdir build
cd build
cmake ..
make -j$(nproc)
sudo make install
```

```bash
sudo apt install autoconf automake libtool g++ python3-pip python3-setuptools python3-dev
git clone https://github.com/p4lang/behavioral-model.git
cd behavioral-model
./autogen.sh
./configure
make -j$(nproc)
sudo make install
sudo ldconfig
```

3. Teste se o compilador está funcionando

```bash
p4c --version
```

Dica: Caso encontre erros de dependência, instale os pacotes necessários do Ubuntu, como flex, bison e libboost-all-dev.

4. Para executar use o seguinte comando

```bash
p4c --target bmv2 --arch v1model basic.p4 -o basic.json
```

## Compilando um programa P4

Para compilar um arquivo P4 (basic.p4) para o backend BMv2:

```bash
p4c --target bmv2 --arch v1model basic.p4 -o basic.json
```

Isso gerará um arquivo JSON (basic.json) que pode ser executado no BMv2 (switch virtual).

## Executando com BMv2 e Mininet

Após compilar o programa P4:

1. Inicie o switch BMv2 com o arquivo JSON:

```bash
sudo simple_switch basic.json
```

2. Para simular uma rede completa, você pode usar Mininet:

```bash
sudo mn --topo single,2 --switch ovsk --controller remote
```

🔹 Lembre-se de apontar o Mininet para o switch que está executando o BMv2, se necessário.

## Estrutura do Repositório

- projeto1/ - Descrição do projeto 1
- projeto2/ - Descrição do projeto 2
- docs/ - Documentação e artigos do mestrado
- scripts/ - Scripts auxiliares para testes e simulações

## Referências

- [P4 Language Reference](https://p4.org/p4-spec/docs/P4-16-v1.0.0-spec.html)
- [BMv2 Documentation](https://github.com/coreswitch/behavioral-model)
- [Mininet Documentation](http://mininet.org/walkthrough/)

Dica Final: Para evitar problemas de compatibilidade, mantenha todas as dependências atualizadas e siga a ordem de instalação sugerida.

