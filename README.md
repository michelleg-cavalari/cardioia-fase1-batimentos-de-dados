# 🫀 CardioIA – Fase 1: Batimentos de Dados  

## 📖 Descrição do Projeto  

Este repositório faz parte da **Fase 1 do projeto CardioIA**, desenvolvido no curso de Inteligência Artificial da FIAP.  

Nesta etapa, assumimos o papel de cientistas de dados hospitalares, com o objetivo de levantar, organizar e preparar dados que futuramente alimentarão os módulos inteligentes da plataforma CardioIA.  

O foco desta fase é estruturar três tipos fundamentais de dados:

- 📊 Dados numéricos (informações clínicas estruturadas)
- 📚 Dados textuais (Processamento de Linguagem Natural - NLP)
- 🖼 Dados visuais (Visão Computacional)

Essa base servirá para treinar modelos de Machine Learning, algoritmos de NLP e sistemas de Visão Computacional aplicados à cardiologia.

---

# 📊 Parte 1 – Dados Numéricos  

## 🔎 Dataset Utilizado  

Foi utilizado o **Heart Disease Dataset**, amplamente empregado em pesquisas acadêmicas de aprendizado de máquina aplicado à cardiologia.

O dataset contém **1026 registros clínicos de pacientes**, com variáveis como:

- `age` – idade
- `sex` – sexo
- `cp` – tipo de dor torácica
- `trestbps` – pressão arterial em repouso
- `chol` – colesterol sérico
- `fbs` – glicemia em jejum
- `restecg` – resultado do eletrocardiograma em repouso
- `thalach` – frequência cardíaca máxima
- `exang` – angina induzida por exercício
- `ca` – número de vasos principais afetados
- `target` – presença de doença cardíaca

## 🏥 Relevância Clínica  

Variáveis como idade, pressão arterial e colesterol são fatores clássicos de risco cardiovascular. A presença de dor torácica e angina induzida por esforço são indicadores sintomáticos importantes.  

A variável `target`, que indica a presença ou ausência de doença cardíaca, permite o treinamento de modelos supervisionados de classificação para previsão de risco cardiovascular.

## 🔗 Acesso ao Dataset  

O conjunto completo de dados está disponível no link abaixo:  

👉 **COLE AQUI O LINK DO SEU GOOGLE DRIVE**

---

# 📚 Parte 2 – Dados Textuais (NLP)  

Foram selecionados dois textos científicos relacionados à saúde cardiovascular:

1. Artigo sobre COVID-19 em pacientes com Doença Cardiovascular (SciELO)
2. Artigo sobre fatores de risco e medidas antropométricas associadas à DCV (BVS)

Os arquivos `.txt` encontram-se na pasta `docs/` deste repositório.

## 🧠 Possibilidades de Análise com NLP  

Esses textos poderão ser explorados por algoritmos de Processamento de Linguagem Natural para:

- Extração automática de sintomas
- Identificação de fatores de risco
- Classificação de tópicos clínicos
- Análise de termos médicos recorrentes
- Construção futura de assistente virtual médico

Essa abordagem permitirá integrar informações clínicas textuais com dados estruturados, fortalecendo o ecossistema inteligente do CardioIA.

---

# 🖼 Parte 3 – Dados Visuais (Visão Computacional)  

Foram reunidas **197 imagens de eletrocardiogramas (ECG)**, superando o mínimo exigido de 100 imagens.

O ECG é um exame fundamental para avaliação da atividade elétrica cardíaca, sendo amplamente utilizado na detecção de arritmias, isquemias e outras alterações cardíacas.

## 🤖 Aplicação em Visão Computacional  

As imagens poderão ser utilizadas para:

- Detecção de padrões elétricos
- Identificação de arritmias
- Segmentação das ondas P, QRS e T
- Classificação entre exames normais e anormais
- Treinamento de redes neurais convolucionais (CNNs)

## 🔗 Acesso às Imagens  

O conjunto completo de imagens está disponível no link abaixo:

👉 **COLE AQUI O LINK DA PASTA DO DRIVE**

---

# 🛡 Governança de Dados e Considerações Éticas  

Todos os dados utilizados são públicos ou anonimizados, não contendo informações pessoais identificáveis, respeitando princípios de privacidade e governança de dados.

Reconhece-se que datasets públicos podem apresentar vieses demográficos, como predominância de determinado sexo ou faixa etária, o que pode impactar o desempenho de modelos de Machine Learning.  

Essas limitações serão consideradas em fases futuras do projeto para garantir maior equidade, robustez e responsabilidade na aplicação da Inteligência Artificial na área da saúde.

---

# 🚀 Conclusão  

Nesta fase, foi construída a base estruturada de dados numéricos, textuais e visuais que permitirá, nas próximas etapas do projeto CardioIA, o desenvolvimento de modelos inteligentes voltados à triagem, diagnóstico e apoio à decisão clínica.

A integração entre dados estruturados, linguagem natural e imagens médicas fortalece a construção de um ecossistema digital aplicado à cardiologia moderna.
