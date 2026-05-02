# Araçá Grill - TODO

## Base de Dados
- [x] Schema de registos com tipos EXTRA e MÚSICO
- [x] Campos obrigatórios e opcionais definidos
- [x] Migrations geradas

## Backend (tRPC)
- [x] Procedimento para criar registo (EXTRA ou MÚSICO)
- [x] Procedimento para listar registos do dia
- [x] Procedimento para marcar como PAGO
- [x] Procedimento para marcar como LANÇADO
- [x] Procedimento para excluir registo
- [x] Procedimento para gerar texto de cópia (sem valores)
- [x] Procedimento para gerar HTML de impressão (individual e lote)
- [x] Testes unitários para procedimentos críticos

## Frontend - Estrutura
- [x] Layout base com 3 abas (Cadastrar, Lista do Dia, Ações)
- [x] Estilo cyberpunk neon (preto profundo, rosa neon, ciano elétrico)
- [x] Tipografia bold geométrica com efeitos de brilho
- [x] Componentes HUD com linhas técnicas e colchetes de canto

## Frontend - Aba Cadastrar
- [x] Seletor de tipo (EXTRA / MÚSICO) com toggle visual
- [x] Campos condicionais para EXTRA (nome, setor, turno)
- [x] Campo setor com opções pré-definidas + OUTRO
- [x] Campo valor (obrigatório)
- [x] Conversão automática para maiúsculas
- [x] Validação de campos obrigatórios
- [x] Botão SALVAR com feedback visual

## Frontend - Aba Lista do Dia
- [x] Exibição de registos com descrição, valor, status
- [x] Barra de total do dia
- [x] Botões de ação (PAGO, LANÇADO, Imprimir, Excluir)
- [x] Status visual com cores e efeitos neon
- [x] Risco visual para itens LANÇADO
- [x] Exibição de hora de pagamento
- [x] Auto-refresh a cada 30 segundos
- [x] Indicador visual de carregamento

## Frontend - Aba Ações
- [x] Botão "Copiar Texto" (sem valores)
- [x] Botão "Imprimir Todos"
- [x] Feedback visual após cópia/impressão

## Funcionalidades Transversais
- [x] Persistência em base de dados
- [x] Sincronização em tempo real
- [x] Tratamento de erros com toast notifications
- [x] Responsividade mobile-first
- [x] Impressão térmica (80mm) com layout correto

## Testes
- [x] Testes unitários backend (criados, aguardando execução após migration)
- [ ] Testes de integração frontend-backend (bloqueado pela migration)
- [ ] Testes de impressão (bloqueado pela migration)
- [ ] Validação de dados (bloqueado pela migration)

## Deploy
- [x] Checkpoint inicial (criado: 15c95db8)
- [ ] Executar migration SQL para criar tabela payment_records
- [ ] Validar CRUD completo após migration
- [ ] Executar testes unitários
- [ ] Documentação de uso

## Bloqueadores
- **CRÍTICO:** Tabela `payment_records` não foi criada na base de dados. Executar SQL em drizzle/0001_awesome_ser_duncan.sql
