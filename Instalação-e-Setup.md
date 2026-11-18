# 3 - Instalação e Setup

Neste guia você vai preparar o computador e deixar o Badalo pronto para uso, em poucos passos.

## O que você precisa ter instalado

| Programa | Para que serve | Como conferir |
|---|---|---|
| **PHP 8.0 ou superior** | Roda o framework | `php -v` |
| **MySQL** (ou MariaDB) | Guarda o histórico e a fila de eventos | `mysql --version` |
| **Git** | Baixa o projeto do GitHub | `git --version` |

> 💡 **Dica:** instalando o [XAMPP](https://www.apachefriends.org), você já ganha PHP e MySQL de uma vez. Depois de instalar, abra o painel do XAMPP e clique em **Start** em **Apache** e **MySQL**.

## Passo a passo

### Passo 1: Baixe o projeto

Abra o terminal (no Windows, o *Prompt de Comando* ou o *PowerShell*) e digite:

```bash
git clone https://github.com/DaviWS-creator/Framework-Badalo.git
cd Framework-Badalo
```

> Se preferir, clique em **Code → Download ZIP** no GitHub e extraia a pasta dentro de `htdocs` (no XAMPP).

### Passo 2: Crie o banco de dados

O Badalo usa o MySQL para guardar o **histórico** dos eventos e a **fila**. haverá um arquivo sql que vc pode executar ou, Abra o phpMyAdmin (`http://localhost/phpmyadmin`), vá na aba **SQL** e execute:

```sql
CREATE DATABASE badalo CHARACTER SET utf8mb4;
USE badalo;

CREATE TABLE eventos_log (
    id INT AUTO_INCREMENT PRIMARY KEY,
    evento VARCHAR(100) NOT NULL,
    dados TEXT,
    chave_unica VARCHAR(100) UNIQUE,
    status VARCHAR(20) NOT NULL,
    criado_em DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE fila_eventos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    evento VARCHAR(100) NOT NULL,
    dados TEXT,
    processado TINYINT DEFAULT 0,
    criado_em DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

> A coluna `chave_unica` é `UNIQUE`: é ela que impede o mesmo evento de ser processado duas vezes.

### Passo 3: Configure a conexão

Abra o arquivo de configuração e informe os dados do seu MySQL:

```php
// config/banco.php
return [
    'host'  => 'localhost',
    'banco' => 'badalo',
    'user'  => 'root',
    'senha' => '',        // no XAMPP, a senha padrão é vazia
];
```

### Passo 4: Teste se está funcionando

Na pasta do projeto, inicie o servidor do PHP:

```bash
php -S localhost:8000
```

Abra o navegador em `http://localhost:8000/exemplos/` e, se a página carregar sem erros, o Badalo está instalado. 🔔

## Erros comuns (e como resolver)

| Erro | Causa provável | Solução |
|---|---|---|
| `'php' não é reconhecido como comando` | O PHP não está no PATH | Use o terminal do XAMPP ou adicione `C:\xampp\php` ao PATH do Windows |
| `SQLSTATE[HY000] [2002]` | O MySQL não está ligado | Clique em **Start** no MySQL, no painel do XAMPP |
| `Access denied for user` | Usuário ou senha errados | Confira `config/banco.php` |
| `Unknown database 'badalo'` | O banco não foi criado | Refaça o Passo 2 |
| `Address already in use` | A porta 8000 está ocupada | Troque por outra: `php -S localhost:8080` |

⬅️ Anterior: [Arquitetura](https://github.com/DaviWS-creator/Framework-Badalo/wiki/Arquitetura)
➡️ Próxima página: Tutorial Prático