# Questão 1

#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main()
//int main(int argc, char **argv)
{
    char frase[60], vog[10];
    int palavra=1,vogais,i,e;
    bool estado;
    estado = true;
    vog[0] = 'a';
    vog[1] = 'e';
    vog[2] = 'i';
    vog[3] = 'o';
    vog[4] = 'u';
    vog[5] = 'A';
    vog[6] = 'E';
    vog[7] = 'I';
    vog[8] = 'O';
    vog[9] = 'U';
    printf( "Escreva uma frase: \n");
    gets(frase);
    for ( i = 0; i < strlen(frase);i++)
    {
    // Verifica se o caracter atual é diferente de espaço, so for, seta estado como true, para que o proximo espaço que existir, ele conte uma palavra.
    if ( frase[i] != 32)
        estado = true;
        if ( frase[i] == 32 && estado == true)
    {
            palavra++;
        estado = false;
        }
    else
    {
            for ( e = 0; e <= 9; e++ )
        {
                if ( frase[i]==vog[e] )
                    vogais++;
            }
        }
    }
    if ( vogais = 1) {
        printf("A frase %s contém %i palavra(s) e %i vogal \n",frase,palavra,vogais);
    }
    else {
       printf("A frase %s contém %i palavra(s) e %i vogais \n",frase,palavra,vogais);
    }

    return 0;

}

# Questão 2

#include <stdio.h>
#include <string.h>

void quantidade(char *texto, int contador);
int main(){
	char texto[255];
	int contador;
	gets(texto); 
	contador = strlen(texto);
	quantidade(texto, contador);
	return 0;
}
void quantidade(char *texto, int contador){
	char alf[27]={'a','e','i','o','u','b','c','d','f','g','h','j','k','l','m','n','p','q','r','s','t','v','w','x','y','z','\0'};
	int i, j, vogais=0, consoantes=0;
	for(i=0;i<contador;i++){
		for(j=0;j<27;j++){
			if(texto[i] == alf[j] && j < 5){
				vogais += 1;
			}else if(texto[i] == alf[j] && j >= 5){
				consoantes += 1;
			}
		}
	}
	printf("Vogais:%d\n",vogais);
	printf("Consoantes:%d\n",consoantes);
}

# Questão 3

#include <stdio.h> 

int main()
{
    int vetA[5], vetB[8], vetC[8], i, j, total = 0; 
    
    printf("--- VETOR A ---\n\n");
    printf("Informe 5 numeros: \n");
    
    for(i = 0; i < 5; i++) 
    {
        scanf("%d", &vetA[i]);
    }
    
    printf("--- VETOR B ---\n\n");
    printf("Informe 8 numeros: \n");
    
    for(i = 0; i < 8; i++) 
    {
        scanf("%d", &vetB[i]);
    }
    
    for(i = 0; i < 8; i++) 
    {
        for(j = 0; j < 5; j++)
        {
            if(vetA[i] == vetB[j])
            {
                vetC[i] = vetB[j];
total++;
            }
        }
    }
    
    if(total == 0)
    {
        printf("Nao ha valores iguais");
    }
    else
    {
        total--;
        printf("\n\nValores iguais: \n");
        
        for(i = 0; i < total; i++) 
        {
            printf("\n%d", vetC[i]);
        }
    }
    
    getchar(); 
    
    return 0;
} 
 