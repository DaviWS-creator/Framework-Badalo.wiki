# 1 - Visão Geral

## O que é o Badalo?

O **Badalo** é um framework para criar **sistemas de eventos e
notificações**. Ele é escrito em **PHP** e usa **MySQL** para guardar
o histórico e a fila de eventos.

O nome vem do sino: o *badalo* é a peça que bate dentro do sino e faz
o som que avisa a todos. No framework é igual: quando algo importante
acontece, o Badalo "toca o sino", e quem estiver interessado escuta e
reage.

##Qual o problema ele resolve?

Sem usar nosso framework, quando algo importante acontece (como um pedido
criado), o programador escreve tudo no mesmo lugar:

    function criarPedido($dados) {
        salvarPedido($dados);
        gravarLog($dados);
        atualizarContador($dados);
        enviarEmail($dados);
    }

O problema: `criarPedido` **conhece e depende** de todas as outras partes.
Para adicionar um SMS, é preciso mexer nela. Se o e-mail falhar, pode
derrubar o resto. O código vira uma bagunça.

Com o Badalo, a função só **toca o sino**:

    function criarPedido($dados) {
        salvarPedido($dados);
        $badalo->disparar('PedidoCriado', $dados);
    }

Quem quiser reagir ao aviso se cadastra por conta própria. Novos
comportamentos entram **sem alterar** o código que já funciona.




