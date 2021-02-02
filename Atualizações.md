Duas vantagens das PWAs:
1. A app é guardada em cache, e não é novamente descarregada (apenas os dados que usa, como por exemplo o conteúdo da escala, são);
2. A sua atualização é, normalmente, transparente para o utilizador.

As atualizações do MENA ocorrem da seguinte forma:  
1. A cada vez que a app é aberta, um pequeno ficheiro chamado manifesto é descarregado, contendo o número da versão mais atual da aplicação.
   1. Se este número for igual ao da app em memória, a app não é descarregada novamente e a utilização continua com a versão em cache.
   2. Se se verificar que a app está desatualizada, a nova versão é silenciosamente descarregada. A nova versão apenas passa a versão ativa quando a anterior já não estiver a ser usada (for totalmente fechada).

Ou seja, atualizar o MENA implica sempre abri-lo duas vezes. Uma para detetar e descarregar a nova versão, a outra para fazer a transição entre a versão antiga e a nova.

Caso haja problemas com atualizações ou a app apareça em branco ao abrir, uma solução que normalmente funciona é apagar a app da cache no browser em que está a ser utilizada. Este procedimento varia de browser para browser. A documentação do browser tem informações sobre como este procedimento deve ser efetuado.