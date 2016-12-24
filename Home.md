# Acompanhamento do Tutorial

## Aula 01:

A diferença principal é que o Ionic 2 RC3 segue a estrutura de pastas do Angular 2, versão final, que usa TypeScript como padrão (arquivos .ts) e torna a organização por módulos obrigatória.

Desta forma, cada um dos componentes desenvolvidos durante o curso deverão ser registrados no arquivo app.module.ts.

## Aula 02:

Não há diferenças importantes.

## Aula 03:
O botão fab não funciona como foi demonstrado, peguei o modelo diretamente da documentação do Ionic 2.

O componente ModalContasPage teve que ser registrado no AppModuele para funcionar.

O import Modal foi trocado por ModalController. ModalController tem seu próprio método present() não precisando usar NavController.

A captura do fechamento do Modal é onDidDismiss() e não onDismiss() como na aula.

A configuração do botão para o método delete() também foi retirado da documentação do Ionic 2.

## Aula 04

O comando para adicionar o plugin do SQlite foi: ionic plugin add cordova-sqlite-storage

Para usar o plugin SQlite, segui as instruções do site abaixo, juntando com as informações da aula.

https://www.thepolyglotdeveloper.com/2015/12/use-sqlite-in-ionic-2-instead-of-local-storage/

## Aula 05

Comando para instalar o toast: ionic plugin add cordova-plugin-x-toast

O método usado para o NavController disparar o botão de confirmação foi push() e não present() como está na aula.

## Aula 06
Basicamente foram as mesmas alterações que foram feitas nas aulas 03 e 04. Até a inserção do lançamento e a lista está funcionando. O único ponto que não entendi é que na abertura da tela, o getList() de lançamentos não está funcionando. Só funciona quando vamos para contas e voltamos ou quando inserimos um novo lançamento.

## Aula 07
Nesta aula, fiz a atualização do Ionic 2 para a versão RC4, desta forma pude utilizar o pipe date para formatar a data do lançamento, na versão RC3 o pipe retornava a data sempre com um dia de diferença.
Para atualizar o projeto, depois da alteração no arquivo package.json, usei o comando: npm install

Para formatação dos valores utilizei o LOCAL_ID. A configuração foi feita no app.module.

Observem que a declaração do Pipe currency agora só aceita a moeda e true/false para identificar o símbolo dela.

Para aprender sobre uso de pipes, fiz a formatação do item.pago através do pipe "statusPgto" que criei para
este fim. O comando para criar o pipe foi: ionic g pipe status-pgto

Os métodos para edição e exclusão dos lançamentos seguiram a mesma estrutura que usei nas contas. Ainda estou com problemas no carregamento da primeira página. Sempre que o aplicativo é aberto há um erro no SQLlite, ele só está funcionando quando navego entre as páginas indo para conta e voltando para home.

Optei por, neste momento, não fazer a transformação de data para número inteiro. Vou ver se isto vai me atrapalhar nas outras aulas. Se atrapalhar, utilizo o sistema que o Anderson mostrou nesta aula.

O último ponto é que a alteração do css não precisa ser declarada em nenhum arquivo.

## Aula 08

O component data-filter foi criado com o comando: ionic g component data-filter. Para usá-lo foi necessário apenas fazer sua declaração no app.module.

Antes de continuar a aula, fiz algumas alterações para eliminar o erro do SQLite na abertura da aplicação (http://stackoverflow.com/questions/39547639/ionic-2-error-referenceerror-sqliteplugin-is-not-defined). O plugin do SQLite que está sendo usado não funciona no modo serve do Ionic. Desde o momento em que o instalei, estou testando usando apenas o modo run android.

Nesta aula não houve muitas alterações em relação ao que foi passado no vídeo. A principal diferença ficou por conta da minha escolha em usar pipe para formatar a data e não passá-la como um inteiro no BD, por isso na hora de fazer a consulta no SQLite não precisei usar os métodos do data-util.

## Aula 09

Nesta aula, foram poucas as alterações. Tive apenas que adaptar um pouco o SQL para funcionar com os valores true e false que estão sendo gravados no BD.

## Aula 10

Finalizando o curso do AnsoDev (http://ansodev.com/) a última etapa ficou pronta. Dá para perceber alguns comportamentos diferentes, entre o aplicativo original e este adaptado. Mas os pontos principais estão presentes. Acredito que o código possa auxiliar quem está seguindo as aulas do curso.

## Complementos - Indo além do final do Curso

### 01 - Melhorias no acesso ao SQLite

Com a forma como o sistema ficou finalizado, o banco de dados SQLite era aberto várias vezes, não estava muito bom. Neste complemento ao curso, modifiquei as classes dao-lancamentos e dao-contas e providers que são carregados no app.module, de forma que haja uma única instância de cada tabela sendo executada. Os métodos ficaram mais simples e o acesso bem mais rápido.

	 
	






		
