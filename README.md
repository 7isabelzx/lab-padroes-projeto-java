# Padrões de Projeto com Java

Projeto do desafio final de Padrões de Projeto (Design Patterns), feito em Java puro.
Baseado no laboratório da Digital Innovation One, com melhorias minhas.

## Padrões usados

### Singleton
Garante que uma classe tenha **uma única instância**. No projeto há três versões:
Lazy, Eager e Lazy Holder.

### Strategy
Permite **trocar o comportamento** de um objeto sem mudar a classe dele.
O robô pode se mover de forma normal, defensiva, agressiva ou furtiva.

### Facade
Esconde um processo complicado atrás de **um comando simples**.
Aqui, ao salvar um cliente, a facade busca o CEP e grava no CRM.

## O que eu adicionei
- Novo comportamento no Strategy: `ComportamentoFurtivo`

## Como rodar
1. Instale o JDK 17 ou superior
2. Abra a pasta no VS Code com o Extension Pack for Java
3. Execute a classe `Test`

## Autora
Isabel Machado