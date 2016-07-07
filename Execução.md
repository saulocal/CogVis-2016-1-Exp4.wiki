O arquivo getfilenames.sh deve ser executado no repositório das imagens do arfaces, que deve se chamar arfaces, para o executar utilize o comando abaixo. Ele faz a criação do arquivo que alimentará a camada de entrada.

> bash getfilenames.sh >& ardata.txt

Divida cada linha dos arfaces-data em dois arquivos:
>m-001 até m-060 e w-001 até w-45 em arfaces-expression-data.1.txt

>m-061 até m-076 e w-046 até w-60 em arfaces-expression-data.2.txt

Execute o arquivo run.sh para começar a realizar a execução do experimento.