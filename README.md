# Status Pessoal (Stats Widget)

Plugin para WordPress que exibe, em um widget de sidebar, um painel rápido de "status pessoal" — o que você está fazendo, lendo, assistindo, ouvindo, comendo, pensando, visitando ou preocupada no momento. Inspirado em widgets de "now page" / lifestream.

Funciona em **qualquer tema WordPress**, sem precisar de arquivos de template próprios — todo o conteúdo é entregue via widget nativo do WordPress (Aparência → Widgets).

## Funcionalidades

- Painel de administração simples (**Status Pessoal** no menu lateral do admin) para atualizar as linhas de status rapidamente, sem precisar mexer em código.
- 13 categorias pré-definidas com emoji padrão: Humor, Fazendo, Gostando/Vício, Ouvindo, Assistindo, Lendo, Estudando, Trabalhando, Comendo, Pensando, Visitando, Preocupada com, Nada/Pausa.
- Cada categoria pode, opcionalmente, ter uma **imagem própria (PNG, JPG ou GIF)** enviada pela Biblioteca de Mídia do WordPress, substituindo o emoji padrão daquela categoria.
- Quantidade de linhas de status ilimitada, adicionadas/removidas dinamicamente na tela de admin.
- Título do widget configurável.
- Data e hora da última atualização exibidas automaticamente no rodapé do widget.
- CSS embutido, sem dependências externas (nenhuma biblioteca de ícones ou fonte de terceiros).

## Instalação

1. Baixe o arquivo `status-pessoal-stats.php`.
2. Crie a pasta `wp-content/plugins/status-pessoal-stats/` no seu WordPress e coloque o arquivo dentro dela.
   - Alternativamente, compacte a pasta em `.zip` e instale via **Plugins → Adicionar novo → Enviar plugin**.
3. Ative o plugin no painel **Plugins** do WordPress.

## Como usar

1. No menu lateral do admin, acesse **Status Pessoal**.
2. Em **Ícones das categorias**, defina uma imagem própria para as categorias que quiser (opcional — sem imagem, o emoji padrão é usado).
3. Em **Linhas de status**, adicione quantas linhas quiser: escolha a categoria e escreva o texto (ex.: categoria "Lendo", texto "Ressurreição - Liev Tolstói").
4. Clique em **Salvar status**. A data/hora de atualização é registrada automaticamente.
5. Vá em **Aparência → Widgets**, adicione o widget **"Status Pessoal (Stats)"** na sidebar desejada.
6. No widget, você pode escolher se o título é exibido ou não.

## Requisitos

- WordPress 5.0 ou superior (usa a Biblioteca de Mídia padrão e a API de Widgets).
- PHP 7.2 ou superior.

## Licença

GPL v2 ou posterior, como todo plugin distribuído para o repositório oficial do WordPress.
