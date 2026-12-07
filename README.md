# Controle Financeiro — PWA

## Instalar

Publique os arquivos no Netlify e acesse o endereço HTTPS. Use **INSTALAR** na tela inicial. No iPhone/iPad, abra pelo Safari e escolha **Compartilhar > Adicionar à Tela de Início**.

## Transferir os dados entre aparelhos

No aparelho de origem, use **SALVAR BACKUP** e transfira o arquivo `.json`. No outro aparelho, use **RESTAURAR BACKUP** e escolha o arquivo. A restauração substitui os dados locais atuais.

## Conferir despesas e receitas

Em cada cartão, **REVISAR ITENS** desmarca os itens e abre ou oculta as categorias. Marque as caixas para somar esses itens no total do cartão. O botão de comparação altera o cálculo do saldo entre o total faturado e os itens marcados.

Use **IMPORTAR PDF** no cartão para extrair Data, Histórico e Débito. O importador identifica as colunas pela posição no extrato e tenta associar a descrição detalhada, como o nome do estabelecimento. Revise as linhas antes de adicionar. A leitura usa PDF.js por CDN; exige internet na primeira leitura. PDFs digitalizados como imagem precisam de OCR.

Os dados ficam armazenados localmente no navegador e podem ser transferidos com backup.
