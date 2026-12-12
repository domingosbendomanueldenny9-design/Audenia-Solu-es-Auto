# Audenia Soluções Auto

Site institucional e plataforma de gestão da empresa Audenia Soluções Auto.

## Repositório e páginas
- Site principal: `index.html`
- Administração da formação: `formacao-admin.html`
- Área administrativa: `admin/index.html`
- Gestão financeira: `admin-financeiro/index.html`
- Página de encaminhamento para o painel Tracking: `admin.html`

## Base de dados
- Projeto Supabase: **Audenia Financeiro**
- Referência: `ugdovbneolooyuyghcex`
- Este projeto contém inscrições, pagamentos, comprovativos e auditoria financeira.

## Limites do projeto
Este repositório é responsável pelo site institucional, prestação de serviços automóveis, formação, área comercial, inscrições e gestão financeira da Audenia Soluções Auto.

O painel de rastreamento e a gestão de veículos/GPS pertencem ao repositório independente **audenia-tracking** e ao projeto Supabase **Audenia Tracking**.

## Verificações antes de publicar
1. Confirmar que os formulários e o painel financeiro usam o Supabase **Audenia Financeiro**.
2. Testar autenticação e permissões de secretaria/administração.
3. Testar inscrições, pagamentos e comprovativos com um fluxo autorizado.
4. Não aprovar pagamentos sem conferir o comprovativo.
5. Não introduzir dados fictícios de alunos ou pagamentos em produção.
