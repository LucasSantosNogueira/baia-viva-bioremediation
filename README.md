# Projeto Baía Viva: Sistema Integrado de Microalgas e Pirólise 🌊🌱

Este repositório documenta o projeto desenvolvido na disciplina de **Introdução aos Processos Químicos e Bioquímicos (IPQB)** da Escola de Química da UFRJ.

O objetivo foi projetar um sistema de **fitorremediação** para a Baía de Guanabara, acoplado a uma unidade de conversão energética.

## ⚠️ O Problema
A Baía de Guanabara enfrenta níveis críticos de eutrofização (excesso de N e P) e contaminação por metais pesados (Cu, Cd, Pb), provenientes de descartes industriais e domésticos.

## 💡 A Solução Proposta
Um sistema em duas etapas:
1.  **Tratamento:** Uso de microalgas (*Nannochloropsis sp.*) em Fotobiorreatores Tubulares para absorção de contaminantes.
2.  **Energia:** Conversão da biomassa algal gerada em biocombustíveis através de Pirólise.

## ⚙️ Fluxograma do Processo

O processo foi modelado seguindo as etapas:
`Água Poluída` -> `Gradeamento` -> `Decantação` -> `Biorreator (Crescimento)` -> `Filtração` -> `Secagem` -> `Reator de Pirólise`

### Dados Técnicos e Balanço de Massa (Estimado)

| Parâmetro | Entrada / Detalhe | Saída / Produto |
| :--- | :--- | :--- |
| **Microalga Selecionada** | *Nannochloropsis sp.* (Alta tolerância à salinidade) | Biomassa rica em lipídios (40-60%) |
| **Fluxo de Água** | 4.545 L/dia (Rica em Nitrogênio/Fósforo) | 4.545 L/dia (Água Tratada) |
| **Processo de Secagem** | Prensagem + Estufa (Umidade alvo < 10%) | Biomassa Seca (~43,5 g/dia) |
| **Reator de Pirólise** | Operação a ~450-550°C (Ausência de O2) | **Bio-óleo** (16,6 g/dia) + **Biochar** (13,0 g/dia) |

## 🔄 Economia Circular
O projeto se alinha aos ODS da ONU (Objetivo 6 - Água Limpa), fechando o ciclo:
* Os gases residuais da pirólise alimentam energeticamente a estufa de secagem.
* A água residual da prensagem retorna ao início do tratamento.
* O resíduo final (Biochar) pode ser utilizado para fixação de carbono no solo.

## 📂 Arquivos
* `Projeto Grupo 3 2°apresentação.pdf` - Apresentação completa com referencial teórico, dimensionamento e referências bibliográficas.
