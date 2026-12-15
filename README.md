# Mapeamento Sistemático da Literatura (MSL): Soluções de Software Escaláveis para Rastreamento e Monitoramento RFID com Dados Espaço-Temporais

Este repositório reúne os artefatos de protocolo, triagem e extração de dados referentes ao Mapeamento Sistemático da Literatura (MSL) desenvolvido na *Universidade Tecnológica Federal do Paraná (UTFPR) — Campus Campo Mourão*.

O objetivo da pesquisa é identificar, categorizar e analisar criticamente arquiteturas de software, tecnologias e estratégias utilizadas para conferir escalabilidade ao processamento de grandes volumes de dados provenientes de sensores RFID georreferenciados.

---

## Questões de Pesquisa (RQs)

* *RQ1:* Quais arquiteturas, tecnologias e estratégias de software têm sido utilizadas para proporcionar escalabilidade no processamento de grandes volumes de dados provenientes de sensores RFID com georreferenciamento?
* *RQ2:* Quais métricas e critérios são utilizados para avaliar a escalabilidade e o desempenho dessas soluções?
* *RQ3:* Quais resultados, vantagens, limitações e gargalos são reportados pelas soluções encontradas?
* *RQ4:* Qual é o estado atual da literatura sobre softwares escaláveis aplicados a dados RFID georreferenciados e quais lacunas de pesquisa podem ser identificadas?

---

## Protocolo de Busca e Triagem

* *Base de Dados Primária:* IEEE Xplore
* *Recorte Temporal:* Publicações a partir de 2010
* *String de Busca (aplicada ao *Document Title):**

text
("Document Title":"RFID" OR "Document Title":"Radio Frequency Identification" OR "Document Title":"sensor data" OR "Document Title":"geotagged" OR "Document Title":"Kafka") AND ("Document Title":"architecture" OR "Document Title":"middleware" OR "Document Title":"scalable" OR "Document Title":"distributed" OR "Document Title":"big data" OR "Document Title":"massive" OR "Document Title":"large-scale" OR "Document Title":"stream processing" OR "Document Title":"repository")


### Funil de Seleção
1. *Busca Inicial:* 509 artigos recuperados.
2. *Filtro 1 (Leitura de Título e Resumo):* 15 estudos pré-selecionados mediante aplicação dos Critérios de Inclusão (CI1–CI4) e Exclusão (CE1–CE6).
3. *Filtro 2 (Leitura Completa):* 9 estudos primários selecionados para extração integral e 6 estudos classificados como literatura de contraste.

---

## Estrutura do Repositório

* planilha_organizacao_msl.xlsx (ajuste para o nome exato do seu arquivo): Planilha contendo:
  * *Aba de Triagem Geral:* Registro dos 509 artigos retornados pela string de busca e status no Filtro 1.
  * *Aba de Elegibilidade (Filtro 2):* Avaliação detalhada dos 15 estudos lidos na íntegra, justificando aceites e exclusões (CE1 a CE6).
  * *Aba de Extração de Dados:* Mapeamento estruturado dos 9 estudos primários por paradigma arquitetural, ingestão, indexação/persistência e respostas às RQs.

---

## Status Atual da Pesquisa (Ciclo 2)

* [x] Definição do protocolo, questões de pesquisa e string de busca.
* [x] Coleta inicial na base IEEE Xplore (509 registros).
* [x] Aplicação do Filtro 1 (títulos e resumos) e Filtro 2 (leitura completa).
* [x] Extração e síntese da *RQ1* (Arquiteturas, tecnologias e estratégias de escalabilidade).
* [x] Consolidação da *RQ2* (Métricas e critérios de avaliação).
* [x] Consolidação da *RQ3* (Resultados, vantagens e gargalos técnicos).
* [x] Consolidação da *RQ4* (Estado da arte e lacunas de pesquisa).

---

## Autor

*Matheus Henrique Imberio*
