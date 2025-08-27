# 🎓 Projetos de Mestrado em Ciência da Computação - UFSM  

Este repositório reúne todos os projetos desenvolvidos durante o **mestrado em Ciência da Computação** na **Universidade Federal de Santa Maria (UFSM)**.  

📌 O foco é a programação de planos de dados em redes usando **P4**, com suporte às ferramentas **BMv2** e **Mininet** para simulação.

---

## ⚙️ Requisitos  

Antes de começar, certifique-se de ter instalado no seu sistema (🔹 Ubuntu recomendado):  

- 📂 `git`  
- 🛠️ `cmake`  
- 🧑‍💻 `g++`  
- 🐍 `python3`, `python3-zip`  
- 🔤 `flex`, `bison`  
- 🚀 `libboost-all-dev`  
- 🌐 `mininet`  

Além disso, é necessário instalar o **compilador P4**.

---

## 🔨 Instalando o compilador P4  

1️⃣ Clone o repositório do compilador:  

```bash
git clone https://github.com/p4lang/p4c.git
cd p4c
```

2️⃣ Crie o diretório de build e compile:  

```bash
mkdir build
cd build
cmake ..
make -j$(nproc)
sudo make install
```

3️⃣ Instale e configure o **BMv2 (Behavioral Model v2):**  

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

4️⃣ Verifique a instalação:  

```bash
p4c --version
```

✅ Se aparecer a versão do compilador, está tudo certo!  

💡 Caso encontre erros de dependência, instale pacotes como `flex`, `bison` e `libboost-all-dev`.  

---

## 📦 Compilando um programa P4  

Para compilar um programa **P4** (ex.: `basic.p4`) para o backend **BMv2**:  

```bash
p4c --target bmv2 --arch v1model basic.p4 -o basic.json
```

📄 Isso gera o arquivo **basic.json**, que será usado pelo switch virtual BMv2.

---

## ▶️ Executando com BMv2 e Mininet  

1️⃣ Inicie o switch BMv2 com o arquivo JSON:  

```bash
sudo simple_switch basic.json
```

2️⃣ Para simular uma rede com **Mininet**:  

```bash
sudo mn --topo single,2 --switch ovsk --controller remote
```

🔗 Lembre-se de apontar o **Mininet** para o switch que está executando o BMv2, se necessário.

---

## 📂 Estrutura do Repositório  

- 📁 `projeto1/` → Descrição do Projeto 1  
- 📁 `projeto2/` → Descrição do Projeto 2  
- 📄 `docs/` → Documentação e artigos do mestrado  
- ⚡ `scripts/` → Scripts auxiliares para testes e simulações  

---

## 📚 Referências  

- 📖 [P4 Language Reference](https://p4.org/p4-spec/docs/P4-16-v1.0.0-spec.html)  
- 🧩 [BMv2 Documentation](https://github.com/coreswitch/behavioral-model)  
- 🌍 [Mininet Documentation](http://mininet.org/walkthrough/)  

---

✨ **Dica Final**: Para evitar problemas de compatibilidade, mantenha todas as dependências atualizadas e siga a ordem de instalação recomendada.  

🚀 Bons estudos e boas simulações com P4!