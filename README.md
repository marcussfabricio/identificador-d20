# Leitor D20

Interface para identificar um D20 por foto ou webcam usando o modelo treinado pelo grupo no Teachable Machine.

## Publicação no GitHub Pages

1. Coloque o conteúdo desta pasta na raiz do repositório, mantendo todos os arquivos juntos.
2. Em **Settings → Pages**, escolha **Deploy from a branch**.
3. Selecione **main**, pasta **/(root)**, e salve.
4. Abra o endereço HTTPS informado pelo GitHub Pages e permita o acesso à câmera quando solicitado.

Não é necessário instalar dependências ou executar um servidor. Os caminhos são relativos, compatíveis com sites publicados em subpastas do GitHub Pages.

## Uso

Escolha uma foto ou abra a webcam. Ajuste o quadrado sobre a face de cima. O resultado mostra a classe estimada e a confiança. A leitura contínua da webcam pode ser desativada.

As fotos são processadas no navegador e não são enviadas ao GitHub. O site baixa apenas os arquivos do aplicativo e os pesos do modelo. Os arquivos do modelo ficam disponíveis junto com o site publicado.

Modelo: exportação `tm-my-image-model (3).zip`, 21 classes (Face 01 a Face 20 e Sem dado), entrada 224 × 224. TensorFlow.js 1.7.4 incluído localmente.

O resultado é uma estimativa: confiança alta não garante acerto.
