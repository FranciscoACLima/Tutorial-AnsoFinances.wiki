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


	 
	






		
