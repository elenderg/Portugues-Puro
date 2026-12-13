# Exercício: O problema das 100 portas

Imagine um corredor com 100 portas, numeradas de 1 a 100. Inicialmente, todas as portas estão fechadas.

Você deverá percorrer esse corredor 100 vezes, seguindo as regras abaixo:

1. Na primeira passagem, visite todas as portas, da primeira à centésima, alterando o estado de cada uma: se estiver fechada, abra-a; se estiver aberta, feche-a.
2. Na segunda passagem, visite apenas as portas de número par (2, 4, 6, 8, ...), alterando novamente o estado de cada uma.
3. Na terceira passagem, visite as portas cujos números são múltiplos de 3 (3, 6, 9, 12, ...), também alternando seus estados.
4. Na quarta passagem, visite as portas cujos números são múltiplos de 4, repetindo o mesmo procedimento.

Continue seguindo essa lógica até completar a centésima passagem, na qual somente a porta de número 100 será visitada.

**Sua tarefa**

Ao término das 100 passagens:

- Quais portas estarão abertas?
- Quais portas permanecerão fechadas?

Desenvolva um algoritmo capaz de simular todas as passagens e determinar o estado final de cada porta.

**Desafio adicional**

Existe uma maneira de descobrir quais portas permanecerão abertas sem precisar simular as 100 passagens?

Investigue se existe alguma propriedade matemática relacionada à numeração das portas que permita chegar diretamente ao resultado.