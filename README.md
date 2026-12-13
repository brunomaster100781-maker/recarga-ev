# Recarga EV 2.0
Aplicativo web local, sem login. Abra index.html para experimentar. Para instalação PWA, publique os arquivos em hospedagem HTTPS (GitHub Pages ou Cloudflare Pages). No Chrome Android, use o menu Instalar aplicativo; no iPhone, Safari > Compartilhar > Adicionar à Tela de Início.

## APK de teste
Crie um repositório GitHub e envie todos os arquivos, incluindo .github/workflows/android.yml. Na aba Actions, escolha Gerar APK de teste > Run workflow. Se a compilação concluir, baixe o artefato e extraia app-debug.apk. O workflow é uma configuração inicial não executada neste ambiente. Para distribuição definitiva, configure assinatura de release com chave própria e ícone nativo Android; não distribua a versão debug como produção.

## Dados
Cada instalação começa vazia. Desconto padrão 0%, editável para 15%; oscilação padrão 15%. A capacidade inicial de 44 kWh é um exemplo editável. Exporte backups JSON antes de trocar de aparelho. Não importa automaticamente o histórico do aplicativo anterior. Relatórios PDF via impressão do navegador; CSV abre no Excel. Não há sincronização. A oscilação é energia entregue dividida pela energia útil estimada menos 1, não medição direta de perdas. O desconto previsto incide sobre energia e Start.
