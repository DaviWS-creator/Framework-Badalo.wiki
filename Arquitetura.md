# 2 - Arquitetura

## Como o Badalo funciona por dentro?

O Badalo segue o padrão **publicador-assinante** (também chamado de *Observer*): quem avisa (publica) não conhece quem ouve (assina). Os dois só se encontram por meio de um **nome de evento**, como `PedidoCriado`.

**Analogia:** pense em um sino de igreja. Quem toca o sino não sabe quem está ouvindo. Um fiel vai rezar, outro olha as horas, outro só segue com o dia. Cada um reage à sua maneira, e se alguém parar de ouvir, o sino continua tocando.

## Os 3 conceitos principais

| Conceito | O que é | Analogia |
|---|---|---|
| **Evento** | Um aviso com nome e dados (`PedidoCriado`, `EstoqueBaixo`) | A badalada |
| **Tratador** | Função que reage a um evento | Quem ouve o sino |
| **Despachante** | O coração do framework: recebe o evento e chama os tratadores | O badalo |

## Esquema geral

```mermaid
flowchart LR
    A[Código do sistema<br/>criarPedido] -->|disparar PedidoCriado| B((Badalo<br/>Despachante))
    B --> C[Tratador 1<br/>Gravar log]
    B --> D[Tratador 2<br/>Atualizar contador]
    B --> E[Tratador 3<br/>Enviar notificação]
    B -.registra.-> F[(MySQL<br/>histórico e fila)]
```

Repare que `criarPedido` só tem uma seta, para o Badalo. Ele nunca fala diretamente com os tratadores.

## O caminho de um evento

Quando o código chama `$badalo->disparar('PedidoCriado', $dados)`, acontece isto:

1. **Identifica o evento:** confere se existe um nome e uma chave única.
2. **Evita repetição:** se a chave única já foi processada, o evento é ignorado (veja o quadro abaixo).
3. **Fila (opcional):** o evento pode ser guardado no MySQL para ser processado depois.
4. **Chama os tratadores:** um a um, na ordem definida.
5. **Aplica os filtros:** um tratador só roda se sua condição for verdadeira (ex.: pedido acima de R$ 100).
6. **Protege contra falhas:** se um tratador der erro, o erro é anotado e os próximos continuam.
7. **Registra o resultado:** o histórico fica salvo no MySQL para consulta.

## Três ideias que ajudam a entender

* **Log:** o "caderno de registros" do sistema. Cada evento e cada resultado são anotados com data e hora, para consulta posterior.
* **Fila:** em vez de reagir na hora, o Badalo anota o evento em uma lista e processa depois, como um pedido que espera a vez na cozinha.
* **Chave única (idempotência):** cada evento pode ter uma "identidade". Se o mesmo evento chegar duas vezes por engano (um clique duplo, por exemplo), o Badalo reconhece e processa apenas uma vez.

## Estrutura de pastas (exemplo)

```
Framework-Badalo/
├── nucleo/          ← o framework (não muda entre projetos)
│   ├── Badalo.php
│   └── ...
├── config/          ← eventos e tratadores de cada projeto
└── exemplos/        ← as duas aplicações de demonstração
```

Essa separação entre **núcleo** e **aplicação** permite usar o mesmo framework em projetos diferentes, sem alterar o núcleo.

⬅️ Anterior: [Visão Geral](https://github.com/DaviWS-creator/Framework-Badalo/wiki/Vis%C3%A3o-Geral)
➡️ Próxima: Instalação e Setup