Jogue o repositório de imagens do arfaces e o model VGG Face na pasta do experimento.

O arquivo getfilenames.sh deve ser executado dentro do repositório, que deve ser chamado arfaces, navegue até o diretório e utilize o comando abaixo. 

> bash getfilenames.sh >& arfaces-data.txt

Tal comando gerará uma saída contendo o arquivo de texto com o caminho de cada imagem na pasta.

Divida cada linha dos arfaces-data.txt em dois arquivos:

>m-001 até m-060 e w-001 até w-45 em arfaces-expression-data.1.txt

>m-061 até m-076 e w-046 até w-60 em arfaces-expression-data.2.txt

**Caso já possua todos os arquivos, pule para o passo abaixo**.

Execute o arquivo run.sh para começar a realizar a execução do experimento. 

Caso não detenha hardware gráfico para o executar, remova o parâmetro:

`-gpu 0`