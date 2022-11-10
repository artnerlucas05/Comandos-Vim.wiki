Welcome to the Comandos-Vim wiki!

Modo normal:  ESC
Inserção: i
Modo visual: v

Primeiros Comandos:

vim nome_do_arquivo

Movimentando dentro  de um texto:
Diferente de usar as setinhas, no Vim utiliza os seguintes comnandos: 

h: Esquerda
j: Baixo
k: Cima
l: Direita

Para ir ao final de um arquivo use: G
Para voltar ao topo: gg
Para mover ao final de uma palavra: e
Para mover até o começo da próxima palavra: w
Para mover ao pŕoximo caractere específico use: f[caractere]. Ex.: f{ para ir ao próximo {.
Para mover ao começo de uma linha, use: 0
Para mover ao final de uma linha, use: $
Para pular ao final de um parágrafo: }
Para pular para o fechamento de um parentese/colchete/chaves use: %

Como apagar um texto[permalink](https://woliveiras.com.br/posts/Comecando-com-o-editor-de-texto-VIM/#heading-como-apagar-um-texto)
Você pode usar:

x - Deleta o caractere onde o cursor estiver
X - Deleta o caractere de trás do cursor
dw - Deleta a partir do cursor até o começo da próxima palavra
d$ - Deleta do cursor até o fim da linha
dd - Deleta a linha iteira, incluindo o [enter] que ouver no final
C (maiúsculo) - Deleta de onde o cursor estiver até o final da linha e entra em modo de inserção a partir dali
ce - Deleta do cursor até o final da palavra e entra em modo de inserção

Já para recortar um texto é, ainda, mais simples.

Toda vez que você deleta um texto usando x, dd, dw, etc, o VIM não joga fora de uma vez, ele armazena em cache e você pode usar o p para colar em outro lugar.

u - Para desfaz a ultima alteração
U - Para desfaz todas as mudanças efetuadas em uma linha inteira
CTRL+R - Para refazer a ultima coisa que você desfez

Para fazer buscar: Volte ao modo normal  com ESC e digite / + palavra 

Salvando ou saindo de um arquivo

:q - Sai sem salvar. Será solicitado confirmação se existirem alterações não salvas.
:q! - Sai sem salvar descartando as alterações
:w - Salva o arquivo (escreve)
:wq - Salva e sai do arquivo








