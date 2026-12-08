# desafio-phishing-setoolkit

Documentação de um laboratório de estudos sobre phishing e análise técnica do SEToolkit no Kali Linux.

## Sobre o desafio

Este projeto foi desenvolvido como parte de um desafio prático da DIO, cujo objetivo era explorar o uso do SEToolkit em uma atividade relacionada à engenharia social e ao phishing.
A proposta original envolvia a criação de uma página falsa do facebook para demonstrar os riscos relacionados ao roubo de credenciais.

## Objetivos

- Explorar o funcionamento do SEToolkit.
- Aplicar conceitos estudados em cibersegurança.
- Investigar possíveis problemas técnicos durante a execução da ferramenta.
- Documentar o processo de investigação e os resultados obtidos.

## Ambiente utilizado

- Sistema operacional: Kali Linux
- Virtualização: Oracle VirtualBox
- Memória RAM: 2 GB
- Espaço livre em disco: aproximadamente 15 GB
- Rede: Bridge
- SEToolkit: 8.1.3+git20260604-0kali1
- Python: 3.14.7

## Desenvolvimento e resultados

Durante a realização do desafio, foram feitas tentativas de execução do SEToolkit e verificações relacionadas à instalação, às dependências e ao funcionamento da ferramenta.

A atividade prática não foi concluída como proposto. Foram encontradas falhas durante a execução, incluindo um erro relacionado ao mecanismo multiprocessing do Python. A investigação permitiu localizar o trecho correspondente no código-fonte e levantar uma possível incompatibilidade com o Python 3.14, embora essa hipótese não tenha sido confirmada definitivamente.
