
#include <stdio.h>
 int main (){

  int num1, num2;
  float soma, mult, div, sub;

  printf("DIGITE O PRIMEIRO NUMERO :");
  scanf("%d", &num1);
  printf("DIGITE O SEGUNDO NUMERO :");
  scanf("%d", &num2);

  soma = num1 + num2;
  mult = num1 * num2;
  div = num1 / num2;
  sub = num1 - num2;

printf("RESULTADO da soma= %.2f\n", soma);
printf("RESULTADO da multiplicacao= %.2f\n", mult);
printf("RESULTADO da divisao= %.2f\n", div);
printf("RESULTADO da subtracao= %.2f\n", sub);

return  0;
}


