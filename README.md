# FIAP - Faculdade de Informática e Administração Paulista

<p align="center">
<a href="https://www.fiap.com.br/">
<img src="assets/logo-fiap.png" alt="FIAP - Faculdade de Informática e Administração Paulista" border="0" width=40% height=40%>
</a>
</p>

<br>

# CardioIA – Fase 1: Batimentos de Dados

## Nome do grupo

CardioIA Team

## Integrantes:

- Michelle Guedes Cavalari

# Descrição

Este projeto faz parte da **Fase 1 do CardioIA**, um projeto acadêmico do curso de Inteligência Artificial da FIAP que simula o ecossistema de uma cardiologia digital inteligente.

Nesta etapa, os alunos assumem o papel de cientistas de dados hospitalares, responsáveis por buscar, organizar e preparar diferentes tipos de dados que futuramente alimentarão os módulos inteligentes da plataforma.

O objetivo é construir uma base inicial composta por três categorias de dados:

- **Dados numéricos** relacionados a pacientes cardíacos
- **Dados textuais** sobre doenças cardiovasculares
- **Dados visuais** de exames cardiológicos

Esses dados serão utilizados nas próximas fases do projeto para treinar modelos de Machine Learning, algoritmos de Processamento de Linguagem Natural (NLP) e sistemas de Visão Computacional aplicados à área da saúde.

---

# Parte 1 – Dados Numéricos

Foi utilizado o **Heart Disease Dataset**, amplamente utilizado em pesquisas de aprendizado de máquina voltadas para cardiologia.

O conjunto de dados possui **1026 registros clínicos de pacientes**, contendo variáveis relevantes como:

- idade
- sexo
- tipo de dor torácica
- pressão arterial em repouso
- colesterol sérico
- glicemia em jejum
- resultado do eletrocardiograma
- frequência cardíaca máxima
- presença de doença cardíaca

Essas variáveis representam fatores importantes para análise de risco cardiovascular e poderão futuramente ser utilizadas para treinar modelos de classificação que auxiliem na triagem e identificação de pacientes com maior probabilidade de desenvolver doenças cardíacas.

### Link para os dados
[
Adicionar link do dataset hospedado no Google Drive.](https://drive.google.com/drive/folders/1Q5Z9dsDvjtaA1bWt2WuHfev9xn_OFDWh?usp=sharing)

---

# Parte 2 – Dados Textuais (NLP)

Foram selecionados dois textos científicos relacionados à saúde cardiovascular:

- Artigo sobre **COVID-19 em pacientes com Doença Cardiovascular**, obtido na base SciELO.
- Artigo sobre **fatores de risco e medidas antropométricas associadas à Doença Cardiovascular**, obtido na Biblioteca Virtual em Saúde (BVS).

Os textos foram convertidos para formato `.txt` e armazenados na pasta **docs** deste repositório.

Esses materiais poderão ser explorados por algoritmos de **Processamento de Linguagem Natural**, permitindo:

- extração automática de sintomas
- identificação de fatores de risco
- classificação de tópicos médicos
- análise de termos clínicos recorrentes

Essa abordagem possibilita integrar dados textuais com informações clínicas estruturadas dentro do ecossistema CardioIA.

---

# Parte 3 – Dados Visuais (Visão Computacional)

Foi reunido um conjunto de **197 imagens de eletrocardiogramas (ECG)**, superando o mínimo exigido de 100 imagens.

O eletrocardiograma é um exame fundamental para avaliação da atividade elétrica do coração e pode indicar diferentes condições cardíacas, como arritmias e alterações no ritmo cardíaco.

Essas imagens poderão ser utilizadas em futuras etapas do projeto para o desenvolvimento de algoritmos de **Visão Computacional**, capazes de:

- detectar padrões elétricos
- identificar arritmias
- segmentar ondas do ECG
- classificar exames normais e anormais
- treinar redes neurais convolucionais (CNNs)

### Link para as imagens

[Adicionar link da pasta de imagens hospedada no Google Drive.](https://drive.google.com/drive/folders/1Xvw_k9UWrAFUUahmdU0wwDIi7YuY1sVl?usp=sharing)

---

# Governança de Dados

Todos os dados utilizados neste projeto são **públicos ou anonimizados**, não contendo informações pessoais identificáveis.

Também é importante considerar que datasets públicos podem apresentar **vieses demográficos**, como predominância de determinados perfis populacionais, o que pode impactar o desempenho de modelos de inteligência artificial.

Essas limitações deverão ser analisadas em fases futuras do CardioIA para garantir maior robustez e responsabilidade no uso de dados em aplicações de saúde.

---

# Estrutura de pastas

```
cardioia-fase1-batimentos-de-dados
│
├── assets
│   └── imagens
│
├── data
│   └── heart.csv
│
├── docs
│   ├── artigo_covid_dcv.txt
│   └── fatores_risco_cardiovascular.txt
│
└── README.md
```


# 🗃 Histórico de lançamentos

* 0.1.0 - 2026
    * Estrutura inicial do projeto
    * Levantamento de dados numéricos, textuais e visuais
