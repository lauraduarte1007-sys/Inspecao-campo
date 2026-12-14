# Inspeção Estrutural — app de campo

Preenche o relatório de inspeção estrutural no celular e no computador, com fotos tiradas pela câmera dentro do próprio app, e exporta a planilha no modelo da empresa. Os dados ficam sincronizados entre todos os usuários liberados.

**Abrir o app:** https://lauraduarte1007-sys.github.io/Inspecao-campo/

## Acesso

- Cada pessoa entra com **matrícula e senha**. Quem ainda não tem acesso toca em **Criar cadastro**.
- O cadastro fica **aguardando liberação** até um administrador liberar em **Usuários**.
- O **primeiro cadastro** do app vira administrador. Administradores liberam, desativam e promovem usuários, e enviam o modelo do relatório.

## Instalar no celular

- **iPhone (Safari):** abra o link → Compartilhar → Adicionar à Tela de Início. Use sempre o ícone “Inspeção”.
- **Android (Chrome):** abra o link → Instalar app (ou menu ⋮ → Adicionar à tela inicial).

Sem sinal, o app continua funcionando: o que for feito fica guardado no aparelho e é enviado quando a conexão voltar.

## Câmera com zoom

A câmera do app tem zoom: afaste dois dedos na imagem (pinça) ou toque nos botões 1×, 2×… acima do disparador. Quando o navegador libera o zoom da própria câmera do celular (Chrome no Android), o app usa esse zoom, que mantém a qualidade. Nos outros casos, o app amplia o centro da imagem até 3×, e a foto sai com o mesmo recorte que aparece na tela. O zoom volta a 1× sempre que a câmera é aberta.

## Modelo do relatório

O arquivo .xlsx do modelo fica guardado no banco, liberado só para logins ativos. Ele **não** está neste repositório. Para trocar a versão do modelo: **Usuários → Enviar nova versão (.xlsx)**. Todos passam a usar o novo modelo automaticamente.

## Onde ficam os dados

No projeto Firebase `inspecao-campo` (Authentication + Firestore). As regras de segurança estão em [`firestore.rules`](firestore.rules): só quem tem cadastro ativo lê e grava inspeções, fotos e o modelo. Ao alterar as regras, publique o conteúdo do arquivo em *Firebase → Firestore Database → Regras → Publicar*.

Para usar um servidor da própria empresa no lugar do Firebase, veja a pasta [`servidor-ti`](servidor-ti/LEIA-ME.md): ela traz um servidor de referência e a especificação da API. A troca é feita só no `config.js`.

## Limite de fotos

Cada inspeção leva até 4 fotos gerais do ativo, e cada item, até 2 fotos. Se forem escolhidas mais fotos na galeria, as que passam do limite ficam de fora, com um aviso na tela. Itens registrados antes desse limite, com mais de 2 fotos, continuam com todas as fotos no app, mas a planilha leva só as 2 primeiras; o item e a aba Relatório avisam.

## Ensaios

Cada item pode ter vários ensaios complementares (botão "+ Adicionar ensaio"). Em cada um: o ensaio, Informações do ensaio (resultados), Observações do ensaio, Evidência (nº do laudo, arquivo ou link) e até 2 fotos de evidência, pela câmera ou pela galeria. Na planilha, os ensaios saem na coluna do ensaio, um por linha; quando algum ensaio tem resultado, evidência ou foto, a tabela ganha colunas no fim, sob RESULTADOS DOS ENSAIOS (informações, observações, evidências e fotos de evidência). As fotos de evidência também vão para o backup completo e para o .zip de fotos. Ao duplicar um item, os ensaios vão sem resultados nem fotos.

## Atualizar o app

O site é publicado a partir do branch **gh-pages** (o main guarda uma cópia). Os aparelhos baixam a nova versão sozinhos quando abrem o app com internet.
