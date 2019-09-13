#include <stdio.h>
#include <stdlib.h>
#include <conio.h>
#include <locale.h>
#include <math.h>

int main(void){
	
	setlocale(LC_ALL, "Portuguese");
	
	int numero;
	
	
	printf("\t----------MENU DE NÚMEROS----------\n"
		"\n (1) primeiro menu"
		"\n (2) segundo menu"
		"\n (3) terceiro menu"
		"\n (4) quarto menu"
		"\n (5) quinto menu"
		"\n (6) sexto menu "
		"\n (7) sétimo menu"
		"\n (8) oitava menu \n\n\tRESPOSTA: ");
	scanf("%d", &numero);
	
	switch (numero){
		
		case 0:
			printf("\t=============O programa foi encerrado============");
			return 0;
			
		case 1:
			//faça um programa que ler um numero e diga se ele é par ou não
			int x;
			
			printf("\n\t=======PROGRAMA (1)=======\nDigite um numero: ");//recebe a variavel do usuario
			scanf("%d", &x);//Ler e armazena o valor digitado
			
			if(x % 2 == 0){//Realiza o calculo 
			printf("Esse numero é par!");//informa ao usuario que o numero digitado é par
			}
			else {
			printf("Esse numero não é par!");//informa ao usuario se o numero digitado for impa
			}
			break;
			
		case 2:
			
			float n1, mult;//variaveis
			int n2;
				
			printf("\n\t======PROGRAMA (2)======\nDigite um número flutuante e um número inteiro:\n");//pede os números ao usuario
			scanf("%f", &n1);//colhe os números
			scanf("%d", &n2);
				
			mult = pow(n1, n2);//faz a potenciação
				
			if(n1 >= 1  && n2 >=1){//se os numeros forem maior que 1 eles executam o programa	
			printf("O resultado da potência de %.1f elevado a %d é: %e",n1, n2, mult);
			}
			else{//caso os numeros forem menor que zero exibe essa menssagem
			printf("O valor digitado é incorreto!");
			}
		 	
		break;
				
		case 3:
			
			float num1, potencia;
			int num2;
			
			printf("\n\t======PROGRAMA (3)======\nDigite um número flutuante A e um número inteiro B:\n");
			scanf("%f %d", &num1, &num2);
			
			potencia = pow(num1,num2);
			
			printf("O resultado da base %.1f elevado a base %d é %e:", num1, num2, potencia);
					
		break;
					
		case 4:
			
			int z;
			
			printf("\n\t=======PROGRAMA (4)========\nInforme um ano (ex.: 2003): ");
			scanf("%d", &z);
			
			if(z % 4 == 0){
				printf("Esse é um ano bissexto.");
			}
			else{
				printf("Esse não é um ano bissexto.");
			}
		break;
					
					
		case 5:

			float nt1, nt2, nt3, media;
		
		   		printf("\n\t========PROGRAMA (5)=======\nInforme sua primeira nota: ");
		        scanf("%f",&nt1);
		        
		        printf("Informe sua segunda nota: ");
		        scanf("%f",&nt2);
		        
		        printf("Informe sua terceira nota: ");
		        scanf("%f",&nt3);
		        
		        media = (nt1 + nt2 + (nt3 * 2));
		        
		     	printf("Você obteu %.2f pontos.\n", media);
		     
			    if(media >= 60,0){
		            printf("Você foi aprovado\n");
				}
				else {
					printf("Você foi reprovado\n");
				}
		break;
		
		case 6:
			
			float nota1, nota2, media0;
			
				printf("\n\t=======PROGRAMA (6)=======\nDigite duas notas em um ponto flutuante:\n");
				scanf("%f %f", &nota1, &nota2);
				
				media0 = (nota1+nota2)/2;
				
				if(nota1>=0.0 && nota1<=10.0 && nota2>=0.0 && nota2<=10.0){
					printf("A média das suas notas foi: %.1f", media0);
				}
				else{
					printf("Esse não é um valor válido.");
				}
		break;

        case 7:
                 
                
        	float nta1,nta2,m7dia;

                printf("\n \t ========PROGRAMA (7)======== \n")
        	 
                printf("Informe sua primeira nota: ");
		scanf("%f",&nta1);
		
		if(nta1 < 0 || nta1 > 10) {
   		printf("\nNota invalida!\n");
   		
   		exit(1);
}
		printf("Informe sua segunda nota: ");
		scanf("%f",&nta2);
		
		if(nt2 < 0 || nta2 > 10) {
   		printf("\nNota invalida!\n");
   		exit(1);
}
		m7dia = ((nta1 + nta2) /2);
		printf("Sua media foi: %f\n",m7dia);
	
		break;		

		
		
		case 10:
			
			int naa;
			char numEmHexa[10];
			char nome[128] = "\0";
				printf("\n\t-----PROGRAMA 10-----\nDigite seu nome: ");
				gets(nome);
				
				printf("\nDigite sua matrícula: ");
				scanf("%d", &naa);
				sprintf(numEmHexa, "%x", naa);
				
				printf("Seu nome é: %s", nome);
				printf("\nE sua matrícula em hexadecimal é: %s", numEmHexa);
			
			break;
	}
}
	