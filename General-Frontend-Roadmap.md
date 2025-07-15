## **Visão Geral do Projeto**

**Duração**: 3 meses (12 semanas)

**Equipe**: 3 pessoas (Full-stack developers)

**Stack**: React/Tailwind (Frontend), Node.js/FeathersJS (Backend), Supabase (DB/Auth), BrightData (APIs), Render (Hosting)

## Layout
> https://motiff.com/file/KYYMYwYg8uCcUZeAfIYgPms?nodeId=0%3A1&type=dev
* tech@42sp.org.br
* Bs6o$MSLyn9P8#

## Configuração inicial de máquina
* Instalação do NVM para administrar versões de nodejs
* Versão de nodejs > 24
* Chrome com a extensão React Dev tools
* VScode para codar com extensões (eslint, prettier, tailwind css) se quiserem usar a extensão do github copilot pra ajudar na ajuda de código, podem usar.
* Postman para testar as conexões de API
* Gerar sua chave publica ssh (se não tiver) para registrar no github e clonar repositório.

## Boas práticas
* Usaremos 3 branch (main, staging e developer)
  *  Main (branch em produção, não é permitido commitar diretamente a essa branch, somente pull request. É necessária a aprovação de um membro)
  * Staging (ambiente de teste, não é permitido commitar diretamente a essa branch, somente pull request. É necessária a aprovação de um membro)
  * Developer (ambiente de desenvolvimento, pode ser feito commits diretamente sem aprovação)
* Fluxo deverá ser, commits na branch de developer, assim que tiver satisfeito com o código, fazer um pull request das alterações para staging. Os pull requests da staging pra main só acontecerão quando o aplicativo for validado no ambiente de teste)
* Tentar deixar as funções comentadas para fácil organização

## Links úteis
* > https://ui.shadcn.com/ (componentes)
* > https://tailwindcss.com/ (estilos)
* > https://www.youtube.com/watch?v=er_QPBldsXE (Aula exemplo e práticas)

## **Fases do Projeto**

### **Fase 1: Setup e Infraestrutura (Semanas 1-2)**

- Configuração do ambiente de desenvolvimento
- Setup do repositório Git
- Configuração inicial do Supabase
- Setup básico do projeto FeathersJS
- Configuração inicial do React com Tailwind
- Integração Supabase para autenticação

### **Fase 2: Módulo de Importação (Semanas 3-4)**

- Desenvolvimento da interface de importação
- Criação de endpoints para upload/processamento de dados
- Implementação de validação de dados
- Armazenamento dos dados no Supabase
- Testes de importação com dados de exemplo

### **Fase 3: Integração com APIs (Semanas 5-7)**

- Configuração da integração com BrightData
- Implementação da consulta ao LinkedIn API
- Desenvolvimento do mecanismo de polling para resultados
- Implementação da consulta ao Glassdoor API
- Criação do cache local para dados do Glassdoor

### **Fase 4: Módulo de Scraping Agendado (Semanas 8-9)**

- Desenvolvimento da interface de agendamento
- Implementação do sistema de filas/tarefas agendadas
- Integração com o mecanismo de scraping
- Notificações de status das tarefas
- Monitoramento de execuções agendadas

### **Fase 5: Dashboard e Relatórios (Semanas 10-11)**

- Desenvolvimento dos componentes do dashboard
- Criação de visualizações de dados
- Implementação de filtros e buscas
- Geração de relatórios analíticos
- Otimização de performance para grandes datasets

### **Fase 6: Polimento e Entrega (Semana 12)**

- Testes finais e correção de bugs
- Otimizações de performance
- Documentação do sistema
- Preparação para deploy
- Deploy inicial no Render

## **Sprint Planning Semanal**

### **Sprint 1: Setup Inicial**

- Configurar ambientes de dev
- Criar estrutura básica do projeto
- Integrar Supabase com autenticação
- Configurar Supabase para dados iniciais

### **Sprint 2: Módulo de Importação (Parte 1)**

- Desenvolver interface de upload
- Criar parser para formatos comuns (CSV, Excel)
- Implementar validação básica de dados
- Armazenar dados no Supabase

### **Sprint 3: Módulo de Importação (Parte 2)**

- Adicionar tratamento de erros
- Implementar pré-visualização de dados
- Criar mecanismo de atualização parcial
- Desenvolver relatório de importação

### **Sprint 4: LinkedIn Integration (Parte 1)**

- Configurar acesso à API BrightData
- Implementar busca inicial no LinkedIn
- Criar sistema de polling para resultados
- Armazenar dados retornados

### **Sprint 5: LinkedIn Integration (Parte 2)**

- Refinar algoritmos de matching (alunos x perfis)
- Implementar tratamento de falsos positivos
- Criar sistema de revisão manual
- Desenvolver relatório de correspondências

### **Sprint 6: Glassdoor Integration**

- Implementar consulta à API Glassdoor
- Criar cache local de faixas salariais
- Desenvolver algoritmo de matching cargo/salário
- Implementar atualização periódica de dados

### **Sprint 7: Agendamento (Parte 1)**

- Desenvolver interface de agendamento
- Criar sistema de filas de tarefas
- Implementar execução periódica de scrapes
- Configurar notificações de status

### **Sprint 8: Agendamento (Parte 2)**

- Adicionar priorização de tarefas
- Implementar retry automático para falhas
- Criar histórico de execuções
- Desenvolver monitoramento de recursos

### **Sprint 9: Dashboard (Parte 1)**

- Criar visualizações principais
- Implementar filtros básicos
- Desenvolver cards de resumo
- Configurar exportação de dados

### **Sprint 10: Dashboard (Parte 2)**

- Adicionar visualizações avançadas
- Implementar drill-down em dados
- Criar relatórios personalizáveis
- Otimizar performance com grandes datasets

### **Sprint 11: Polimento e Testes**

- Realizar testes de integração
- Otimizar performance
- Corrigir bugs críticos
- Preparar documentação inicial

### **Sprint 12: Deploy e Entrega**

- Configurar ambiente no Render
- Realizar deploy inicial
- Testes em produção
- Documentação final
- Handoff para equipe de operações

## **Distribuição de Tarefas**

Cada sprint terá tarefas distribuídas entre os 3 desenvolvedores de forma equilibrada, com cada membro responsável por:

1. Componentes de frontend (React/Tailwind)
2. Lógica de backend (FeathersJS/Node)
3. Integração com bancos/APIs (Supabase/BrightData)

As tarefas serão rotacionadas para garantir que todos os membros trabalhem em todas as áreas do sistema ao longo do projeto.

## **Métricas de Sucesso**

- Tempo de resposta <2s para operações críticas
- Importação de 10k+ registros em <5 minutos
- Atualização de dados via API em <24h após agendamento
- UI responsiva para desktop e mobile ( bonus )