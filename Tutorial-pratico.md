# 4 - Tutorial Prático

## Meu primeiro evento com o Badalo

Neste tutorial você vai criar um evento chamado `PedidoCriado` e fazer duas coisas reagirem a ele: **gravar um log** e **mostrar uma notificação**.

## O código completo

Crie o arquivo `exemplos/primeiro_evento.php`:

```php
<?php
require_once __DIR__ . '/../nucleo/Badalo.php';

// 1. Cria o Badalo
$badalo = new Badalo();

// 2. Cadastra os tratadores (quem vai ouvir o sino)
$badalo->ouvir('PedidoCriado', function ($dados) {
    echo "📝 Log: pedido {$dados['id']} registrado.<br>";
});

$badalo->ouvir('PedidoCriado', function ($dados) {
    echo "🔔 Notificação: obrigado pela compra, {$dados['cliente']}!<br>";
});

// 3. Dispara o evento (toca o sino)
$badalo->disparar('PedidoCriado', [
    'id'      => 1,
    'cliente' => 'Maria',
    'valor'   => 150.00,
]);
```

## O que cada parte faz

| Trecho | O que faz |
|---|---|
| `require_once ...` | Carrega o núcleo do framework |
| `new Badalo()` | Cria o despachante, o "badalo" do sino |
| `ouvir('PedidoCriado', ...)` | Cadastra uma função para reagir a esse evento |
| `disparar('PedidoCriado', [...])` | Avisa que o evento aconteceu e envia os dados |

## Resultado esperado

Abra `http://localhost:8000/exemplos/primeiro_evento.php`. Você deve ver:

```
📝 Log: pedido 1 registrado.
🔔 Notificação: obrigado pela compra, Maria!
```

Duas reações diferentes e um único `disparar`. 🎉

## Experimente você mesmo

* **Adicione um terceiro tratador** (por exemplo, mostrar "Estoque atualizado") sem mexer no `disparar`.
* **Mude o nome do cliente** no array de dados e veja a notificação mudar.

## Erros comuns

| Erro | Causa provável | Solução |
|---|---|---|
| `Failed opening required` | Caminho do `require_once` errado | Confira se o arquivo `Badalo.php` está na pasta `nucleo/` |
| Nada aparece na tela | Nome do evento escrito diferente em `ouvir` e `disparar` | Os nomes precisam ser **idênticos**, inclusive maiúsculas |
| `Undefined array key` | Chave que não existe no array de dados | Confira se `id` e `cliente` foram enviados no `disparar` |
| `Class 'Badalo' not found` | O núcleo não foi carregado | Verifique o `require_once` |

⬅️ Anterior: Instalação e Setup
➡️ Próxima: Análise Crítica