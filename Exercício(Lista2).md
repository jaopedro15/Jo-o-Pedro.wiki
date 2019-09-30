# Questão 1

#include <stdio.h>
 
int main()
{
int fat, n;
printf("Insira um valor para o qual deseja calcular seu fatorial: ");
scanf("%d", &n);
 
for(fat = 1; n > 1; n = n - 1)
fat = fat * n;
 
printf("\nFatorial calculado: %d", fat);
return 0;
}

# Questão 2

#include <stdio.h>
#include <stdlib.h>

int main() {
  
  int i, x; 
  int div = 0;
  
  do {
    printf("Digite um numero inteiro e positivo: ");
    scanf("%d", &x);
  } while (x <= 0);
  
  for (i = 1; i <= x; i++) {
    if (x % i == 0) { 
	  div++;
    }
  }
    
  if (div == 2)
    printf("O numero %d é primo!", x);
  else
    printf("O numero %d nao é primo!", x);

  return 0;
}


# Questão 3

#include <stdio.h> 
#include <stdlib.h> 
#include <conio.h> 
#include <locale.h>

int main(){
	int qnt,b,fb,fb2;


printf("Insira um valor: ");
    scanf("%d", &qnt);
    			
    			printf("0\b");
    			
 		   while (b<qnt)
    {
        fb= fb+fb2;
        fb2 = fb - fb2;
        printf("%d\b", fb);
        b++;
    }
    
    
    	return 0;
}







