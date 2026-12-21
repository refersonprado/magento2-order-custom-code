# Order Custom Code (Magento 2)

![PHP](https://img.shields.io/badge/PHP-%5E8.1-777BB4?style=flat-square&logo=php&logoColor=white)
![Magento 2](https://img.shields.io/badge/Magento%202-Module-EE672F?style=flat-square&logo=magento&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

Módulo para **Magento 2** que gera automaticamente um código identificador personalizado (`custom_code`) para cada pedido realizado na loja. O valor é persistido na tabela `sales_order` e disponibilizado no **frontend**, no **painel administrativo** e via **API**.

## Funcionalidades

- **Geração automática:** cria o código durante o checkout através do evento `sales_order_place_before`.
- **Padrão configurável:** segue o formato `{Prefixo}-{AnoMês}-{IncrementId}-{QuantidadeTotal}`.
- **Configuração via Admin:** ativação/desativação e definição do prefixo diretamente pelo painel.
- **Visibilidade completa:**
  - Página de sucesso do checkout.
  - Coluna dedicada na grid de pedidos (*Sales Grid*).
  - Bloco informativo na tela de detalhes do pedido no Admin.
- **Retroatividade via CLI:** comando de console para popular pedidos criados antes da instalação do módulo.

## Requisitos

- **PHP** `^8.1`
- **Magento 2** (`Magento_Sales` e `Magento_Checkout`)

## Instalação

### Via Composer (recomendado)

1. Adicione o pacote ao projeto (com o repositório configurado no seu `composer.json`):

```bash
composer require refersonprado/magento2-order-custom-code
```

2. Atualize os módulos:

```bash
bin/magento setup:upgrade
```

### Manual (`app/code`)

1. Crie a estrutura de diretórios `app/code/RefersonPrado/OrderCustomCode`.
2. Copie todos os arquivos do módulo para esse diretório.
3. Habilite e recompile o Magento:

```bash
bin/magento module:enable RefersonPrado_OrderCustomCode
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento setup:static-content:deploy
```

## Configuração

1. No painel Admin, acesse **Lojas → Configuração → Referson Prado → Order Custom Code**.
2. **Enable:** ativa ou desativa a geração automática do código.
3. **Prefix:** define o prefixo desejado (ex.: `VAL`).

## Comandos CLI

Para gerar códigos para pedidos criados antes da instalação do módulo:

```bash
bin/magento refersonprado:order:populate-custom-code
```

## Consultas SQL úteis

1. **Consultar pedido pelo `custom_code`:**

```sql
SELECT * FROM sales_order WHERE custom_code = 'VALOR-DO-CUSTOM-CODE';
```

2. **Limpar todos os códigos existentes:**

```sql
UPDATE sales_order
SET custom_code = ''
WHERE custom_code IS NOT NULL;
```

3. **Popular em massa pedidos antigos (sem `custom_code`):**

```sql
UPDATE sales_order
SET
    custom_code = CONCAT(
        'VAL', '-',
        DATE_FORMAT(created_at, '%Y%m'), '-',
        increment_id, '-',
        CAST(total_qty_ordered AS UNSIGNED)
    ),
    updated_at = NOW()
WHERE
    custom_code IS NULL OR custom_code = '';
```

## Licença

Distribuído sob a licença **MIT** — veja o arquivo [`LICENSE`](LICENSE) para mais detalhes.
