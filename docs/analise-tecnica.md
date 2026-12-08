Ambiente utilizado

A atividade foi realizada em uma máquina virtual com Kali Linux, utilizando o Oracle VirtualBox. O ambiente contava com 2 GB de memória RAM, aproximadamente 15 GB de espaço livre em disco e conexão de rede configurada no modo Bridge.

As ferramentas e versões utilizadas foram o SEToolkit 8.1.3+git20260604-0kali1 e o Python 3.14.7. O SEToolkit já estava presente no ambiente após a instalação do Kali Linux. Durante a investigação, foram verificadas sua versão e a versão do Python utilizada pelo sistema.

Verificações realizadas

Durante a investigação, foram realizadas algumas verificações para identificar possíveis problemas na instalação e nas dependências da ferramenta. O comando apt-get check foi executado sem apresentar erros. A verificação dos arquivos do pacote SEToolkit, utilizando dpkg -V set, também não apontou alterações. Porém, o comando python3 -m pip check identificou conflitos e dependências ausentes em alguns pacotes Python instalados no sistema. Isso indica inconsistências no ambiente Python, embora não seja possível afirmar que elas sejam diretamente responsáveis pela falha encontrada.

Problema identificado

Durante a inicialização do SEToolkit, foi apresentada a seguinte mensagem:

<code>Can't pickle local object 'show_banner.&lt;locals&gt;.pull_version'</code>

Para investigar o problema, foi realizada uma análise do código-fonte da ferramenta. No arquivo setcore.py, foi localizada a função show_banner(), que contém uma função interna chamada pull_version(). Também foi identificado que essa função é utilizada como destino de um processo criado por meio de multiprocessing.Process(). O erro provavelmente está relacionado ao mecanismo de serialização do Python, chamado Pickle. Esse mecanismo permite que determinados objetos sejam preparados para serem utilizados em processos separados. Entretanto, funções definidas dentro de outras funções, como pull_version(), apresentam limitações nesse processo de serialização.

Possível incompatibilidade

Uma das hipóteses consideradas durante a investigação foi uma possível incompatibilidade entre a implementação do SEToolkit e o comportamento do multiprocessing no Python 3.14. Nessa versão do Python, o método padrão de inicialização de processos foi alterado em sistemas POSIX compatíveis, passando a utilizar forkserver. Essa mudança pode afetar programas que dependem de funções locais em processos separados. A mensagem encontrada é compatível com esse tipo de problema, mas não foi realizado um teste que comprovasse definitivamente essa relação.

Resultado da atividade

Apesar de o SEToolkit já estar disponível no ambiente, não foi possível concluir a execução prática proposta pelo desafio. Durante as tentativas, a ferramenta apresentou falhas. A clonagem de página chegou a funcionar parcialmente, avançando até o carregamento da página, mas não passou dessa etapa. Não foi possível concluir o funcionamento esperado da atividade. Além disso, os outros testes realizados anteriormente falharam completamente. A investigação permitiu identificar um erro relacionado ao multiprocessing, localizar o trecho correspondente no código-fonte e levantar uma possível questão de compatibilidade com o Python 3.14. Entretanto, não foi comprovado que esse erro específico tenha
