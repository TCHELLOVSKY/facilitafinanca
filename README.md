# Controle Financeiro — PWA

## Instalar

Publique os arquivos no Netlify e acesse o endereço HTTPS. Na tela inicial, use **INSTALAR**; se o navegador não mostrar a janela, ele exibirá instruções para concluir pelo menu. No iPhone/iPad, use Safari > Compartilhar > Adicionar à Tela de Início.

## Transferir os dados entre aparelhos

Na tela inicial, toque em **SALVAR BACKUP** no aparelho de origem e transfira o arquivo `.json` para o outro aparelho. Na tela inicial do destino, toque em **RESTAURAR BACKUP** e selecione esse arquivo. A restauração substitui os dados locais atuais, incluindo cartões e lançamentos.

## Importar fatura PDF

Em cada cartão, toque em **IMPORTAR PDF**, selecione a fatura e revise as colunas **Data**, **Histórico** e **Débito** antes de adicionar. A extração funciona em PDFs com texto selecionável e carrega o leitor PDF.js por CDN, exigindo internet na primeira leitura. PDFs digitalizados como imagem precisam de OCR e não são extraídos automaticamente. Confira os valores e as linhas reconhecidas antes de confirmar, pois o formato varia entre bancos.

Os dados do app permanecem no armazenamento local do navegador até serem transferidos com backup.
