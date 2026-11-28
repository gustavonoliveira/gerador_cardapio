# Gerador de Cardápio para Stories

Aplicação web simples para montar cardápios e exportá-los como imagens verticais para Instagram Stories.

## Recursos

- Cadastro, edição e remoção de produtos com nome, preço e foto opcional.
- Seleção dos produtos que aparecerão no cardápio e organização da ordem.
- Personalização de um logo centralizado no topo, do banner superior e do selo inferior.
- Controle do tamanho do logo na pré-visualização.
- Pré-visualização responsiva no formato 9:16.
- Ajuste automático do conteúdo para caber no cardápio.
- Exportação de imagem PNG em alta resolução (1080 × 1920 px).
- Compartilhamento pelo menu nativo do celular, quando disponível.
- Salvamento automático dos produtos e da seleção no armazenamento local do navegador.

## Como usar

1. Abra `index.html` em um navegador moderno.
2. Opcionalmente, adicione um logo e ajuste seu tamanho. Preencha também os textos do banner e do selo inferior, se desejar.
3. Cadastre os produtos com nome e preço. Adicione uma foto se desejar.
4. Marque os produtos que quer incluir e use as setas para definir a ordem.
5. Confira a pré-visualização e escolha **Baixar Imagem para Stories** ou **Compartilhar no Instagram**.

O compartilhamento direto depende do suporte do navegador e, em geral, de um dispositivo móvel usando uma conexão HTTPS. Se não estiver disponível, use o botão de download; a imagem também é baixada automaticamente como alternativa.

## Executar localmente

Não é necessário instalar dependências nem compilar o projeto. Basta abrir `index.html` no navegador. A página carrega React, Tailwind CSS, Babel, html2canvas e fontes por CDNs, portanto é necessária uma conexão com a internet para carregar esses recursos.

## Dados e privacidade

Os produtos, as fotos otimizadas, o logo, seu tamanho e a seleção ficam salvos no `localStorage` do navegador. Esses dados permanecem naquele navegador e dispositivo; não são sincronizados entre dispositivos. Limpar os dados do site no navegador pode removê-los.

As fotos e o logo são processados no próprio navegador antes de serem salvos. O logo mantém a transparência quando o formato de origem oferece suporte. O projeto não envia os dados do cardápio para um servidor.

## Tecnologias

- HTML, CSS e JavaScript
- React 18 e Babel Standalone
- Tailwind CSS
- html2canvas
