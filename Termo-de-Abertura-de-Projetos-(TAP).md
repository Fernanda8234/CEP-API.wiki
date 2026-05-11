## Simulador de busca de CEP

| Versão | Data | Autor | Nota de Revisão |
|--------|------|-------|-----------------|
|1.0|11/05/2026|Fernanda|Criação da TAP|

## Objetivos do Projeto
Desenvolver uma aplicação para simular o preenchimento de endereços pelo CEP digitado

## Justificativa do projeto
Desenvolver uma aplicação para preencher endereços de forma automática após inserir o CEP 

## Descrição do Projeto

### Necessidades de negócio

    Agilizar o preenchimento de endereços em formulários de cadastro, reduzindo erros de digitação.

    Melhorar a experiência do usuário ao evitar que ele preencha manualmente rua, bairro, cidade e UF.

### Requisitos

    Campo para digitar o CEP com formatação automática (XXXXX-XXX)

    Botão ou ação automática (ao sair do campo) para realizar a busca

    Preenchimento automático dos campos:

        Rua

        Bairro

        Cidade

        Estado (UF)

    Tratamento de erros (CEP inválido, não encontrado ou sem conexão)

    Campo opcional para número e complemento (não são retornados pela API)

## Equipe do Projeto

| Equipe | Responsabilidade | Nível de Autoridade |
|------|----------------|-------------------|
|Fernanda Mota|Alta|Alta|

## Gerente do Projeto:
Patrocinadores: Fernando Leonid / Yuri Komuta

## Premissas e Restrições 
| Premissas | Restrições |
|-----------|------------|
|A BrasilAPI estará disponível e funcionando durante o desenvolvimento | O projeto não terá banco de dados, os dados vêm apenas da API|

## Entregáveis
GET

    Campos de formulário funcionais

    Integração com BrasilAPI

## Marcos
| Marco | Previsão | Descrição |
|-------|----------|-----------|
Implementação da API com JavaScript no HTML com inputs | Dia 1 | Criar  os campos de formulário (CEP, rua, bairro, cidade, UF, número) e integrar a API BrasilAPI para buscar e preencher os endereços  automaticamente|
Configuração do CSS | Dia 2 | Aplicar estilos visuais: layout responsivo, cores, fontes, botões, espaçamentos, feedback de loading e mensagens de erro|
Testes e correções | Dia 3 | Testar  com diferentes tipos de CEP: válido (ex: 01001000), inválido (ex:  00000000), não encontrado (ex: 99999999) e simular falha de API. Corrigir eventuais quebras no código|

## Riscos

| Risco | Descrição | Impacto |
|-------|-----------|---------|
| **Quebras no código** | Erros de sintaxe, lógica ou integração podem interromper a funcionalidade | Alto |
| **CEP não encontrado na API Brasil** | A API pública pode retornar vazio ou erro 404 para CEPs válidos, mas não cadastrados na base | Médio |
| **API fora do ar** | Indisponibilidade da API externa (BrasilAPI) | Alto |


## Fluxo de Caixa do Projeto
Sem Caixa