# Gestão Pessoal v2 — Pacote PWA Completo

## Novidades da v2
- Múltiplas contas/perfis locais isolados com **PIN individual de 4 dígitos** (com tela de bloqueio e troca rápida de conta)
- **Lembretes diários** inteligentes: alerta dentro do app com contador de dias seguidos (streak), notificação local do navegador e gerador de **lembrete diário nativo para iPhone (.ics)**
- **Onboarding guiado** no primeiro acesso e migração automática dos dados da v1 (`gestao_pessoal_pwa_v1`)
- **Cartões com fatura real**: parcelamento (1x a 24x), cálculo exato em centavos, dia de fechamento, melhor dia de compra, fatura atual vs próxima e pagamento sem cobrança duplicada
- **Carteiras / Contas** (ex.: Conta Principal, Dinheiro, Renda Extra) com transferências entre carteiras
- **Despesas, receitas e tarefas recorrentes** (semanal/mensal) geradas automaticamente sem duplicar
- **Orçamento mensal (teto de gastos) por categoria** e **categorias personalizadas**
- **Início aprimorado**: navegação `< Mês >`, gráficos interativos no toque, comparação **Mês × Mês** e **Ano × Ano**, rosca agrupando excedentes em "Outras" e alerta de backup
- **Metas com cálculo automático** de quanto guardar por mês até o prazo e opção de lançar aporte nas Finanças
- **White-Label completo**: seletor de cor livre + upload de logo própria
- **Resumo do Mês** pronto para copiar no WhatsApp ou imprimir/salvar como PDF
- **Ajustes para iPhone**: campos em 16px (sem zoom automático do Safari), exportação CSV (mês filtrado ou histórico completo) e bloqueio de duplicados no JSON

## Como atualizar no GitHub Pages (sem perder seus dados)
1. Antes de subir, faça um **Backup JSON** em Ajustes no app atual (por segurança).
2. No repositório `gestao-pessoal`, clique em **Add file > Upload files**.
3. Arraste **pelo menos `index.html` e `service-worker.js`** (ou todos os arquivos da pasta, se for instalar do zero).
4. Clique em **Commit changes** e aguarde cerca de 1 a 2 minutos até a aba **Actions** ficar verde.
5. No iPhone, com internet ligada, feche o app totalmente e abra novamente. Os dados da v1 serão migrados automaticamente para a primeira conta!

## Atualizações futuras (sem travar no cache do iPhone)
- Este pacote já inclui `updateViaCache: 'none'`, checagem automática ao reabrir o app, `cache: 'reload'` na instalação do `service-worker.js` e a etiqueta **Versão 2.0 • cache: gestao-pessoal-v2** no rodapé da aba **Ajustes**.
- Em futuras versões, altere sempre o `CACHE_NAME` em `service-worker.js` (ex.: `gestao-pessoal-v3`) e o texto de versão no rodapé de `index.html`.
- Se o repositório antigo tinha arquivos com prefixo `gestao-pessoal-pwa-v2_*`, apague esses 4 arquivos duplicados no GitHub.
