# 🛠️ Process Mining - Incident Management

Projeto desenvolvido no âmbito da unidade curricular **Fundamentos de Ciência de Dados** do **Mestrado em Controlo de Gestão e Ciência de Dados (IPV/ESTGL, 2025/2026)**.

O objetivo deste trabalho consiste na aplicação de técnicas de **Process Mining** para analisar um processo de gestão de incidentes em sistemas de IT Service Management, recorrendo a um event log real para descobrir, visualizar e interpretar o comportamento do processo.

## 👥 Autores

* Hélder Vieira (nº 23678)

## 📖 Enquadramento

Com a crescente digitalização dos sistemas de informação, é possível registar automaticamente todas as atividades realizadas durante a execução de um processo. Estes registos, conhecidos como *event logs*, constituem a base das técnicas de Process Mining.

Neste projeto é analisado um processo de **Incident Management**, permitindo compreender os fluxos reais de execução, identificar variantes do processo e analisar o seu desempenho.

## 🎯 Objetivos

* Explorar e preparar um event log para análise;
* Aplicar técnicas de Process Mining;
* Descobrir modelos de processo a partir dos dados;
* Identificar padrões e variantes de execução;
* Analisar relações entre atividades e desempenho do processo.

## 📂 Dados

Os dados utilizados provêm do dataset público **Process Mining Event Log – Incident Management**, disponível na plataforma Kaggle.

Link de acesso ao dataset : https://www.kaggle.com/datasets/albertopmd/process-mining-event-log-incident-management?utm_source=chatgpt.com

O conjunto de dados contém informação sobre:

* Identificador do caso (incidente);
* Atividades executadas;
* Timestamps dos eventos;
* Recursos envolvidos;
* Atributos associados aos incidentes.

## 🛠️ Tecnologias Utilizadas

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* PM4Py
* Jupyter Notebook

## 📊 Análises Realizadas

* Análise exploratória do event log;
* Distribuição de atividades e casos;
* Visualização temporal dos eventos;
* Descoberta de processos através de Directly-Follows Graphs (DFG);
* Análise de performance do processo;
* Geração de modelos Petri Net;
* Construção de Process Trees;
* Modelação BPMN.

## 📈 Visualizações Produzidas

O notebook inclui:

* Histogramas e gráficos de distribuição;
* Timelines de eventos;
* Directly-Follows Graphs (DFG);
* DFG de Performance;
* Petri Nets;
* Process Trees;
* Diagramas BPMN.

## ✅ Conclusões

A aplicação de técnicas de Process Mining permitiu compreender a estrutura real do processo de gestão de incidentes, identificar os percursos mais frequentes e observar a existência de variantes e ciclos de execução.

Os modelos descobertos fornecem uma representação visual e interpretável do processo, constituindo uma ferramenta útil para análise, monitorização e melhoria contínua de processos organizacionais.

## 📄 Licença

Este projeto tem fins exclusivamente académicos e utiliza dados públicos disponibilizados através da plataforma Kaggle.
